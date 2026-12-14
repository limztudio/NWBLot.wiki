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

## Implement the callbacks

- **Start.** In `onStartup()`, load the scene and set up controls. Testbed reads `asset.start_scene` from [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb), then sets up the camera and lights.
- **Update.** In `onUpdate(delta)`, read input and advance the world. Testbed calls `TickProjectWorld` and checks whether the update succeeded. Use `context.requestQuit()` for a normal exit. Return `false` if the update failed.
- **Shut down.** In `onShutdown()`, release resources owned by the project. Testbed removes its render passes and waits for graphics work before clearing its world.

Read [project.adhd](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) for the callbacks and [project_world_interop.adhd](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_world_interop.adhd) for system setup and cleanup.
