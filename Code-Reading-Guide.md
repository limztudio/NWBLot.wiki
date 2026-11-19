# Code Reading Guide

This guide shows which files to open first when exploring NWBLot, depending on what you want to understand or change.

## Fastest First Tour (7 Stops)

If you want to understand the whole engine quickly, read these files in order:

1. **`.adhd` Language Guide**: [`.helper/adhd.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/adhd.md) — see how NWBLot's `.adhd` files define classes, components, and asset schemas.
2. **Loader Startup**: `loader/main.cpp` and `loader/project_entry.{h,adhd}` — see how the executable boots, mounts `res/graphics`, and calls the project.
3. **Frame Loop**: `core/frame/module.h` and `core/frame/module.cpp` — see what `Core::Frame` owns and how one frame runs from input to presentation.
4. **Testbed Project**: `CoolStuff/Testbed/project_world_interop.adhd` and `CoolStuff/Testbed/project.adhd` — see how an application creates an ECS world, registers systems, and spawns entities.
5. **ECS World**: `core/ecs/world.h` and `impl/ecs_scene/components.adhd` — see how entities, `.adhd` components, and systems fit together.
6. **Renderer Entry**: `impl/ecs_render/module.adhd` and `impl/ecs_render/renderer_frame_graph_scheduler.adhd` — see how `RendererSystem` validates resources, prepares the frame, and builds the `GpuTaskGraph`.
7. **Asset Pipeline**: `pipeline/launch.py`, `pipeline/asset_builder/build.adhd`, and `pipeline/asset_gatherer/gather.adhd` — see how source files are cooked into the runtime volume.

```mermaid
flowchart LR
    ADHD[".helper/adhd.md<br/>.adhd language"]
    Loader["loader/main.cpp<br/>App boot"]
    Frame["core/frame/module.h<br/>Frame loop"]
    Testbed["CoolStuff/Testbed/project.adhd<br/>World + scene setup"]
    ECS["core/ecs/world.h<br/>ECS + .adhd components"]
    Renderer["impl/ecs_render/module.adhd<br/>Renderer + GpuTaskGraph"]
    Pipeline["pipeline/launch.py<br/>Asset cooking"]

    ADHD --> Loader --> Frame --> Testbed --> ECS --> Renderer --> Pipeline
```

---

## Where to Look by Topic

### 1. `.adhd` Language and Compiler

When you want to see how `.adhd` files are parsed, type-checked, and compiled into `.adhd.h` and `.adhd.cpp`:

- `.helper/adhd.md` — authoring rules and file layout
- `docs/adhd_language_design.md` — full language specification
- `core/metascript/adhd/compiler.h`, `compiler.cpp`, `export_global_prelude.adhd`, and `export_core_prelude.adhd` — compiler driver and split prelude tables
- `core/metascript/adhd/clang/` — `libclang`-based C++ header importer (used for `--cpp-header` and `--emit-cpp-externs`)
- `core/metascript/adhd/parser/` — declaration, class, callable, and statement parsers
- `core/metascript/adhd/sema/` — type checking, layout reordering, arena binding, and mutability checks
- `core/metascript/adhd/codegen/` — `.adhd.h` header emitter and `.adhd.cpp` source emitter (including automatic inlining `ShouldAutoInlineCallable`, reflection, and `[serialize]` / `[asset]` codegen)
- `pipeline/adhd_compiler/module.cpp` and `compile.h` — standalone CLI compiler invoked by CMake (`nwb_target_adhd_sources`)

### 2. Startup, Window, and Project Wiring

When you want to trace how an app starts, creates its window, and shuts down:

- `loader/project_entry.{h,adhd}` — the 4 functions every project implements plus `ProjectRuntimeContext`
- `loader/main.cpp` — crash capture, CLI parsing, `Core::Frame` creation, volume mounting, and main loop handoff (paired with `loader/crash_reporting.adhd`, `loader/resource_mount_resolver.adhd`, and `loader/runtime_constants.adhd`)
- `core/frame/module.h` and `core/frame/module.cpp` — platform window, input, render-pass list, and per-frame tick
- `CoolStuff/Testbed/project_world_interop.adhd` and `CoolStuff/Testbed/project.adhd` — reference project implementation

### 3. ECS, Scene, Models, and Skinning

When you want to see how scene objects and animated characters work:

- `core/ecs/world.h`, `core/ecs/system.h`, `core/ecs/query.h` — generic ECS world, system dependencies, and parallel views
- `impl/ecs_scene/components.adhd`, `camera_types.adhd`, `lighting_types.adhd` — transform, camera, and light components
- `impl/ecs_model/components.adhd` and `impl/ecs_model/system.adhd` — expanding `ModelComponent` into mesh and skeleton entities
- `impl/ecs_skeleton/components.adhd` — skeleton pose and joint palette components
- `impl/ecs_mesh/components.adhd` and `impl/ecs_mesh/skinning/` — runtime mesh registration and GPU compute skinning

### 4. Custom UI Toolkit (`impl/ecs_ui`)

When you want to inspect the retained/immediate UI layer and widgets:

- `impl/ecs_ui/components.adhd`, `impl/ecs_ui/layer_types.adhd`, `impl/ecs_ui/edit_types.adhd`, `impl/ecs_ui/clipboard_types.adhd`, `impl/ecs_ui/skin_selection.adhd` — UI ECS components and layer settings
- `impl/ecs_ui/layer_system.adhd` — `UiLayerSystem` input routing, text editing, and render pass integration
- `impl/ecs_ui/toolkit/id.adhd`, `impl/ecs_ui/toolkit/paint.adhd`, `impl/ecs_ui/toolkit/paint_types.adhd`, `impl/ecs_ui/toolkit/layout/types.adhd`, `impl/ecs_ui/toolkit/layout/validation.adhd` — UI element IDs, paint commands, and layout math
- `impl/ecs_ui/toolkit/input/event_types.adhd`, `impl/ecs_ui/toolkit/input/control.adhd`, `impl/ecs_ui/toolkit/input/pointer.adhd`, `impl/ecs_ui/toolkit/input/popup.adhd`, `impl/ecs_ui/toolkit/input/commands.adhd`, `impl/ecs_ui/toolkit/input/input.adhd`, `impl/ecs_ui/toolkit/input/router.adhd` — input contracts, pointer hit-testing, active control capture, keyboard focus, and nested popup stacks
- `impl/ecs_ui/toolkit/widgets/*.adhd` — widget geometry and style schemas (including `window_geometry.adhd`, `window_style.adhd`, `style.adhd`, combo, list, edit box, slider, scrollbar, progress, radio group, image, popup, tooltip)

### 5. Assets, Cooking, and Mounted Volumes

When you want to see how `.nwb` files are cooked and loaded:

- `core/assets/module.h`, `core/assets/registry.h`, `core/assets/manager.h`, `core/assets/ref.h` — core typed asset system
- `core/filesystem/filesystem.h`, `factory.h`, `volume_file_system.h`, `volume_staging.h` — virtual filesystem and segmented volumes
- `core/assets/volume/` — `.nwba` artifacts, `.nwbobj` cook cache, pack manifest, and volume writer
- `pipeline/dependency_computer/`, `pipeline/asset_builder/`, `pipeline/asset_gatherer/` — the pipeline executables
- `impl/assets_shader/`, `impl/assets_material/`, `impl/assets_texture/`, `impl/assets_mesh/`, `impl/assets_skeleton/`, `impl/assets_model/`, `impl/assets_csg/`, `impl/assets_scene/`, `impl/assets_subsystem/`, `impl/assets_font/`, `impl/assets_font_atlas/`, `impl/assets_ui_skin/` — per-asset schemas (`.adhd`), cookers, and runtime loaders

### 6. Renderer, GPU Task Graph, and Vulkan Backend

When you want to understand frame rendering, shaders, or Vulkan execution:

- `impl/ecs_render/module.adhd` and `impl/ecs_render/components.adhd` — `RendererSystem` and renderer ECS components
- `impl/ecs_render/renderer_frame_prepare_and_state.adhd` and `renderer_frame_graph_scheduler.adhd` — resource validation, frame preparation, and full-frame graph construction
- `impl/ecs_render/shared/frame_types.adhd` — shared renderer frame data and descriptor slot structs
- `impl/ecs_render/deferred/`, `impl/ecs_render/material/`, `impl/ecs_render/mesh/`, `impl/ecs_render/csg/`, `impl/ecs_render/avboit/`, `impl/ecs_render/shadow/`, `impl/ecs_render/caustic/`, `impl/ecs_render/gi/`, `impl/ecs_render/reflection/`, `impl/ecs_render/refraction/`, `impl/ecs_render/raytrace/` — per-feature renderer domains and `.adhd` settings
- `core/task/gpu/task_graph.h`, `scheduler.h`, `compiler.cpp`, `packet_runtime_recorded_graph.cpp` — `GpuTaskGraph` planning, queue assignment, barrier generation, and packet submission
- `core/graphics/rhi/` and `core/graphics/backend_selection/` — neutral RHI contracts and compile-time backend selection
- `core/graphics/vulkan/` — Vulkan 1.3 device, queues, command buffers, and `VK_EXT_descriptor_buffer` global heap
- `impl/assets/graphics/` — shared C++/Slang ABI headers and engine Slang shaders
