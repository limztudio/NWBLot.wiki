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

The same scene lists the systems it needs under `asset.subsystems`. Some of these systems come from the engine, so their names start with `engine/`.

## 3. Build the project

Run this from the repository root after you [install the tools](Build-and-Verification).

```sh
python -m launcher testbed --config dbg
```

Use `python3` on Linux. The build finds the files the scene needs. It converts them into data the engine can load quickly. This step is called **cooking**.

## 4. Follow the first frame

The loader opens the cooked data. Testbed creates a world and loads the scene. Systems in the world update the objects. The renderer sends work to the GPU, and the window shows the result.

If the plane is missing, first check its name in the scene file. Then check the cook log for missing files. If both look right, check the [startup log](Diagnostics-and-Telemetry) and follow the [renderer](Renderer-Frame-Flow).

## Choose a next step

- [Engine concepts](Engine-Concepts) explains what a world, a system, and a frame do.
- [Asset flow](Asset-Flow) shows how the build finds the model and its materials.
- [Code reading guide](Code-Reading-Guide) links to the functions that run the example.
