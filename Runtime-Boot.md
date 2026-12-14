# Runtime boot

The loader starts an application and connects it to the engine. If the window never opens, check the startup log. A failed setup step can stop the loader before it shows the window.

## What happens at startup?

1. The loader sets up crash reporting, reads command options and starts logging.
2. It asks the project for the window title and size. It creates a frame and looks for the cooked assets.
3. It calls `ConfigureProjectRuntime`. This lets the project choose graphics settings and a filesystem before the device starts.
4. The loader applies command options and starts the frame. The frame brings up the window, input, graphics and task schedulers.
5. The loader opens the `graphics` volume. It registers the readers for each asset type, creates the asset manager and loads the shader index.
6. The project gets a `ProjectRuntimeContext` with these services. It creates its callbacks and runs `onStartup()`. The loader connects the update callback, shows the window and enters the [frame loop](Frame-Life-Cycle).

## Where the loader looks for assets

The loader uses the first directory that contains a segment of the `graphics` volume. It checks these paths in order.

| Order | Directory |
| --- | --- |
| 1 | `res` under the working directory |
| 2 | `res` next to the executable |
| 3 | `res` one level above the executable directory |

If no segment is found, the loader tries to mount `res` relative to the working directory. An error checking a directory can stop startup. A project with a [custom filesystem](Filesystem) can handle its own storage.

If you see the wrong scene, check the log for `Loader: mounted graphics volume from`. A local `res` folder can take priority over files beside the executable.

## Check a startup failure

| Symptom | What to check |
| --- | --- |
| The window setup fails | Check for an empty title or invalid size in the [project entry functions](Project-API). |
| The volume fails to open | Check the working directory and the output of the [asset pipeline](Asset-Pipeline). |
| The shader index fails to load | Check that the cooked volume contains the index for this build. The loader uses the shader name, variant and stage to find the compiled shader. |
| The project fails to start | Check the callback factory and `onStartup()`. In Testbed, check the start scene in [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb). |

Read the [loader entry point](https://github.com/limztudio/NWBLot/blob/main/loader/main.cpp) and [directory search](https://github.com/limztudio/NWBLot/blob/main/loader/resource_mount_resolver.adhd) for the exact order.
