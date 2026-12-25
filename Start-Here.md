# Start here

Follow the ground plane in [Testbed](Testbed) from a file on disk to the screen. This example shows which part of the engine to check when an object is missing.

## 1. Find the scene

Open [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb). One line tells Testbed where to start.

```text
asset.start_scene = "project/scenes/main";
```

The path starts with `project/`. It points to an asset in the project. The build tools read that asset from [scenes/main.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb).

## 2. Find the object

Look for `asset.entities` in the scene file. It lists the character and the ground plane. Follow [the ground plane entry](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/entities/ground_plane.nwb) to see which model the object uses.

The same scene lists its subsystems under `asset.subsystems`. Names such as `renderer` and `physics` select registered engine subsystems. The inline `testbed_sub` declaration configures Testbed’s own subsystem.

### Read one entity

The [ground entity](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/entities/ground_plane.nwb) groups five components. Follow the names in `asset.components`.

| Component | What it tells the engine |
| --- | --- |
| `transform` | Where to place the plane |
| `model` | Which shape to draw, here `project/meshes/ground_plane/model` |
| `renderer` | Which material to apply, here `project/materials/mat_white_opaque` |
| `rigid_body` | The ground stays fixed during simulation. |
| `collider` | The solid region that other objects can touch |

The last part of the model path, `model`, names an asset inside [ground_plane.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/meshes/ground_plane.nwb). The file contains a mesh called `plane` and a model that uses it. The `asset_bunch` at the end groups the two.

### Compare the shape you see and the shape you touch

The four mesh corners run from −3 to 3 along x and z. Two triangles form the floor at y = 0. The collider is a box. It has a center at y = −0.25 and a vertical half-size of 0.25. Its top is at y = 0, exactly where the floor appears.

This explains a common problem. A wider visible floor can still let objects fall at the old edge if the collider keeps its old size. The [asset example](Asset-Flow#try-a-larger-floor) shows which values to edit together.

## 3. Build the project

Run this from the repository root after you [install the tools](Build-and-Verification).

```sh
python -m launcher testbed --config dbg
```

Use `python3` on Linux. The build finds the files the scene needs. It converts them into data the engine can load quickly. This step is called **cooking**.

## 4. Follow the first frame

The loader opens the cooked data, loads the project asset, and creates a world from the selected scene. Its subsystems and ECS systems then update the objects. The renderer sends work to the GPU, and the window shows the result.

If the plane is missing, first check its name in the scene file. Then check the cook log for missing files. If both look right, check the [startup log](Diagnostics-and-Telemetry) and follow the [renderer](Renderer-Frame-Flow).

## 5. Make a visible change

Try a [light blue ground material](Shader-and-Material-System#change-the-color-of-the-ground). Rebuild and look at the floor in a lit area. A material edit can change every object that uses that material. To tint just one object, use its own material instance.

If the floor changes color but the shadow looks wrong, check the [light and caster](Shadows). If the color spreads onto a nearby object, check [indirect lighting](Global-Illumination).

## Choose a next step

- [Engine concepts](Engine-Concepts) explains what a world, a system, and a frame do.
- [Asset flow](Asset-Flow) shows how the build finds the model and its materials.
- [Code reading guide](Code-Reading-Guide) links to the functions that run the example.
