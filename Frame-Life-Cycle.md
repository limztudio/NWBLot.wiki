# Frame life cycle

A frame starts with input and a project update. If the application keeps running, the engine can draw and present an image. A successful update alone does not mean a new image reached the screen.

## Who runs the loop?

The [loader](Runtime-Boot) creates `Core::Frame` and the world for the selected scene. It connects its update callback to the frame and shows the window. The frame owns the loop.

## Follow one frame

1. **Read input.** The platform handles window events and updates input. The frame handles clipboard requests and runs queued CPU work that needs the main thread. When audio is active, it also collects finished voices and schedules stream refills.
2. **Update the project.** The loader’s update callback runs scene subsystem updates, ticks the [ECS world](Runtime-and-ECS) unless skipped or quitting, then runs post-updates while the app is still active.
3. **Check for exit.** A quit request ends the update before graphics work starts. Returning `false` from the update reports an error.
4. **Prepare the scene.** The graphics runtime calls the registered render passes. The skinning and soft-body passes prepare geometry before the scene renderer uses it. The UI supplies a separate layer for the final image.
5. **Draw and present.** The [renderer](Renderer-Frame-Flow) builds a graph of GPU tasks. The graphics backend submits the work and presents the image when it can. If frame submission is suspended, the runtime can yield without presenting.
6. **Record results.** When capture is on, the frame records the graph and timing data. To measure the accepted presentation rate, divide the increase in the runtime’s accepted-presentation counter by elapsed time.

## Follow the time passed to the world

Testbed checks the incoming delta before using it for the camera. It multiplies that time by the physics time scale and sets the result through `SubsystemContext.setWorldTickDelta`. During a paused single step, it requests one physics step and passes zero elapsed time. The [physics system](Physics-and-Simulation) keeps its own fixed step. Counting updates alone will give the wrong number of simulation steps.

The world runs `prepare` in order before scheduling updates. When a system submits child tasks, a system that depends on its output waits for those children. A failed world tick returns an error from the loader’s update callback before drawing begins.

## What happens to the image?

1. The graphics runtime checks window visibility and focus. A visible window can draw its first image before it has focus. Later, the pass policy decides whether drawing continues without focus.
2. The runtime animates the passes and asks the backend for a back buffer. A back buffer is the image used for this frame. If the window size changes, the runtime can resize and retry. It allows up to three `beginFrame` attempts.
3. The runtime collects available GPU times and prepares timing queries for this frame. For each registered pass, it calls `prepareResources(framebuffer)`. On success it calls that pass's `render(framebuffer)` before moving to the next pass.
4. A pass that fails preparation is skipped with a warning. Other passes can still draw. A device error can stop the whole frame. If the runtime cannot present an acquired image, it may need to give up that image and recreate the device.
5. The backend reports whether presentation was accepted. The runtime stores that result in `lastPresentationReceipt()`. The frame can then publish timing and telemetry when enabled.

## Find a missing or slow frame

Use the [graphics runtime API](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/runtime.h) to sample `getSuccessfulPresentationCount()` at the start and end of the measurement. Divide the increase by the elapsed seconds. This counts accepted presentations. A suspended window can keep updating with no increase.

| Symptom | Check first |
| --- | --- |
| Input works but the scene is still | Check for a paused simulation, suspended submission or a window without focus. |
| The UI appears but a pass is missing | Look for the preparation warning and the `graphics.prepare_resources_failed` timing scope. Verify [pass registration](Project-API). |
| A frame stalls during resize | Check `graphics.begin_frame` and the log for exhausted resize attempts. |
| A frame takes too long | Compare `graphics.prepare_resources`, `graphics.render_passes` and `graphics.present` with the [GPU timing data](Diagnostics-and-Telemetry). The CPU time to submit commands and the GPU time to execute them measure different work. |

## Close the project

On a normal exit, the loader waits for project CPU tasks, deinitializes the scene, and waits again. The loader joins world tasks before deinitializing the subsystems. It waits for graphics idle or terminal device loss before clearing the world. The loader can then release the remaining services.

A [CPU task](CPU-Task-Scheduler) can finish while the GPU still uses its data. Keep both waits when you change shutdown code.

## Follow the code

- [Frame::updateFrame](https://github.com/limztudio/NWBLot/blob/main/core/frame/module.cpp) runs the loader’s update callback, checks for quit, and records timings.
- [GraphicsRuntime::runFrame](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/runtime_frame.cpp) controls rendering and presentation.
- [Testbed subsystem](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/subsystems/testbed_subsystem.adhd) sets the tick delta and handles project controls.
