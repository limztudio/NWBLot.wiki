# Asset flow

An asset is a piece of data the engine can load. A model, a texture, and a material are all assets. **Cooking** turns the files you edit into the binary data the game reads.

## Follow the ground in Testbed

Start in the [Testbed asset folder](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets). Follow the names in these files to see how the ground reaches the screen.

1. [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb) sets `project/scenes/main` as the first scene.
2. [scenes/main.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb) lists the ground entity and the systems the scene needs.
3. [entities/ground_plane.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/entities/ground_plane.nwb) gives the ground a model, a material, and a shape for physics.
4. [meshes/ground_plane.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/meshes/ground_plane.nwb) defines four corners and two triangles. It also defines a model that uses this mesh.
5. [materials/mat_white_opaque.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/materials/mat_white_opaque.nwb) sets the color and selects the surface and lighting hooks by nickname.

The entity refers to its model as `project/meshes/ground_plane/model`. The last `model` picks the model inside the file. Use `project/meshes/ground_plane/plane` to refer to the mesh itself.

## Read a reference

The same object has several names along this path. Keep track of what owns each one.

| Spelling | What it names |
| --- | --- |
| `CoolStuff/Testbed/assets/meshes/ground_plane.nwb` | A file you can edit. |
| `plane` | A mesh declared inside that file. |
| `project/meshes/ground_plane/plane` | The public name of the mesh. |
| `project/meshes/ground_plane/model` | The public name used by the model component. |
| `project/entities/ground_plane` | The entity listed in the scene. It joins drawing and physics. |

The last lines of the mesh file connect two local declarations.

```text
model model;

model.static_meshes = {
    "plane": {
        "mesh": plane,
    },
};

asset_bunch bunch = [plane, model,];
```

The quoted key `"plane"` names an object inside the model. The value `plane` points to the mesh variable. The bunch makes both the mesh and model available to other files. The [asset types guide](Asset-Types) explains how this works for a skinned object.

## Try a larger floor

The four positions run from −3 to 3 on X and Z. This makes a floor six units wide. The visible surface sits at Y = 0. The separate physics box has half sizes `[3.0, 0.25, 3.0]` and a center at `[0.0, -0.25, 0.0]`. Its top also sits at Y = 0.

To make the floor ten units wide, change each X coordinate from ±3 to ±5. Leave Y and Z alone. Then change the collider's first half size to 5 in the entity file.

```text
collider.half_extents = [5.0, 0.25, 3.0];
```

Rebuild [Testbed](Testbed). Place a small physics object near X = 4 and Z = 0. It should rest on the new part of the floor. If it falls through, check the collider. If it rests in empty space, check the mesh and the model reference. If it slides or bounces too much, look at `collider.friction` and `collider.restitution`.

## What happens when you build

The [asset pipeline](Asset-Pipeline) follows these links, checks the data, and packs it into a volume called `graphics`. The build also gives the cooker a list of GPU programs from the engine.

When Testbed starts, the loader opens that volume in its `res` folder. `AssetManager` looks up each asset by name and type. The model system creates the objects. The renderer uses their geometry, positions, and materials to draw the scene.

## What the scene loads

The scene describes what starts with it and what its subsystems will need later.

- `asset.subsystems` names registered subsystems or uses configured declarations that set up the scene’s ECS systems. Testbed includes the renderer, mesh, deferred lighting, BVH, shadows, GI, reflections, skinning, UI and physics.
- `asset.entities` lists the objects to create on scene load. It includes the character and the ground.
- A configured subsystem declares typed resources it uses during play. For example, Testbed’s `physicsBoxPrefab` points to `project/prefabs/physics_box`, which supplies the entity to spawn.

If a file sits under the project root but never appears in the cooked volume, trace the references back to `project.nwb`. Declare resources needed by a subsystem in typed asset-reference fields so the dependency step can find them.

## Choose what to edit

| Goal | Where to start |
| --- | --- |
| Change the shape | [Mesh, model, and skinning](Mesh-Model-and-Skinning) |
| Change the color or lighting | [Shader and material system](Shader-and-Material-System) |
| Add another object | [Runtime and ECS](Runtime-and-ECS) |
| Find a missing asset | [Cooked volumes](Cooked-Volumes) |

Build Testbed again after editing the source files. Check that you launch it with the resources from that build.
