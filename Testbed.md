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

## Try three short checks

### Watch a collision

In **Default**, press **F1** to see physics details. While the scene is running, drag an object with the left mouse button. Let go above the ground. Press **Space** in camera mode to pause. Press **.** several times to follow the fall one step at a time. A pause releases a physics grab.

Save a snapshot with **F5** before a collision and restore it with **F9** to inspect the same starting state again. The snapshot lives in memory. Switching the physics scene clears it.

### Use the character and vehicle

Choose **Showcase** in the scene controls. **Tab** cycles through Camera, Character and Vehicle. In Character mode, movement follows the camera's horizontal direction. **Space** jumps when grounded. In Vehicle mode, use **W** for throttle, **S** to slow down or reverse and **A** or **D** to steer. **Space** applies the handbrake.

If a key seems to do nothing, check the mode and whether a text field owns keyboard input. Select Camera again before using **Space** to pause.

### Separate physics load from drawing load

Choose **Stress** in the scene controls to create 240 dynamic bodies and 36 joints. Watch what happens when you pause physics. To measure the cost of glass, shadows and bounced light together, use the [rendering stress test](Rendering-Stress-Test).

## Find the part you want to change

- [Project settings](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb) name the start scene. [The scene](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb) lists the character, the ground, and the systems it needs.
- [Project entry](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd) sets the title, requests HDR10 output, and creates the world.
- [Project code](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) handles input and updates the scene. Search for `onStartup` or `Key::F1`.
- [Physics scenes](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/physics_scenes.adhd) define the Default, Stress, and Showcase modes. The Stress mode here exercises physics. The [rendering stress test](Rendering-Stress-Test) is a separate program.
- [Testbed shaders](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets/shaders) define how the materials look.

## Follow a click in code

`keyboardUpdate` and the pointer callbacks in [project.adhd](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) collect input. The project checks whether the UI wants the event. [Picking and grabbing](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/physics_interaction.adhd) use the pointer and viewport to select an object. `ApplyTestbedGrabPreStep` then updates the grab before a physics step.

The [UI gallery](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/ui_gallery.adhd) contains controls, text, lists and images. See [the skin preview](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/ui_skin_preview.adhd) for the layout and painting code.

## Check the window

Build `testbed` and `nwb_testbed_smoke_assets`. Then run `nwb_testbed_window_capture_smoke` with the [test preset for your machine](Build-and-Verification). The test needs a display and a driver that can copy the window image for inspection.
