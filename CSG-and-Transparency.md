# CSG and transparency

Constructive solid geometry (CSG) lets you cut one shape out of another. For example, put a box through a wall to make a window. Move the box and the opening follows it. The wall keeps its original mesh.

## Cut a window

1. Add `StaticCsgMeshComponent` to the wall. Use `SkinnedCsgMeshComponent` for a mesh that moves with a skeleton.
2. Add `CsgCutterComponent` to another entity. Give the wall and the cutter the same `receiverGroup`. This lets one cutter affect several parts of a wall.
3. Set `shapeType` to `s_CsgBoxShapeName`. Supply the box parameters in `parameterBytes`. A box takes half the size along each axis. For a box that measures 2 by 1 by 0.5, use 1, 0.5 and 0.25.
4. Place the box so it reaches through both sides of the wall. With `syncFromTransform` on, the cutter follows its entity.
5. Keep `enabled` on for the wall and `active` on for the cutter. Check `affectOpaquePass` and `affectTransparentPass` if the wall has more than one material.

The [built-in shapes](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/built_in_shapes.adhd) also include planes, spheres and capsules. See the [example scene](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_visible_scene.adhd) for setup. To change the mesh itself, use the [mesh editing functions](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_csg/deform_edit.adhd) to check and preview the cut before you commit it.

## How a cut reaches the screen

The renderer records where a camera ray enters and leaves the wall. It does the same for the cutter. It removes the parts inside the cutter and draws the exposed faces around the opening. These faces are called caps.

A closed mesh with consistent triangle winding helps the renderer tell the inside from the outside. If a cap disappears, check the mesh from both sides. Check the shadow through the hole too. [Ray tracing](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/ray_resolve.adhd) also has to account for the cut. Its [limits](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/csg/ray_constants.adhd) include eight cutters per receiver and 64 crossings.

## Overlapping transparent surfaces

The renderer divides the view into depth ranges. It estimates how much light each layer blocks and how much light reaches the camera. It then combines the color of the layers with the opaque image. This allows sheets of glass to overlap without sorting entire objects by distance.

## Camera refraction

Refraction bends the view through glass. Give the transparent material a finite index of refraction above 1. The renderer picks one main glass surface per pixel and keeps its color out of the regular transparency sum so it appears only once.

With hardware ray tracing, rays can find the exit from the glass and the scene beyond it. The software path searches the depth image for up to 24 steps. If it finds no suitable hit, it can use the view straight through the glass.

To check the glass, call `setRefractionDiagnosticsEnabled(true)` on the renderer. Use `tryGetLatestRefractionStatistics()` to read the results once a frame has finished.

## Caustics

A bright patch of light on the floor under glass is a caustic. Mark the material as `refractive` and turn on `enableCaustics` on the light. Hardware uses inline ray queries. Software searches a tree of scene bounds on the GPU. Both paths collect and filter the light that lands on nearby surfaces.

## Check a scene

Run `nwb_csg_refraction_capture_smoke` to check the view through a cut. Run `nwb_csg_caustic_capture_smoke` to check the light that passes through it. [Build and Verification](Build-and-Verification) explains how to run a named test.

See [Renderer feature paths](Renderer-Feature-Paths) for hardware requirements and [Reflections](Reflections) for the image reflected by the glass.
