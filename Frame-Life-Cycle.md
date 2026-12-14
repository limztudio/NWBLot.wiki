# Frame life cycle

A frame starts with input and a project update. If the application keeps running, the engine can draw and present an image. A successful update alone does not mean a new image reached the screen.

## Who runs the loop?

The [loader](Runtime-Boot) creates `Core::Frame` and starts the project. It connects the project's update callback to the frame and shows the window. The frame owns the loop. The project owns the scene.

## Follow one frame

1. **Read input.** The platform handles window events and updates input. The frame handles clipboard requests and runs queued CPU work that needs the main thread.
2. **Update the project.** The frame calls `onUpdate(delta)`. Testbed uses this time to handle controls and tick its [ECS world](Runtime-and-ECS). The world runs its systems.
3. **Check for exit.** A quit request ends the update before graphics work starts. Returning `false` from the update reports an error.
4. **Prepare the scene.** The graphics runtime calls the registered render passes. Testbed prepares skeletal animation and soft body meshes before the renderer uses them. The UI supplies a separate layer for the final image.
5. **Draw and present.** The [renderer](Renderer-Frame-Flow) builds a graph of GPU tasks. The graphics backend submits the work and presents the image when it can. If frame submission is suspended, the runtime can yield without presenting.
6. **Record results.** When capture is on, the frame records the graph and timing data. To measure visible frame rate, count successful presentations over elapsed time.

## Close the project

On a normal exit, the loader waits for project CPU tasks, calls `onShutdown()` and waits again. Testbed removes its passes and waits for GPU work before clearing the world. The world waits for its own CPU tasks. The loader can then release the remaining services.

A [CPU task](CPU-Task-Scheduler) can finish while the GPU still uses its data. Keep both waits when you change shutdown code.

## Follow the code

- [Frame::updateFrame](https://github.com/limztudio/NWBLot/blob/main/core/frame/module.cpp) calls the project, checks for quit and records timings.
- [GraphicsRuntime::runFrame](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/runtime_frame.cpp) controls rendering and presentation.
- [Testbed project](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) shows what happens during an update.
