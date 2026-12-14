# Architecture

NWBLot has two main jobs. Its tools turn source files into code and assets. Its runtime uses those results to run a project and draw frames.

If you want to change what happens in a scene, start with the project. Follow the calls into the engine when you need to change how a feature works.

## Where to work

| Folder | What belongs here | Example |
| --- | --- | --- |
| [CoolStuff/Testbed](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed) | Project choices | Place a camera or choose the starting scene. |
| [loader](https://github.com/limztudio/NWBLot/tree/main/loader) | Startup shared by applications | Open the asset volume and call the project. |
| [impl](https://github.com/limztudio/NWBLot/tree/main/impl) | Engine features | Draw a model, simulate a body or paint a button. |
| [core](https://github.com/limztudio/NWBLot/tree/main/core) | Services that many features use | Store components, schedule work and manage the window. |
| [global](https://github.com/limztudio/NWBLot/tree/main/global) | Basic types and operations | Work with strings, numbers, vectors and errors. |
| [pipeline](https://github.com/limztudio/NWBLot/tree/main/pipeline) | Build tools | Compile ADHD files and pack assets. |
| [utilities](https://github.com/limztudio/NWBLot/tree/main/utilities) | Tools for creating content | Convert a texture or import a model. |
| [tests](https://github.com/limztudio/NWBLot/tree/main/tests) | Automated checks | Check a function or capture a rendered scene. |

## Follow a model from disk to the screen

1. A project names a model in its scene. The [asset pipeline](Asset-Pipeline) finds the files it needs and packs the result into the `graphics` volume.
2. The [loader](Runtime-Boot) opens that volume and gives the project access to the asset manager.
3. The project creates a [world](Runtime-and-ECS). Each object in the world has an ID and a set of data records called components.
4. The model system reads the model and sets up the parts that the renderer needs.
5. The renderer describes the work in a [GPU task graph](GPU-Task-Graph). The graphics backend sends commands to the device.

## Choose a home for new code

Keep rules for one project with that project. Put a reusable feature in its own module under `impl/`. For example, `impl/assets_mesh/` describes mesh data and `impl/ecs_mesh/` handles meshes in a running world.

Shared graphics code uses the types in [core/graphics/rhi](https://github.com/limztudio/NWBLot/tree/main/core/graphics/rhi). Vulkan details belong in [core/graphics/vulkan](https://github.com/limztudio/NWBLot/tree/main/core/graphics/vulkan).

For an ADHD module, register its sources with `nwb_target_adhd_sources` in CMake. Edit the `.adhd` files. The compiler writes the generated files during the build. See [ADHD language](ADHD-Language) and [Build and verification](Build-and-Verification).

## Namespace ownership

A namespace tells you which part of the project owns a name. Basic helpers in `global/` use the global namespace. The engine uses `NWB`. Its [namespace header](https://github.com/limztudio/NWBLot/blob/main/engine_namespace.h) defines `NWB_BEGIN` and `NWB_END`.

Each project has its own namespace. For example, `NWB::Testbed::Project` belongs to Testbed. See the [project entry rules](Project-API#namespace-ownership) for the four functions the loader calls.
