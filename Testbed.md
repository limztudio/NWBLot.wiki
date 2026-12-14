# Testbed

Testbed is a sample project you can run and edit. It shows how a project loads a scene, accepts input, runs physics, and draws a user interface.

## Open the scene

Run this command from the repository root. Use `python3` on Linux.

```sh
python -m launcher testbed --config dbg
```

The launcher prepares the scene and starts the app in its runtime folder. Add `--build-only` to stop after the build. See [Build and verification](Build-and-Verification) for setup.

## Try the controls

Click in the scene so that a text field or panel does not take the input. In camera mode, try pausing the simulation and stepping through a collision.

| Input | Action |
| --- | --- |
| Hold the right mouse button and move the mouse | Look around |
| **W / S** and **A / D** | Move forward or back and left or right |
| **E / Q** | Fly up or down |
| **Shift** | Move faster in fly mode |
| Left mouse button | Grab an object, then release it |
| Mouse wheel | Change fly speed, camera distance, or grab distance |
| **Tab** | Cycle through control modes |
| **Space** | Pause or resume physics in camera mode |
| **.** | Pause and advance one physics step |
| **F1** | Show or hide physics details |
| **F5 / F9** | Save a physics snapshot in memory or restore it |
| **R** | Reset the scene |

## Find the part you want to change

- [Project settings](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb) name the start scene. [The scene](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb) lists the character, the ground, and the systems it needs.
- [Project entry](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd) sets the title, requests HDR10 output, and creates the world.
- [Project code](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) handles input and updates the scene. Search for `onStartup` or `Key::F1`.
- [Physics scenes](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/physics_scenes.adhd) define the Default, Stress, and Showcase modes. The Stress mode here exercises physics. The [rendering stress test](Diagnostics-and-Telemetry) is a separate program.
- [Testbed shaders](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets/shaders) define how the materials look.

## Check the window

Build `testbed` and `nwb_testbed_smoke_assets`. Then run `nwb_testbed_window_capture_smoke` with the [test preset for your machine](Build-and-Verification). The test needs a display and a driver that can copy the window image for inspection.
