# Project API

A project asset supplies the window and graphics settings and names the starting scene. The shared loader opens it, creates the world, and runs the subsystems selected by that scene.

## Connect a project to the loader

Place a project declaration in your asset root. This example is from [Testbed's project asset](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb).

```text
project asset;
asset.start_scene = "project/scenes/main";
asset.window_title = "NWB Testbed";
asset.window_size = [1280, 720];
asset.hdr10 = 1;
```

The [starting scene](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/scenes/main.nwb) lists registered subsystem names and configured subsystem declarations in `asset.subsystems`. List startup entities in `asset.entities`. Use typed subsystem fields for assets used later, such as prefabs for entities spawned by input. The cooker follows those references.

[Testbed's CMake target](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/CMakeLists.txt) links the shared loader, registers the volume filesystem and asset codecs through whole-archive libraries, and cooks the engine and project asset roots with the corresponding logic, subsystem, and shader roots.

## Namespace ownership

Keep project types and helpers in the project's namespace. Testbed compiles its `logics/*.adhd` and `subsystems/*.adhd` in `NWB::Testbed` through `nwb_target_adhd_sources`. Subsystems and entity logic use their registered nicknames in metadata. The loader resolves those names through the registries.

## Set up subsystems

Implement [`ISubsystem`](https://github.com/limztudio/NWBLot/blob/main/core/ecs/subsystem.adhd) and declare `[subsystem("nickname")]`. Declare any parent subsystems with `[subsystem_depends(...)]`. For example, [Testbed's subsystem](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/subsystems/testbed_subsystem.adhd) depends on `renderer`, `mesh`, `physics`, and `ui`.

- **Initialize.** Use `initialize(context)` to install systems and connect services. Dependencies initialize before their dependents. Report failure by returning `false`.
- **Update.** Use `onUpdate(context, delta)` before the ECS tick and `onPostUpdate(context, delta)` after it. The loader checks both results. The context can change the world's tick delta or skip the tick.
- **Deinitialize.** Remove owned registration and borrowed connections in `deinitialize(context)`. Scene shutdown and initialization rollback release initialized subsystems in reverse order.

### Use the runtime context

The subsystem context exposes the world and asset manager. `context.runtime()` gives subsystems access to [`RuntimeContext`](https://github.com/limztudio/NWBLot/blob/main/core/frame/runtime_context.h) when the host provides it.

| Members | How the project uses them |
| --- | --- |
| `input`, `clipboard`, `textInput`, `cursor`, `accessibility` | Connect the UI to platform services. |
| `objectArena`, `cpuTasks`, `tasks` | Allocate project state and use the shared CPU scheduler and project task scope. The world has its own scope. |
| `graphics`, `gpuTasks`, `audio` | Register render passes, schedule GPU work, and access the audio runtime. |
| `assetManager`, `filesystem`, `shaderPathResolver` | Load typed assets, read bytes, and resolve cooked shader variants. |
| `frameGraphRegistry`, `perfSession` | Register capture contributors and inspect timing. Use `setPerfCapture` and `setTelemetryCapture` to control capture. |
| `requestQuit` | Request a normal exit. |

## Connect systems to rendering

The scene's [engine subsystems](https://github.com/limztudio/NWBLot/tree/main/impl/subsystems) install the systems and render passes they own. Pass ordering puts skinning and soft-body preparation before the scene renderer and UI afterward. Passes with equal order retain registration order. When adding a pass, identify which systems supply its data and declare the relevant subsystem and resource dependencies. Remove frame capture and pass registrations before releasing their owners.

## Release a world safely

On normal exit the [loader's guard](https://github.com/limztudio/NWBLot/blob/main/loader/callback_shutdown.h) waits for project tasks before and after shutdown. The [loader](https://github.com/limztudio/NWBLot/blob/main/loader/main.cpp) joins the world scope, deinitializes the scene subsystems, waits for graphics idle or terminal device loss, clears the world, and unloads the scene. Runtime services remain available during subsystem teardown. During exception unwinding the guard drains project tasks and leaves cleanup to object destruction.
