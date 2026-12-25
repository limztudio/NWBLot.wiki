# Shadows

A **caster** stands between a light and a surface. The surface that gets the shadow is the **receiver**. For each selected light, the renderer asks how much red, green and blue light reaches each receiver.

A result of `(1, 1, 1)` lets all three colors through. `(0, 0, 0)` blocks that light. A value such as `(0.15, 0.6, 0.2)` makes a green shadow. The renderer stores this fraction in a layer of `shadowVisibility`. Deferred lighting reads the layer for that light. Another lamp, [bounced light](Global-Illumination) or a [caustic](Caustics) can still light the same patch of floor.

[Light selection](#which-lights-cast-shadows) · [Soft shadows](#hard-edges-and-soft-edges) · [Reuse](#what-gets-reused) · [Shadow tests](#check-a-shadow)

## Which lights cast shadows

The scene can supply up to 64 lights. The renderer assigns **eight shadow slots**. It gives each selected light a slot and stores the index in `params.z`. A light without a slot gets full transmission in the lighting pass.

The score starts with radiant importance, a measure of the light's color and intensity. A directional light gets four times that score plus one. A local light gets a multiplier based on its range and distance to the camera. Inside the range the multiplier is one. At twice the range the multiplier is one quarter. If a small light stops casting shadows when the camera moves, check the slot ranking.

## Hard edges and soft edges

Use the fields on [`LightComponent`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_scene/component_types.adhd#L154-L180) to control the size of the source.

| Light | Field | Default | Meaning |
| --- | --- | ---: | --- |
| Directional | `angularRadius` | 0.00465 | Angular radius in radians. The sun is a useful example. |
| Point or spot | `sourceRadius` | 0.1 | Radius in world units. A nearby light with the same radius looks larger. |

A radius of zero gives a single direction toward the light. A positive radius lets rays sample a cone of directions. Where the caster hides only part of the source, some rays reach the light and others hit the caster. This gives a soft edge called the **penumbra**.

Try a cube above a floor. Hold the camera and light still. Set the relevant radius to zero, then restore the default and raise the cube. Compare the edge near the cube's contact point with the edge farther away. A larger gap usually makes the soft band wider. Filtering and the receiver grid still affect edges with a zero radius.

## Follow a receiver through the frame

1. The renderer takes world positions and normals from the geometry buffer. It builds a smaller grid of receiver samples. The default halves each screen dimension.
2. For each selected light it computes visibility for opaque and transparent casters. It can use ray queries, a capture seen from the light, or software traversal on the GPU.
3. It projects the current receiver into the previous frame. It combines matching samples and filters noise. A surface that has just come into view must start from current data.
4. It uses the geometry to return the result to full size. Direct lighting reads the RGB fraction for each light at the current pixel.

### Hardware ray queries

A shadow ray starts near the receiver and points toward a sample of the light. The shader skips directions below the surface. For a local light, the ray stops just short of the source. A caster behind the light should have no effect. A directional light uses a long fixed ray.

An opaque blocker can answer the visibility question with one hit. Transparent blockers need more information. The hardware path gathers crossings in a buffer. A later pass evaluates the materials. A separate pass handles rays that overflow the first buffer. See [Ray tracing](Ray-Tracing) for device selection.

### Software tracing and light-space maps

The software tracer walks the scene and mesh [BVHs](BVH) on the GPU. The renderer can also draw the scene from the light's point of view. Many receivers can then share the same captured data.

| Capture | Views | Default size of each view |
| --- | ---: | ---: |
| Directional | 1 | 512 × 512 |
| Point | 6 cube faces | 256 × 256 |
| Spot | Ordinary spot lights use traversal. The CSG plan can request the six point views. | 256 × 256 for those views |

The capture stores the nearest opaque depth and a list of crossings for transparent surfaces. Each texel holds up to 16 events of 20 bytes each. The shader shades and sorts the records. It keeps the object and triangle identities so that two overlapping glass objects keep their own thickness.

The resolve projects the receiver into a light view. It corrects depth for the slope of the receiver to reduce false self-shadowing. It estimates the gap to a blocker and uses that gap to size the soft edge. The blocker search controls this estimate. It does not set the number of transparent rays.

A directional view alone needs 80 MiB for its event records. Six point faces need 120 MiB. The plan also pays for counts, depth, view data and draw arguments. The default map budget is 256 MiB. Device buffer limits can lower what fits. The software path can send lights or pixels to BVH traversal when a view is unavailable, a record is invalid or a texel overflows.

### Colored glass and cut surfaces

For a closed glass object, the shader pairs crossings to estimate how far light travels inside. It turns the material's transmission into a per-color absorption rate. For each segment it adds `absorption × length` to optical depth. Surface crossings also lose some energy through reflection. The result combines these losses with `exp(−optical depth)`. A longer path through colored glass usually gives a darker, more saturated shadow.

The visibility ray measures transmission along the path to the light. The separate [caustic pass](Caustics) follows bent paths that can focus light elsewhere. [Camera refraction](Refraction) controls the view through the glass.

[CSG](CSG-and-Transparency) changes which parts of a caster remain solid. A hole should open a bright region in its shadow. A cut through glass can also shorten the distance through the medium. With CSG active the renderer prepares light-space work even when hardware queries are available. In the hardware composition path, the capture selects CSG casters and combines their visibility with ordinary shadow work. Seeing a light-space pass in the graph alone does not tell you which device path handled the other casters.

## What gets reused

Two kinds of reuse can affect a moving shadow.

**Receiver history** follows the camera. The shader projects a world position into the previous view. The sample must be on screen with valid geometry. The normals must have a dot product above 0.9. The camera distances must differ by less than the larger of 0.001 world units and 2% of the current distance. The merge can limit old colors to the local range. A sharp change gives more weight to the new result. The history count caps at 32 and the current weight is at least 0.1. A wavelet filter then uses nearby samples to reduce noise.

**Light-space capture reuse** keeps depth, counts, shaded events and fitted views together. Current receivers still get resolved. A change to light data, material data, geometry revision or layout can force a fresh capture. A mesh without a trusted revision cannot use this shortcut. World transforms can move while the captured shadow still uses an earlier transform. For a moving caster, compare with `EveryFrame` to isolate this source of lag. With that cadence and no reusable capture, the light-space stage can select a direct opaque CSG geometry path.

## Compare the defaults with Stress

The direct Stress application applies its own settings. The test harness can set them explicitly. These values concern different parts of the frame.

| Setting | Renderer | Direct Stress | Effect |
| --- | --- | --- | --- |
| `shadow.receiverResolution` | `Half` | `Quarter` | At 1280 × 900 this changes the receiver grid from 640 × 450 to 320 × 225. |
| `shadow.transparentSampling` | `ReferenceThree` | `TemporalOne` | Three samples until the relevant slots have usable history. Then the temporal option allows one. |
| `softwareShadow.backend` | `Automatic` | `Automatic` | Allows eligible light-space work. `SoftwareTrace` requests traversal for ordinary software shadows. |
| `softwareShadow.coverage` | `Reference` | `FittedVolume` | Changes how the light view covers the scene. |
| `softwareShadow.blockerSearch` | `ReferenceGrid9` | `Center1` | Checks a 3 × 3 area or only the center. `CompactCross5` checks the center and four neighbors. |
| `softwareShadow.captureCadence` | `EveryFrame` | `ReuseTwoFrames` | Allows up to two accepted frames of reuse. `ReuseOneFrame` allows one. |

The transparent sample option leaves the opaque soft ray count at three. A smaller receiver grid can lose a thin edge even with a large light map. A smaller blocker search can change the width of a penumbra even with a full receiver grid.

## Check a shadow

After [building the tests](Build-and-Verification), use a display and run the directional and point cases. The example uses Windows ARM64.

```powershell
ctest --preset windows-clang-arm64-dbg -R "^nwb_csg_shadow_(hardware|software)_(directional|point)_smoke$" --output-on-failure
ctest --preset windows-clang-arm64-dbg -R "^nwb_csg_shadow_(hardware|software)_directional_center_blocker_smoke$" --output-on-failure
```

Compare the cut, uncut and reference captures. Inspect the opening and the part that should stay shaded. Read `result.json` in the test output directory for the light, path, blocker search and comparison values. A skipped hardware case leaves that path untested.

| Symptom | First check |
| --- | --- |
| All shadows look coarse | Find `created shadow receiver grid` in the log. Check the full and receiver sizes. |
| A glass shadow is too dark | Check the entry and exit faces, material transmission and overlapping objects. |
| A cut shows in the mesh but its shadow stays solid | Compare the cut against the uncut case and inspect CSG ray diagnostics. |
| A shadow trails an animated mesh | Compare `EveryFrame` first. Then compare `ReferenceThree` at the same grid size. |
| The selected backend is unclear | Look for `dispatched hardware transparent shadow traversal` or `dispatched software shadow traversal`. Check light-space work in the [GPU task graph](GPU-Task-Graph) too. |

## Read the implementation

- [Light defaults](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_scene/lighting_types.adhd), [slot ranking](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/slot_selection.adhd) and [ray setup](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/shadow_ray_setup.adhd)
- [Sampling settings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/quality_settings.adhd), [light-space plan](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/light_space_plan.adhd) and [capture settings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/light_space_settings.adhd)
- [Light-space resolve](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/light_space_resolve.adhd), [glass transmission](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/shadow_integrate.adhd) and [receiver history](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/shadow_reproject_merge.adhd)
- [Stress profile](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/subsystems/stress_test_subsystem.adhd) and [CSG shadow tests](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_shadow_capture.cmake)
