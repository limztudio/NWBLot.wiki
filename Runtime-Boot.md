# Runtime boot

The loader starts an application and connects it to the engine. If the window never opens, check the startup log. A failed setup step can stop the loader before it shows the window.

## What happens at startup?

1. The loader sets up crash reporting, reads command options and starts logging.
2. It asks the project for the window title and size. It creates a frame and looks for the cooked assets.
3. It calls `ConfigureProjectRuntime`. This lets the project choose graphics settings and a filesystem before the device starts.
4. The loader applies command options and starts the frame. The frame brings up the window, input, graphics and task schedulers.
5. The loader opens the `graphics` volume. It registers the readers for each asset type, creates the asset manager and loads the shader index.
6. The project gets a `ProjectRuntimeContext` with these services. It creates its callbacks and runs `onStartup()`. The loader connects the update callback, shows the window and enters the [frame loop](Frame-Life-Cycle).

### Before the window opens

The loader tries to install the crash handler before parsing options. It uses a separate memory arena and puts crash packages in `crashes` beside the executable. When installed, the handler also receives GPU crash reports. See [Diagnostics and invariants](Diagnostics-and-Invariants).

An empty log address or port zero selects standalone logging. A configured log server needs a working connection. If the application exits before printing a project message, check logger startup, the window title and both dimensions. A width or height of zero fails validation.

### Which setting wins?

The loader calls the project first. It then applies command options before `frame.init()` creates the device. The [loader constants](https://github.com/limztudio/NWBLot/blob/main/loader/runtime_constants.adhd) give the exact option names.

| Option | Effect at startup |
| --- | --- |
| `--sdr` | Overrides a project request for [HDR10](HDR10-Presentation). |
| `--disable-hardware-ray-tracing` | Creates the device without hardware ray tracing support. Use this to check the software path on the same GPU. |
| `--gpudbg` | Enables graphics validation in a non-final build. |
| `--shader-hot-reload` | Enables polling in a non-final build compiled with shader hot reload support. |

Leave the hardware ray tracing override off when checking [device support](Graphics-Device-Selection). A device still needs the capabilities used by the selected rendering path.

## Where the loader looks for assets

The loader uses the first directory that contains a segment of the `graphics` volume. It checks these paths in order.

| Order | Directory |
| --- | --- |
| 1 | `res` under the working directory |
| 2 | `res` next to the executable |
| 3 | `res` one level above the executable directory |

If no segment is found, the loader tries to mount `res` relative to the working directory. A directory inspection error stops startup with the default filesystem. With a [custom filesystem factory](Filesystem), the loader logs a warning and passes relative `res` as the mount directory to the factory.

If you see the wrong scene, check the log for `Loader: mounted graphics volume from`. A local `res` folder can take priority over files beside the executable.

### From a volume to a shader

The loader mounts `graphics` for reading. It registers asset types and builds an asset manager over the active source of binary data. It then reads `shader/index.bin` and calls `ShaderArchive::DeserializeIndex`. A missing or invalid index stops startup before the loader creates the project callbacks.

For each shader lookup, `context.shaderPathResolver(shaderName, variantName, stageName)` searches the loaded index. Check the returned `Expected<Name>` before using the virtual path. If only one material fails, compare all three keys with the cooked variant. See the [shader archive API](https://github.com/limztudio/NWBLot/blob/main/core/graphics/shader_archive.h) and [shader and material system](Shader-and-Material-System).

The loader keeps the records alive while the project can call the resolver. Stop project work before releasing the callbacks. On normal exit the loader releases the project and asset services, checks the volume unmount and then tears down the frame. See the [project cleanup order](Project-API).

## Check a startup failure

| Symptom | What to check |
| --- | --- |
| The window setup fails | Check for an empty title or invalid size in the [project entry functions](Project-API). |
| The volume fails to open | Check the working directory and the output of the [asset pipeline](Asset-Pipeline). |
| The shader index fails to load | Check that the cooked volume contains the index for this build. The loader uses the shader name, variant and stage to find the compiled shader. |
| The project fails to start | Check the callback factory and `onStartup()`. In Testbed, check the start scene in [project.nwb](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb). |

Read the [loader entry point](https://github.com/limztudio/NWBLot/blob/main/loader/main.cpp) and [directory search](https://github.com/limztudio/NWBLot/blob/main/loader/resource_mount_resolver.adhd) for the exact order.
