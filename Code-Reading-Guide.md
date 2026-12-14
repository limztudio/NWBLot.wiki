# Code reading guide

Pick a question and follow one path through the source. Each link opens the file or folder on `main`.

## How does a project start?

1. [Testbed launcher](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/launch.py) describes how to build and start the sample.
2. [Loader](https://github.com/limztudio/NWBLot/blob/main/loader/main.cpp) starts the engine and calls the project.
3. [Project entry](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd) sets the window title and graphics options. Look for `CreateProjectEntryCallbacks` to find where the world comes from.
4. [Project](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project.adhd) loads the scene in `onStartup`. Search for `Key::F1` to see how a key press changes the display.

## How does a frame reach the screen?

Start with [the frame loop](https://github.com/limztudio/NWBLot/blob/main/core/frame/module.cpp). Follow the project callbacks into [the renderer](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/renderer_frame_lifecycle_and_render.adhd). Then open [the graph builder](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/renderer_frame_graph_builder.adhd) to see how the renderer connects tasks.

When a task reads an image, look for the task that writes it. This is a useful way to trace a wrong color or a missing shadow. The [frame guide](Renderer-Frame-Flow) explains the main steps.

## Where should I look for a specific problem?

| Question | Source | Guide |
| --- | --- | --- |
| Why does this ADHD expression fail? | [Compiler](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd) and [tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/metascript) | [ADHD](ADHD-Language) |
| Why is a model missing? | [Project assets](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets) and [tools](https://github.com/limztudio/NWBLot/tree/main/pipeline) | [Asset flow](Asset-Flow) |
| Which code sets a surface color? | [Testbed shaders](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets/shaders) | [Shaders and materials](Shader-and-Material-System) |
| What controls a falling object? | [Physics](https://github.com/limztudio/NWBLot/tree/main/impl/ecs_physics) | [Physics and simulation](Physics-and-Simulation) |
| How can I test a small change? | [Unit tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit) and [scene tests](https://github.com/limztudio/NWBLot/tree/main/tests/smoke) | [Build and verification](Build-and-Verification) |

For a project-wide view, see [Architecture](Architecture).
