# Architecture

NWBLot has two main jobs. Its tools turn source files into code and assets. Its runtime uses those results to run a project and draw frames.

If you want to change what happens in a scene, start with the project. Follow the calls into the engine when you need to change how a feature works.

## Where to work

| Folder | What belongs here | Example |
| --- | --- | --- |
| [CoolStuff/Testbed](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed) | Project choices | Place a camera or choose the starting scene. |
| [loader](https://github.com/limztudio/NWBLot/tree/main/loader) | Startup shared by applications | Open the asset volume, build the world, and run scene subsystems. |
| [impl](https://github.com/limztudio/NWBLot/tree/main/impl) | Engine features | Draw a model, simulate a body or paint a button. |
| [core](https://github.com/limztudio/NWBLot/tree/main/core) | Services that many features use | Store components, schedule work and manage the window. |
| [global](https://github.com/limztudio/NWBLot/tree/main/global) | Basic types and operations | Work with strings, numbers, vectors and errors. |
| [pipeline](https://github.com/limztudio/NWBLot/tree/main/pipeline) | Build tools | Compile ADHD files and pack assets. |
| [utilities](https://github.com/limztudio/NWBLot/tree/main/utilities) | Tools for creating content | Convert a texture or import a model. |
| [tests](https://github.com/limztudio/NWBLot/tree/main/tests) | Automated checks | Check a function or capture a rendered scene. |

## Follow a model from disk to the screen

1. A project names a model in its scene. The [asset pipeline](Asset-Pipeline) finds the files it needs and packs the result into the `graphics` volume.
2. The [loader](Runtime-Boot) opens that volume and makes the asset manager available through the runtime and subsystem contexts.
3. The loader creates a [world](Runtime-and-ECS) from the selected scene. Each object in the world has an ID and a set of data records called components.
4. The model system reads the model and sets up the parts that the renderer needs.
5. The renderer describes the work in a [GPU task graph](GPU-Task-Graph). The graphics backend sends commands to the device.

## Choose a home for new code

Keep rules for one project with that project. Put a reusable feature in its own module under `impl/`. For example, `impl/assets_mesh/` describes mesh data and `impl/ecs_mesh/` handles meshes in a running world.

Shared graphics code uses the types in [core/graphics/rhi](https://github.com/limztudio/NWBLot/tree/main/core/graphics/rhi). Vulkan details belong in [core/graphics/vulkan](https://github.com/limztudio/NWBLot/tree/main/core/graphics/vulkan).

For an ADHD module, register its sources with `nwb_target_adhd_sources` in CMake. Edit the `.adhd` files. The compiler writes the generated files during the build. See [ADHD language](ADHD-Language) and [Build and verification](Build-and-Verification).

### Pick a source language

Most feature code and Testbed logic live in ADHD. A shared math helper can run on the CPU and in a shader if its inputs and operations are supported on both targets. Keep host services such as file reads outside shader code. Follow the [shader and material guide](Shader-and-Material-System) to connect an entry point to a material.

The C++ layer owns low-level work such as platform calls, allocation, task scheduling and the native graphics API. When you expose a service to ADHD, compare the matching declaration and implementation. For example, compare the C++ [runtime context](https://github.com/limztudio/NWBLot/blob/main/core/frame/runtime_context.h) with its [ADHD export](https://github.com/limztudio/NWBLot/blob/main/core/frame/runtime_context.adhd).

### Graphics backend and ray tracing

The [build configuration](https://github.com/limztudio/NWBLot/blob/main/core/graphics/backend_selection/configuration.h) selects exactly one graphics backend. Vulkan is the supported backend. The Metal option fails at compile time. Shared graphics and task code access the selected device through [backend selection headers](https://github.com/limztudio/NWBLot/tree/main/core/graphics/backend_selection). Keep Vulkan headers and native handles inside the Vulkan implementation.

Hardware and software ray tracing can both run under Vulkan. Device capabilities and [renderer settings](Renderer-Feature-Paths) decide which paths can run. To check a device choice, start with [Graphics device selection](Graphics-Device-Selection). To check how one image is built, follow [Renderer frame flow](Renderer-Frame-Flow).

## Who owns a running frame?

| Owner | Data or service | When to release it |
| --- | --- | --- |
| Loader | Mounted files, asset manager and shader index | After the world and scene subsystems shut down. |
| `Core::Frame` | Shared task schedulers, graphics and audio runtimes, and platform services | After project shutdown. |
| Scene subsystems | Feature state and references to world systems | During [scene shutdown](Project-API), after the loader drains project tasks and while runtime services are still live. |
| World | Entities, components, systems and a CPU task scope | Clear after removing outside references to its systems. |

Scene subsystems borrow services through their context and release any retained references during deinitialization. Follow the [frame life cycle](Frame-Life-Cycle) for the order of calls.

### Match memory to its owner

An arena groups allocations under one owner. Named arenas make memory use visible in [diagnostics](Diagnostics-and-Telemetry). For example, the scheduler uses [`core/task/cpu/scheduler`](https://github.com/limztudio/NWBLot/blob/main/core/task/cpu/arena_names.h).

In ADHD, the compiler passes storage from an owner to its fields. Local temporary containers use scratch storage. If future frames need a result, store it in an owning field. If a task outlives the function, copy the input into owned storage or join the task before the function returns. A view alone keeps no data alive.

## Namespace ownership

A namespace tells you which part of the project owns a name. Basic helpers in `global/` use the global namespace. The engine uses `NWB`. Its [namespace header](https://github.com/limztudio/NWBLot/blob/main/engine_namespace.h) defines `NWB_BEGIN` and `NWB_END`.

Each project has its own namespace. Testbed compiles its logic and subsystem classes in the `NWB::Testbed` namespace. The loader instantiates registered types from cooked project and scene assets. See [project API ownership](Project-API#namespace-ownership).
