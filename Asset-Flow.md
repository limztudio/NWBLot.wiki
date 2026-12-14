# Asset flow

An asset is a piece of data the engine can load. A model, a texture, and a material are all assets. **Cooking** turns the files you edit into the binary data the game reads.

## Follow the ground in Testbed

Start in the [Testbed asset folder](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets). Follow the names in these files to see how the ground reaches the screen.

1. [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb) sets `project/scenes/main` as the first scene.
2. [scenes/main.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb) lists the ground entity and the systems the scene needs.
3. [entities/ground_plane.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/entities/ground_plane.nwb) gives the ground a model, a material, and a shape for physics.
4. [meshes/ground_plane.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/meshes/ground_plane.nwb) defines four corners and two triangles. It also defines a model that uses this mesh.
5. [materials/mat_white_opaque.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/materials/mat_white_opaque.nwb) sets the color and names the shaders that draw the ground.

The entity refers to its model as `project/meshes/ground_plane/model`. The last `model` picks the model inside the file. Use `project/meshes/ground_plane/plane` to refer to the mesh itself.

## What happens when you build

The [asset pipeline](Asset-Pipeline) follows these links, checks the data, and packs it into a volume called `graphics`. The build also gives the cooker a list of GPU programs from the engine.

When Testbed starts, the loader opens that volume in its `res` folder. `AssetManager` looks up each asset by name and type. The model system creates the objects. The renderer uses their geometry, positions, and materials to draw the scene.

## Choose what to edit

| Goal | Where to start |
| --- | --- |
| Change the shape | [Mesh, model, and skinning](Mesh-Model-and-Skinning) |
| Change the color or lighting | [Shader and material system](Shader-and-Material-System) |
| Add another object | [Runtime and ECS](Runtime-and-ECS) |
| Find a missing asset | [Cooked volumes](Cooked-Volumes) |

Build Testbed again after editing the source files. Check that you launch it with the resources from that build.
