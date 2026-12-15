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

## Follow one lighting problem

Consider a dark patch behind a glass object. First decide whether the patch belongs to the floor or moves with the view through the glass. Then start with the path that could have made it.

| Question | Start in the source | What to follow |
| --- | --- | --- |
| Does the lamp reach the floor? | [Shadow ray setup](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/shadow_ray_setup.adhd) | Pick the receiver position and the sampled direction to the [light](Shadows). |
| Does the ray find the right object? | [Closest hit](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/surface_hit.adhd) and [software iterator](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/ray_iterator.adhd) | Compare the [hardware query](Ray-Tracing) or [BVH walk](BVH) with the instance and triangle you expected. |
| Is the floor missing light from the walls? | [Surfel tracing](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/surfel/surfel_trace_common.adhd) | Follow a surface sample through [GI](Global-Illumination) to the pixel that reads it. |
| Does light leave the glass? | [Photon trace](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/caustic_trace.adhd) | Find the changes of direction, then check the [landing point](Caustics). |
| Is the object in the mirror missing? | [Screen trace](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/screen_trace.adhd) | Check the screen hit before following the [reflection](Reflections) into a hardware query. |
| Is the view behind the glass wrong? | [Screen resolve](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_screen_cs.adhd) and [hardware resolve](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_hw_cs.adhd) | Compare the [refraction](Refraction) entry, exit and background. |

## Where should I look for a specific problem?

| Question | Source | Guide |
| --- | --- | --- |
| Why does this ADHD expression fail? | [Compiler](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd) and [tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/metascript) | [ADHD](ADHD-Language) |
| Why is a model missing? | [Project assets](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets) and [tools](https://github.com/limztudio/NWBLot/tree/main/pipeline) | [Asset flow](Asset-Flow) |
| Which code sets a surface color? | [Testbed shaders](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets/shaders) | [Shaders and materials](Shader-and-Material-System) |
| What controls a falling object? | [Physics](https://github.com/limztudio/NWBLot/tree/main/impl/ecs_physics) | [Physics and simulation](Physics-and-Simulation) |
| How do UI controls and text input work? | [UI toolkit](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_ui/toolkit/README.md) and [OS services](https://github.com/limztudio/NWBLot/blob/main/core/os/README.md) | [Testbed](Testbed) |
| How can I test a small change? | [Unit tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit) and [scene tests](https://github.com/limztudio/NWBLot/tree/main/tests/smoke) | [Build and verification](Build-and-Verification) |

For a project-wide view, see [Architecture](Architecture).
