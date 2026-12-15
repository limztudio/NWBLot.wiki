# Project API

A project supplies the window settings and decides what to do each frame. The loader starts the engine and passes the project the services it needs.

Start with [Testbed's entry file](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd). Its four functions match the [loader API](https://github.com/limztudio/NWBLot/blob/main/loader/project_entry.h).

## Connect a project to the loader

| Function | What to provide |
| --- | --- |
| `QueryProjectFrameClientSize` | Return the size of the drawing area. Testbed uses 1280 × 900. |
| `QueryProjectWindowTitle` | Return a nonempty title. Testbed uses `NWB Testbed`. |
| `ConfigureProjectRuntime` | Choose settings that the engine needs before it starts the graphics device. Return `false` if setup fails. |
| `CreateProjectEntryCallbacks` | Build the project's world and return an object that implements `IProjectEntryCallbacks`. An empty result stops startup. |

## Namespace ownership

A namespace groups names that belong together. Testbed keeps its classes and helpers in `NWB::Testbed`. Its four entry functions belong to `NWB` so that the loader can find them.

Check the two source lists in [Testbed's CMake file](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/CMakeLists.txt). Put project code in the project list. Keep the functions that connect to the loader in the entry file.

## Choose settings at the right time

`ProjectStartupContext` gives you access to graphics settings and a [filesystem factory](Filesystem). Testbed sets the [descriptor heap layout](Bindless-Descriptor-Heap) and requests [HDR10](HDR10-Presentation). The `--sdr` option overrides that request.

By the time the loader calls `CreateProjectEntryCallbacks`, it has mounted the assets. The `ProjectRuntimeContext` gives the project access to input, graphics, the asset manager, shader lookup, CPU and GPU tasks, and timing tools. The engine owns these services.

### Example of a startup choice

Testbed makes both graphics choices in [project_entry.adhd](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd). The second call runs only if the heap setup succeeds.

```text
b8 ConfigureProjectRuntime(mut ProjectStartupContext context){
    const b8 configured = context.graphics.setBindlessHeapAbi(s_DefaultBindlessHeapAbi)
        && context.graphics.setHDR10OutputEnabled(true);
    return configured;
}
```

If you set `context.filesystemFactory` here, the graphics configuration keeps a copy. Keep any captured service alive through device shutdown. See [Runtime boot](Runtime-Boot) for command options that can override project settings.

### Use the runtime context

| Members | How the project uses them |
| --- | --- |
| `input`, `clipboard`, `textInput`, `cursor`, `accessibility` | Connect the UI to platform services. |
| `objectArena`, `cpuTasks` | Construct a world with storage and access to the shared [CPU scheduler](CPU-Task-Scheduler). |
| `tasks` | Submit project work that must finish before the loader releases the callbacks. The world has a separate scope. |
| `graphics`, `gpuTasks` | Register render passes and schedule [GPU work](GPU-Task-Graph). |
| `assetManager`, `filesystem`, `shaderPathResolver` | Load typed assets, read bytes or find a shader variant. Check each lookup before use. |
| `frameGraphRegistry`, `perfSession` | Register contributors and inspect timing. Use `setPerfCapture` and `setTelemetryCapture` to control capture. |

The factory returns a `UniquePtr<IProjectEntryCallbacks>`. Its object can borrow the runtime context until the loader releases it. Do not leave a worker or a registered callback pointing at that object.

## Implement the callbacks

- **Start.** In `onStartup()`, load the scene and set up controls. Testbed reads `asset.start_scene` from [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb), then sets up the camera and lights.
- **Update.** In `onUpdate(delta)`, read input and advance the world. Testbed calls `TickProjectWorld` and checks whether the update succeeded. Use `context.requestQuit()` for a normal exit. Return `false` if the update failed.
- **Shut down.** In `onShutdown()`, release resources owned by the project. Testbed removes its render passes and waits for graphics work before clearing its world.

## Connect systems to rendering

`CreateInitialProjectWorld` checks that shader lookup is available and creates the world. It adds physics, mesh, renderer, model, skinning, soft body mesh and UI systems in that order. [System order](Runtime-and-ECS) controls conflicting updates.

Testbed registers a separate order with `context.graphics.addRenderPassToBack`. Skinning and soft body mesh passes supply geometry. The renderer draws the scene. The UI layer follows. The renderer also borrows physics as a source of transform patches and debug lines. The soft body pass borrows the GPU particles from physics.

When adding a pass, identify which systems supply its data. Register the pass after its producers. If it contributes to frame capture, register it with `frameGraphRegistry` and remove it during shutdown.

## Release a world safely

The [shutdown guard](https://github.com/limztudio/NWBLot/blob/main/loader/callback_shutdown.h) becomes active before `onStartup()`. If startup returns `false`, shutdown can still run. Make cleanup safe for partial setup. During exception handling the guard drains tasks and skips the callback.

On normal exit the loader joins `context.tasks`, calls `onShutdown()` and joins the scope again. Testbed uses `DestroyInitialProjectWorld` to do the following inside that callback.

1. Wait for the world's own CPU tasks.
2. Disconnect providers, unregister the renderer from frame capture and remove passes. Invalidate the physics resources.
3. Call `graphics.waitForIdle()`. Testbed requires a successful wait or confirmed device loss before clearing the world.
4. Call `world.clear()` and release the owner.

Test a new project by starting it, drawing a frame and requesting a normal exit. Also try a missing start scene. Both paths should release all registrations and borrowed objects.

Read [project.adhd](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) for the callbacks and [project_world_interop.adhd](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_world_interop.adhd) for system setup and cleanup.
