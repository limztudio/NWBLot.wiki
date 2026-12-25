# Renderer

`RendererSystem` turns a scene into the image you see in the window. It reads the active camera, lights, meshes, transforms and materials from the [ECS world](Runtime-and-ECS). It also reads any shapes that cut into a mesh.

## Follow one object

Imagine a red box on the floor under a light.

1. The camera sets the view. The box's transform puts it in the room.
2. The mesh supplies the triangles. The material describes the red surface and how it reflects light.
3. The renderer stores visible surface data in a set of images called the **G-buffer**. These images hold details such as depth, surface direction and material type.
4. A shadow pass checks which parts of the floor can see the light. Global illumination adds light that bounces from nearby surfaces. The red box can tint the floor.
5. The lighting pass reads the G-buffer and adds the light contributions. This is called **deferred rendering** because the engine shades the surface after it finds the visible pixels.
6. The renderer combines the scene with reflections and transparent layers. It then blends in the user interface and sends the image to the display.

If you change the box to glass, the renderer also needs to know how much light passes through it. The [transparency passes](CSG-and-Transparency) collect that information. See [Renderer Frame Flow](Renderer-Frame-Flow) for the order of work.

## Follow a glass ball

Place a glass ball above a white floor, with a red wall behind it and a directional light above. Use a closed mesh with outward faces. Give it a [closed optical boundary](Caustics#set-up-a-scene). The [gallery material](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/assets/smoke/refraction/materials/gallery_glass.nwb) is a small example of a refractive material.

**Start at the light.** Pick a spot on the floor under the ball. The [shadow pass](Shadows) measures the light that reaches that spot. A wide light can leave a soft edge. The [caustic pass](Caustics) sends light through the ball and finds where it lands. A bright patch can lie inside a shadow because the glass bends light toward part of the floor.

**Look at the wall.** Light from a colored wall can reach the floor even where it has no direct view of the light. [Global illumination](Global-Illumination) stores samples on surfaces and reuses them as the camera moves. Give a new view time to collect samples when checking the color.

**Start at the camera.** Pick a pixel near the edge of the ball. The [reflection](Reflections) can show the room on the camera's side. The [refraction](Refraction) can show a bent view of the wall beyond the ball. The renderer keeps the reflected light from the glass separate from the light reflected by the opaque scene.

**Move the camera.** A caustic belongs on the floor. A reflection can slide across the ball as you move. A screen trace can lose a reflected object when it leaves the view. [Ray tracing](Ray-Tracing) can find objects in scene geometry beyond the view. The [BVH](BVH) explains how a shader can search that geometry quickly.

**Add a cut.** If a cutter crosses the ball, look at both the outline and the floor. The visible cut, the shadow and the paths through the remaining glass all need to agree about which parts are solid. See [CSG and transparency](CSG-and-Transparency).

## Where to make a change

| Goal | Start here |
| --- | --- |
| Change a model or animate a mesh | [Mesh, Model, and Skinning](Mesh-Model-and-Skinning) |
| Change how a surface reacts to light | [Shader and Material System](Shader-and-Material-System) |
| Cut a hole or draw glass | [CSG and Transparency](CSG-and-Transparency) |
| Choose how to trace a mirror | [Reflections](Reflections) |
| Check which effects the GPU can run | [Renderer Feature Paths](Renderer-Feature-Paths) |
| Add a pass that reads another pass's output | [GPU Task Graph](GPU-Task-Graph) |
| Change display brightness or color | [HDR10 Presentation](HDR10-Presentation) |

## Connect the renderer to a project

[RendererSystem](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/module.adhd) is both an ECS system and a render pass. Use its public settings to control individual effects. Check the return value when a setter validates the input.

The [Testbed scene](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb) selects `renderer`, `mesh`, and other subsystems. The [renderer subsystem](https://github.com/limztudio/NWBLot/blob/main/impl/subsystems/renderer.adhd) installs the renderer for the world. Mesh skinning and soft bodies supply deformed geometry. Physics can update instance transforms on the GPU. The UI draws into its own layer, which the renderer reads at the end of the frame.

## Add a renderer feature

A project can attach a pass through [`IRendererFeature`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/render_feature.adhd). Pick the stage from the data the pass needs.

| Stage | Example | Useful inputs |
| --- | --- | --- |
| `AfterGBuffer` | Mark edges where two objects meet. | Depth, normals and world positions |
| `AfterOpaqueLighting` | Examine the lit scene before combining it with glass. | Opaque color and surface data |
| `AfterComposite` | Apply a color adjustment to the combined view. | Composite color and frame size |

1. Implement `featureName` and `stage`. Register the feature with `addRenderFeature`. The renderer holds a reference, so keep the feature alive until it is removed.
2. Create size-dependent resources in `validateResources`. Release them in `invalidateResources`. Use `invalidateShaderPipelines` when a shader changes.
3. Read the world in `prepareFrame`. In `declarePasses` use the resources supplied for this frame. A graph ID tells the scheduler what the task accesses. A texture handle lets the shader access it. A pass often needs both.
4. Connect the first task to the incoming dependency. Return the last task ID. A successful empty result keeps the incoming dependency when there is no work. An error or an invalid task ID stops declaration.

See [frame flow](Renderer-Frame-Flow) for the surrounding passes and [GPU task graph](GPU-Task-Graph) for resource access and lifetime.
