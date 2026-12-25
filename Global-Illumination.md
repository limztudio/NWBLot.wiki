# Global illumination

Put a red wall beside a white floor. Light the wall and shade the floor. Some red light should reach the floor even where the lamp cannot shine directly. **Global illumination (GI)** estimates this bounced light. It gives the floor a soft red tint. A sharp image of the wall in polished metal belongs to [Reflections](Reflections).

The renderer stores light at small patches on surfaces. Each patch is a **surfel**. It has a position in the world, a normal that points away from the surface, a radius, and a record of incoming light. A surfel can serve many pixels. When the camera moves, the patch stays at its world position.

[Frame steps](#follow-the-light-through-a-frame) · [One ray](#what-one-ray-measures) · [Quality settings](#ray-budget-and-image-size) · [Missing light](#check-a-missing-bounce)

## Follow the light through a frame

1. **Find visible surfaces.** The geometry buffer, or G-buffer, supplies a world position and normal for each visible pixel. The spawn pass tries a point per 16 × 16 pixel tile. It skips a point with no usable normal.
2. **Find or add a patch.** A spatial hash turns a 3D cell address into a list of nearby surfels. If a patch covers the point, the pass marks it as seen. Otherwise it tries to take a free slot. A new patch can start with light from nearby patches in a saved copy of the field.
3. **Trace light.** Selected patches send rays into the half of the world above their surface. The closest hit tells the shader which surface can send light back. The shader shades that hit and adds a share of the light stored near it.
4. **Store the result.** Each patch keeps four numbers per color channel. These are low-order spherical harmonics. They describe how the incoming light varies with direction. This compact form works well for soft light. It loses sharp detail.
5. **Gather for the camera.** The resolve pass looks up patches near each sampled pixel. It gives more weight to close patches with similar normals and enough samples. It writes incoming light in RGB and coverage in alpha.
6. **Return to full size.** Live deferred lighting can upsample the reduced result during shading. Lagged lighting reads a separate prepared history target. The live gather checks a 2 × 2 group of resolved samples, weights them by screen position, world distance and coverage, and rejects normals with a dot product below 0.5. Lighting blends from ambient to gathered light as coverage rises.

**A dark pixel and an empty cache have different meanings.** With full coverage, dark RGB means the field found little light. With zero coverage, lighting uses the ambient estimate. At half coverage, it mixes those two colors equally.

## How patches share space

The grid uses cells 0.6 world units wide. Each surfel has a default radius of 0.9. The pool has 16,384 slots. The hash has 262,144 buckets. Different cells can land in one bucket, so the shader also checks the cell address.

For a patch to cover a new point, all of these checks must pass.

- Both points belong to the same cell.
- The dot product of their unit normals is at least 0.9.
- Their distance is at most 75% of the radius. With the default radius this is 0.675 world units.
- Each point lies within 0.05 world units of the other surface's plane.

For example, a floor and a wall can share a cell at a corner. Their normals meet at a right angle. Their dot product is zero. The floor patch cannot prevent a wall patch from being created.

A new patch looks in its own cell and the cells one step away on each axis. It can borrow a starting estimate from live neighbors with at least two samples. A borrowed estimate counts as one sample. A patch unseen for more than 60 frames returns to the free list. This lets a camera travel through a scene larger than the pool can hold at once.

## What one ray measures

The shader moves the origin 0.05 world units along the normal to avoid hitting the starting surface. It traces from distance 0.001 to 10,000. A miss adds zero to this estimate.

At a hit, the shader turns the normal toward the incoming ray. It sums direct light using the angle to each light. It picks the contributing light with the largest positive normal dot product for **one** shadow test. If blocked, that test zeros the entire direct sum at the hit. This saves rays. With several lights it can make the bounce too dark or too bright. The visible surface has its own [shadow calculation](Shadows).

For another bounce, the shader gathers light from a snapshot of the field near the hit. It caps each channel of that extra light at 4. It multiplies both direct and bounced light by the hit's diffuse color. The snapshot lets a wall pass light on to a floor without reading a patch that another thread is still writing. Changes can take several updates to spread.

| Tracing path | How it finds a hit |
| --- | --- |
| Hardware | An inline ray query searches the scene acceleration structure. With CSG active, it searches ordinary geometry and checks cut receivers separately. |
| Software | A compute shader walks the scene [BVH](BVH) and then a mesh BVH. For a cut receiver it uses the CSG hit rules. |

Both paths check cut geometry for the closest hit and for the shadow ray. A removed strip should let light through. A cap can return its own color. A retained open triangle can still bounce light. See [CSG and transparency](CSG-and-Transparency) and [Ray tracing](Ray-Tracing).

## Ray budget and image size

The first update can trace all live slots. Once the field is seeded, the shader rotates through four groups of slots. A sample count measures accumulated estimates. One estimate can contain many rays.

| Sample count before an update | Rays for that update | How directions are chosen |
| --- | ---: | --- |
| Below 8 | 64 | Spread across 16 regions of the hemisphere. |
| 8 or more | 12 | Four spread out and eight guided toward regions that returned bright light. |

The guide divides directions into four angles around the normal and four height bands. The shader corrects for how often it chooses each direction. Otherwise a bright region would count too much. The old estimate gets weight `n / (n + 1)`, where `n` is the sample count capped at 64. New light continues to affect a mature patch.

`SurfelGiQualitySettings.maxRaysPerUpdate` caps an update at 1 to 64 rays, with a default of 64. `traceInterval` schedules tracing every 1 to 15 frames and defaults to 1. The update partition rotates only on trace frames. The accumulation cap is `ceil(64 / traceInterval)`.

`SurfelGiQualitySettings.resolveResolution` controls the size of the gather image. Each dimension rounds up after division. The patch pool and ray budget stay the same.

| Choice | Example at 1280 × 900 | Where it is used |
| --- | --- | --- |
| `Half` | 640 × 450 | Renderer default |
| `Quarter` | 320 × 225 | Direct Stress application |

Direct Stress limits updates to 16 rays every three frames outside continuous benchmark modes. The Stress harness accepts `--surfel-gi-resolve-resolution half` or `quarter`. Compare the same camera and lights after the cache has filled. Thin edges may have fewer good neighbors at quarter size.

## Check a missing bounce

After [building the tests](Build-and-Verification), run these window tests on a machine with a display. The example uses the Windows ARM64 debug preset.

```powershell
ctest --preset windows-clang-arm64-dbg -R "^nwb_gi_coverage_probe_capture_smoke$" --output-on-failure
ctest --preset windows-clang-arm64-dbg -L "^csg_gi$" --output-on-failure
```

The first test captures the corner where two perpendicular faces share a cell. Inspect both faces for coverage. If only one receives light, check the spawn tests before changing the number of rays.

The second group compares a pre-cut reference mesh, a live CSG cut and an uncut mesh. It covers automatic and forced software tracing with current and lagged lighting. The checks look for a green cap, light through the opening, retained red surfaces and a separate blue control. Each capture needs at least 360 successful presentations and a further 30 seconds of live warmup. Compare the measured regions in `result.json` under the test's output directory. A skipped route gives no evidence for that route.

## Read the implementation

- [Pool limits and sampling constants](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/surfel/surfel_binding_slots.adhd) and [resolve settings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/quality_settings.adhd)
- [Patch creation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/surfel/surfel_spawn_cs.adhd) and [ray sampling](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/surfel/surfel_trace_common.adhd)
- [Hit lighting](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/gi_trace_common.adhd), [hardware queries](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/gi_hw_trace.adhd) and [software traversal](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/gi_sw_trace.adhd)
- [Gather weights](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/surfel/surfel_gather_field.adhd) and [deferred blend](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/lighting_framework.adhd)
- [Stress settings](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/subsystems/stress_test_subsystem.adhd) and [CSG image checks](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_gi_image_evidence.py)
