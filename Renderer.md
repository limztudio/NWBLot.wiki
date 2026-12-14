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

[The Testbed setup](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_world_interop.adhd) shows how to register the systems. Mesh skinning and soft bodies supply deformed geometry. Physics can update instance transforms on the GPU. The UI draws into its own layer, which the renderer reads at the end of the frame.
