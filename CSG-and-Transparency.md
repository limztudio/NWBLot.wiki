# CSG and transparency

Constructive solid geometry (CSG) lets you cut one shape out of another. The **receiver** is the mesh you want to cut. The **cutter** defines the part to remove. A **cap** is a new visible face along the cut.

For a moving window in a wall, the renderer can compute the opening each frame. The original triangles stay intact. For a new mesh that another system can read, use the [CPU editing functions](#edit-the-mesh-on-the-cpu).

[Make a cut](#cut-a-window) · [Ray hits](#how-rays-see-a-cut) · [Transparent layers](#overlapping-transparent-surfaces) · [Scene checks](#check-a-scene)

## Cut a window

Start with a closed wall. Give it some thickness and make its triangle faces point outward. Suppose the wall lies across X and Y and is 0.2 units thick along Z. A centered box measuring 2 × 1 × 0.5 cuts all the way through it.

1. Add `StaticCsgMeshComponent` to the wall entity. For a mesh driven by skinning, use `SkinnedCsgMeshComponent`.
2. Add `CsgCutterComponent` to a second entity. Use the same `receiverGroup` on both. A group can contain several receivers and several cutters.
3. Choose `s_CsgBoxShapeName`. Store **half** the width, height and depth in `CsgBoxShapeParameters`.
4. Place the cutter at the center of the opening. Check that its front and back extend past the wall. A shallower cut can leave a recess.
5. Move the cutter. The opening, cap faces, shadows and indirect light should follow it.

This ADHD fragment assumes `wall` and `opening` are existing entities. The opening has a transform. The helper `AppendPOD` writes the parameter record into the byte vector.

```text
mut StaticCsgMeshComponent receiver = wall.addComponent<StaticCsgMeshComponent>();
receiver.receiverGroup = "room/windows";

mut CsgCutterComponent cutter = opening.addComponent<CsgCutterComponent>();
cutter.receiverGroup = receiver.receiverGroup;
cutter.shapeType = s_CsgBoxShapeName;
CsgBoxShapeParameters box = CsgBoxShapeParameters();
box.halfExtents = f32x4(1.0f, 0.5f, 0.25f, 0.0f);
cutter.parameterBytes.clear();
AppendPOD(cutter.parameterBytes, box);
```

See the [component definitions](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/components.adhd), [working cutter helpers](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_smoke_helpers.adhd) and [example scene](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_visible_scene.adhd).

| Field | Default | What to check |
| --- | --- | --- |
| `receiverGroup` | `s_NameNone` | Give each independent set a distinct name. Matching groups share cutters. |
| Receiver `enabled` | `true` | Turn off all cuts on this receiver. |
| `affectOpaquePass`, `affectTransparentPass` | Both `true` | Select the material passes that use the cut. Check both for a mixed mesh. |
| Cutter `shapeType` | `s_NameNone` | An active cutter still needs a shape. |
| `active` | `true` | Set to `false` to remove this cutter's effect on the group. |
| `syncFromTransform` | `true` | Use the entity transform when the renderer can form an inverse. |
| `worldToShape`, `shapeToWorld` | Identity matrices | The [transform resolver](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/frame_state.adhd) uses these if sync is off, the transform is absent or inversion fails. Keep the two matrices inverse to each other. |

## Built-in shapes

Each [built-in cutter](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/built_in_shapes.adhd) uses a single 16-byte record with four 32-bit floats. Dimensions are local to the cutter. An empty `parameterBytes` uses the registered defaults. A nonempty record must match the declared size. Replace the bytes when changing shape.

| Name | Field and order | Default | Shape |
| --- | --- | --- | --- |
| `s_CsgPlaneShapeName` | `normalDistance` as normal XYZ and offset W | `(0, 1, 0, 0)` | Signed value `Dot(point.xyz, normal.xyz) + W`. The negative side is inside. |
| `s_CsgBoxShapeName` | `halfExtents` as XYZ and padding | `(1, 1, 1, 0)` | A box centered on the local origin. |
| `s_CsgSphereShapeName` | `radius.x` | `(1, 0, 0, 0)` | A sphere centered on the local origin. |
| `s_CsgCapsuleShapeName` | `radiusHalfHeight` as radius and half height | `(1, 1, 0, 0)` | A segment along Y with round ends. Total height is `2 × (halfHeight + radius)`. |

A plane has no finite box. A capsule needs a positive radius and a nonnegative half height. For example, radius 0.25 and half height 0.75 give a capsule two units tall.

For a custom shape, implement `INwbCsgShapeEvaluator` with `[csg_shape("nickname")]` under a configured shader root. Register a matching `CsgShapeTypeDesc` and `ICsgShape` implementation through `RendererSystem::csgShapeRegistry()`. The [shader discovery](https://github.com/limztudio/NWBLot/blob/main/impl/assets_graphics/cook_graphics_volume_pipeline.adhd) and [runtime registry](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/shape_registry.adhd) must agree on the nickname and parameters. The name determines the [GPU ID](https://github.com/limztudio/NWBLot/blob/main/impl/assets_csg/shape_id.adhd). Registration order does not affect it. Both stages reject ID collisions. The descriptor needs the byte count, compatible defaults and a bounds callback. The [inline layout](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/shape_types.adhd) holds up to two float4 records. Supply a signed-distance evaluator for CPU cuts. Verify support in the ray path too. Registering a raster shape alone does not define how a ray intersects it.

## How a cut reaches the screen

For each camera ray, a **span** is a range of distances inside a receiver. A cutter has its own ranges. The renderer removes only the part where they overlap.

Suppose the camera ray enters a wall at distance 4 and leaves at 7. A cutter covers distances 3 to 5. The removed section is 4 to 5. The first visible wall surface is now the cap at 5. If the cutter continues to 8, there is no wall on this ray. A second wall at 10 is unaffected.

### Prepare the frame

[Frame preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/frame_state.adhd) groups active cutters into ranges. `CsgFrameReceiverLookup` maps group names to those ranges. `CsgFrameState` counts work and separates static and skinned draws for the opaque and transparent passes.

[Bounds checks](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/clip_bounds.adhd) reject a finite cutter that misses the receiver. A finite overlap can shrink the affected [screen rectangle](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/work_region.adhd). An unbounded plane uses the receiver bounds. A valid bound that cannot prove separation keeps the work eligible. Empty frames skip interval processing.

The [bindless context](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/context_types.adhd) points to receiver ranges, cutters and the images for this frame. The [GPU task graph](GPU-Task-Graph) orders uploads, clears, interval writes and reads. A clipped draw needs the matching interval producer. Missing required resources make preparation fail. A draw without a cut needs no such producer.

### Find the visible faces

1. **Record the receiver faces.** The [surface pass](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/receiver_surface_ps.adhd) stores the receiver ID, front or back face and FP32 depth for each crossing in the affected area.
2. **Build and cut solid spans.** The [interval combine shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/interval_combine_cs.adhd) pairs two opposite faces of one receiver directly when possible. For more events, it groups by receiver, sorts by depth and tracks winding separately for each receiver. It searches the active cutters for each receiver, clips the cutter intervals to the spans and writes the removed intervals.
3. **Draw the G-buffer.** The [raster task](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/deferred_gbuffer_stages.adhd) clears color and depth and draws ordinary meshes, clipped meshes and caps in one pass. Clipped draws discard removed fragments. The [cap shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/interval_cap_fill_ps.adhd) draws exposed cutter boundaries with a `LessOrEqual` depth test.

### Storage limits and cap depth

These [camera limits](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/constants.adhd) bound the per-pixel search and its output. The [ray limits](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/ray_constants.adhd) apply to separate scene queries.

| Storage or search | Limit |
| --- | ---: |
| Cutter candidates retained by the camera search | 4 |
| Intervals per cutter in the camera search | 8 |
| Peel and refinement step counts | 128 and 12 |
| Receiver face events per pixel | 32 |
| Receiver spans per pixel | 16 |
| Removed intervals per pixel | 16 |
| Scene ray cutters per receiver | 8 |
| Scene ray crossing capacity | 64 |

Unpaired faces can mark a span as ambiguous. Span flags use bit values 1 for ambiguity, 2 for span overflow and 4 for event overflow. Check these before tuning a depth tolerance.

[Cap sampling](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/removed_cap_sample.adhd) keeps projected depth in `.y` and distance along the camera ray in `.w`. Projected depth decides visibility. The ray distance gives a physical point for lighting. A cap may use a neighbor one pixel away. Receiver discard uses the current pixel. For direct shadows, the cap must own the final depth. This prevents a cap behind another object from moving that object's shadow origin.

## How rays see a cut

A ray can cross the wall outside the camera view. It needs geometry in the scene, since the screen intervals describe only camera rays. The [hardware collector](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/ray_collect_hw.adhd) and [software collector](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/ray_collect_sw.adhd) feed the same [ray resolver](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/ray_resolve.adhd).

- Cooked triangle membership tells the resolver which components enclose a solid. On closed components, oriented crossings establish the interior. The resolver subtracts the union of the cutter intervals. A remaining boundary can be an original face or a cut wall.
- Open or flat components keep their clipped surface hits. They have no solid interior to cap. A mixed receiver can have both kinds of component.
- Bounds can reject a miss early. A box around a wall cannot tell whether the ray passes through its opening. The resolver must still check the actual crossings.
- Unsupported shapes, too many crossings, invalid topology and an ambiguous normal have distinct failure flags. Each lighting effect handles failures separately. A failed query cannot prove a clear path.

[Global illumination](Global-Illumination) needs the receiver pose and cuts for its scene. [Shadows](Shadows) can use a retained light-space capture. Its fallback must use the matching cutter transforms. For a rigid pose change, the renderer can transform the ray into the selected geometry while preserving its distance parameter. Check that geometry and material changes invalidate stale captures. See [ray tracing](Ray-Tracing) and the software [BVH](BVH) for the two search paths.

## Overlapping transparent surfaces

Two panes can cross so that the nearer pane changes from pixel to pixel. Sorting whole objects cannot represent that order. The renderer estimates how much light passes through depth ranges. The code calls this method **AVBOIT**. It shares the view, material hook, CSG data, and BXDF dispatch with opaque rendering.

**Extinction** measures how much light is lost. **Transmittance** is the fraction that gets through. For coverage `a`, the [shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/common.adhd) computes `-log(max(1 - a, epsilon))`. Extinction adds across layers. Two panes with 50% coverage each pass about 25% of the background. This example ignores their own color and reflection.

### Order of work

The [transparent stage](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/task_graph_stage.adhd) prepares the targets and clears old data as needed. Transparent CSG prepares its own intervals after earlier consumers finish using the shared images. If refraction is active, the renderer captures the primary glass before counting the other layers.

| Pass | Input and output |
| --- | --- |
| [Occupancy and extinction](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/occupancy_ps_authoring.adhd) | Mark occupied virtual slices and splat fragment extinction into low-resolution cells across up to two adjacent virtual slices. |
| [Depth warp](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/depth_warp_cs.adhd) | Map the occupied virtual slices into physical storage, merging neighboring ranges as needed. |
| [Integration](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/integrate_cs.adhd) | Walk from front to back. Store transmission up to each slice as `exp(-accumulatedExtinction)`, then add that slice's loss. |
| [Color accumulation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/accumulate_ps_authoring.adhd) | Shade the surface. Weight its color by coverage and sampled transmission. Separate fragments in front of the primary glass from those behind it. |
| [Composite](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/composite_cs.adhd) | For an ordinary pixel, add transparent color to the opaque image multiplied by the remaining transmission. For glass, combine the foreground, transmitted view and glass reflection. |

The [volume layout](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/types.adhd) divides each image dimension by four and rounds up. At 1920 × 1080, it has 480 × 270 cells. There are 128 virtual depth slices and 64 physical slices. A coverage word has 32 bits. A packed extinction word has four 8-bit samples. The fixed scale is 45.985905. The [transmittance sampler](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/accumulate_transmittance.adhd) subtracts two virtual slices to reduce self-occlusion, interpolates the warped slice coordinates, and samples the volume with linear filtering.

The [integration shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/integrate_cs.adhd) starts with neutral transmission of one. It skips empty leading slices. An overflow marker still counts even when a packed word wraps to zero. Accumulated extinction saturates at 16. The low-resolution weights make this an approximation. Very close layers can share a slice.

## Camera refraction

A transparent surface with a finite IOR above 1 can bend the camera view, even at zero coverage. The capture chooses one primary per pixel. The other passes leave that primary out of their sums. A foreground particle stays at its camera pixel while a background stripe can move.

Hardware can find the geometric exit from a volume. A CSG exit uses the cut face's normal. The screen path takes up to 24 depth steps and uses unit thickness when there is no measured exit. See [Refraction](Refraction) for material setup, tile scheduling, fallbacks and diagnostics. See [Reflections](Reflections) for the light that bounces off the same surface.

## Caustics

A curved glass object can focus light onto the floor. Use a refractive material, a supported closed optical boundary and a light with `enableCaustics` on. Check [Caustics](Caustics) for photon tracing, receiver filtering and failure cases. Test the light pattern separately from the camera image. A good camera refraction result alone does not show that the light traveled through the opening.

## Edit the mesh on the CPU

The [editing API](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/deform_edit.adhd) can generate real vertices and triangles. A [vertex](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/deform_types.adhd) carries position, normal, tangent, UV and color. Each active cut supplies a shape name, a world-to-shape matrix and parameter values. The default distance tolerance is `0.00001`. `fillCaps` defaults to `true`.

1. Use `CheckCsgDeformCutsViability` to check the input geometry, active cuts and options.
2. Call `PreviewCsgDeformCuts` for trial output. The [rebuild](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/deform_rebuild.adhd) applies cuts in order. It splits crossing edges, interpolates attributes, keeps the remaining shell and can fill ordered boundary loops.
3. Check the result. The [limits](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/deform_types.adhd) allow up to 1,048,576 vertices and 1,048,576 triangles. Inspect input and output counts, applied cuts and cap triangles.
4. Call `CommitCsgDeformCuts` with the same inputs. The destination `AllocationIdentity` must own both output arrays. A wrong owner returns `InvalidOutputArena` before either array changes. With valid ownership, commit calls the same preview implementation.

Preview and commit return `Expected<CsgDeformStats, CsgDeformFailure>`. The failure includes the reason and statistics. Check `EmptyInput`, `NonFiniteInput` and `InvalidTopology` first. For a valid mesh, inspect `InvalidCutter`, `CapLoopFailed`, `NoKeptGeometry` or `TooLarge`. A cut that removes the whole mesh has no kept geometry.

## Check a scene

These Windows x64 commands run the [visible fixture](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_visible_scene.adhd) on the normal and forced software routes. See [Build and verification](Build-and-Verification) for other presets. A display is required.

```powershell
python -m launcher build nwb_csg_visible_smoke --arch x64 --config dbg
ctest --preset windows-clang-dbg -R "^nwb_csg_gi_(cap_state|overlapping_spans)(_software)?_smoke$" --output-on-failure
```

The [sequence driver](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_gi_temporal_smoke.py) takes 32 samples after warm-up. It waits for graphics frame 360 and at least 30 more seconds of live rendering. The default interval is eight frames. An interval of one records consecutive frames with serialized readback. Compare the same view and interval across both routes.

| Problem | First check |
| --- | --- |
| No hole | Check matching groups, pass switches, the shape byte count and the transform. Try an oversized box through a closed cube. |
| Hole with a missing wall | Inspect the `normal` and `position` views. In `cap_state`, red means a removed interval, green a visible cap and blue ownership of completed depth. The [fixture](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_gi_temporal_smoke.py) requires all three at four central probes and throughout the 12-pixel capsule rim block in every capture. |
| One receiver hides another's cap | The overlapping `span_state` test expects two spans, zero flags and four events at the shared plane center. The other centers expect one span, zero flags and two events. |
| Light still sees a solid wall | Compare `direct` and `indirect` views. Check closed membership, cutter limits and the captured light-space pose. |
| A cut pane appears twice | Check the transparent pass flag, primary identity and the split between foreground and background. |

The [test registrations](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/CMakeLists.txt) include static, animated and overlapping scenes. Run `nwb_csg_refraction_capture_smoke`, `nwb_csg_reflection_capture_smoke` and `nwb_csg_caustic_capture_smoke` after building their fixtures to check each optical effect. The [CSG unit suite](https://github.com/limztudio/NWBLot/blob/main/tests/unit/csg/suite.adhd) covers registry and mesh editing behavior.
