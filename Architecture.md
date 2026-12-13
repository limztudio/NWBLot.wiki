# Architecture

This page explains how the NWBLot repository is organized, what each layer owns, and how modules are allowed to depend on one another.

## Layer Overview

NWBLot is organized from lowest-level building blocks at the bottom to projects and tools at the top:

```mermaid
flowchart TD
    Apps["Projects & Tools<br/>CoolStuff/Testbed, pipeline/*, utilities/*"]
    Loader["Runtime Shell<br/>loader/"]
    Impl["Engine Implementations<br/>impl/ecs_*, impl/assets_*, impl/assets/"]
    Core["Core Engine Services<br/>core/frame, core/graphics, core/task, core/ecs, core/assets, core/filesystem, core/metascript, core/alloc"]
    Global["Global Primitives<br/>global/ (types, math, SIMD, strings, containers, Expected, OS helpers)"]

    Apps --> Loader --> Impl --> Core --> Global
    Apps --> Impl
    Apps --> Core
```

### 1. `global/` — Foundational Primitives

`global/` is the lowest-level layer. It lives in the global namespace (it does not use `namespace NWB`) and provides basic building blocks used everywhere:

- fixed-size scalar types (`b8`, `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `isize`, `usize`, `f32`, `f64`)
- SIMD vector and matrix math (`global/simdmath.h`, `global/simplemath.h`, `global/simd/`)
- strings, hashes, and views (`String`, `StringView`, `CompactString`, `StringHash`, `Name`, `Path`)
- error handling (`Expected<T, E>`, `Unexpected<E>`, `MakeUnexpected` in `global/expected.h`, and `InvokeTerminalEntry` in `global/terminal_entry.h`)
- smart pointers, bit casts (`BitCast`), atomics, futexes, and OS filesystem/process helpers
- shared texture payload structures (`global/texture_payload.h`) shared between `tex_conv` and `impl/assets_texture`

### 2. `core/` — Generic Engine Services

`core/` provides engine-wide services inside `namespace NWB::Core`:

- **`core/alloc`**: Arena-based memory allocators (`CoreArena`, `GlobalArena`, `CustomArena`, `ScratchArena`, `ThreadLocalArena`).
- **`core/common`**: Common diagnostics and logging interfaces (`ILogger`, `LoggerRegistrationGuard`, `LogType` in `core/common/log.h`).
- **`core/metascript`**: The `.nwb` document parser and the `.adhd` compiler (`core/metascript/adhd/`), including the `libclang`-based C++ header importer (`core/metascript/adhd/clang/`), the `nwb::slang`-based Slang header importer (`core/metascript/adhd/slang/`), split prelude/export tables (`export_global_prelude.adhd`, `export_core_prelude.adhd`), and peer C++/Slang codegen backends (`codegen/cpp/`, `codegen/slang/`), which compile `.adhd` files into `.adhd.h`, `.adhd.cpp`, and `.adhd.slangi`.
- **`core/filesystem`**: Virtual `IFilesystem` interface and segmented `VolumeFileSystem` used for cooked asset volumes and pipeline caches.
- **`core/assets`**: Generic typed asset system (`IAsset`, `TypedAsset<T>`, `AssetRef<T>`, `AssetRegistry`, `AssetManager`) and volume packing helpers (`core/assets/volume`).
- **`core/ecs`**: Generic Entity-Component-System runtime (`World`, `EntityID`, `ComponentPool`, `ISystem`, `SystemScheduler`, `View`).
- **`core/task/cpu` & `core/task/gpu`**: The shared `CpuTaskScheduler` and the `GpuTaskGraph` / `GpuTaskScheduler`.
- **`core/graphics`**: Neutral RHI types (`core/graphics/rhi/`), compile-time backend selection (`core/graphics/backend_selection/`), `GraphicsRuntime`, and the Vulkan 1.3 implementation (`core/graphics/vulkan/`).
- **`core/os`**: Platform-neutral and per-OS clipboard (`IClipboardService`), cursor (`ICursorService`), accessibility (`IAccessibilityService`), and IME text-input (`ITextInputService`) services consumed by `Core::Frame` and UI hosts.
- **`core/frame`**: Window creation, platform message pumping, `InputDispatcher` (keyboard, pointer, and gamepads), and the main frame loop (`Core::Frame`).
- **`core/perf`, `core/telemetry`, `core/crash`**: CPU/GPU timing recorders, telemetry event streams, and early crash/GPU-dump packaging.

### 3. `impl/` — Concrete Assets, ECS Systems, and Engine Shaders

`impl/` builds concrete engine features on top of `core/` inside `namespace NWB::Impl`, authored in `.adhd` (with narrow domain-local C++/`.adhd` SDK adapters for third-party libraries such as FreeType and HarfBuzz in `impl/assets_font/` and `impl/ecs_ui/toolkit/text/`):

- **Asset modules (`impl/assets_*`)**: Concrete `.adhd` schemas, offline cookers, and runtime codecs/loaders for shaders (`assets_shader`), materials (`assets_material`), textures (`assets_texture`), samplers (`assets_sampler`), meshes and skins (`assets_mesh`), skeletons (`assets_skeleton`), models (`assets_model`), CSG shapes (`assets_csg`), 3D physics (`assets_physics`), scenes (`assets_scene`), scene subsystems (`assets_subsystem`), fonts (`assets_font`, `assets_font_atlas`), UI skins (`assets_ui_skin`), and shared graphics volume metadata (`assets_graphics`).
- **ECS modules (`impl/ecs_*`)**: Concrete `.adhd` components and systems for scene hierarchy/transforms/cameras/lights (`ecs_scene`), meshes, GPU skinning, and soft-body render meshes (`ecs_mesh`), skeletons (`ecs_skeleton`), models and child renderer sync (`ecs_model`, `ecs_model_renderer`), CSG and deformable cuts (`ecs_csg`), 3D rigid-body/soft-body/vehicle/ragdoll/articulation/fluid physics (`ecs_physics`, backed by `impl/ecs_physics/simulation/` and `impl/ecs_physics/simulation/gpu/`), custom UI and widgets (`ecs_ui`, backed by `impl/ecs_ui/toolkit/`), and the deferred/ray-tracing renderer (`ecs_render`).
- **Shared engine assets & GPU shaders (`impl/assets/`, `impl/assets_graphics/`, `impl/ecs_render/*/`)**: Engine CSG shapes, samplers, built-in meshes, subsystem descriptors, and default UI skins/fonts live in `impl/assets/`; code-owned GPU shaders (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`) and shared CPU/GPU ABI definitions live alongside their owning modules in `impl/ecs_render/*/`, `impl/ecs_physics/simulation/gpu/`, `impl/ecs_mesh/{runtime,skinning}/`, `impl/ecs_ui/toolkit/gpu/`, and `impl/assets_graphics/{bindless,common}/`.

### 4. `loader/` — Common Application Shell

`loader/` links with a project to build a runnable GUI application. It sets up crash handling, logging, `Core::Frame`, the mounted `graphics` volume, `AssetManager`, and `ProjectRuntimeContext` in `loader/main.cpp` paired with `.adhd` modules (`loader/crash_reporting.adhd`, `loader/resource_mount_resolver.adhd`, `loader/runtime_constants.adhd`), then drives the project through `loader/project_entry.h` and `loader/project_entry.adhd`.

### 5. `pipeline/`, `utilities/`, and `CoolStuff/`

- **`pipeline/`**: Four offline build/cook tools, with `adhd_compiler` written in C++ and the three asset-cook tools authored in `.adhd` sharing `nwb_pipeline_tools_common` (`pipeline/CMakeLists.txt`, `pipeline/*.adhd`) and domain cook workspaces:
  - `adhd_compiler`: compiles `.adhd` files into `.adhd.h` and `.adhd.cpp` (C++23 + `libclang`).
  - `dependency_computer`: resolves input `.nwb` asset lists and their transitive dependencies (`.adhd`).
  - `asset_builder`: compiles `.nwb`, code-owned `.adhd` shaders (`adhd_shaders.list`), material `.adhd` interfaces/providers, and `.tex` inputs into `.nwba` artifacts (`.adhd`).
  - `asset_gatherer`: packs `.nwba` artifacts into the staged `graphics` volume (`.adhd`).
- **`utilities/`**: Standalone `.adhd` authoring tools (`fbx_to_nwb`, `tex_conv`, `font_builder`, `ui_skin`) plus shared CLI argument/host helpers in `utilities/cli/`.
- **`CoolStuff/Testbed/`**: The `.adhd` reference interactive application.

---

## Key Architectural Rules

### `.adhd` First Outside Core C++ Domains

Most code across `impl/`, `pipeline/` cook tools, `utilities/`, `CoolStuff/Testbed/`, and `tests/`—plus `.adhd` entry/helper/format modules paired with C++ boundary files in `loader/` and `logger/`—is authored in `.adhd` files and registered via `nwb_target_adhd_sources` in CMake. `native{}` blocks, explicit `*Arena` type names/parameters, and `NotNull` are prohibited in `.adhd`; the `.adhd` compiler automatically propagates mother/root/scratch arena bindings, reorders ordinary class fields by alignment, emits reflection metadata and binary `[serialize]` packing, and decides function inlining automatically. See [ADHD Language](ADHD-Language).

### Namespace Ownership

- `global/` stays in the global namespace.
- Root `engine_namespace.h` defines `NWB_BEGIN` and `NWB_END` for `namespace NWB`. Domain umbrella sources (`core/global.h`, `impl/global.adhd`, `logger/global.h`, `pipeline/adhd_compiler/global.h`, `utilities/global.adhd`) include `<engine_namespace.h>` and define their domain namespace macros, while `.adhd` source files declare `namespace_wrapper` names in CMake (`nwb_target_adhd_sources`) and headers.
- Applications own their own namespace. `CoolStuff/Testbed/CMakeLists.txt` sets the generated namespace to `NWB::Testbed`. The four loader entry functions remain in `NWB`.

### Compile-Time Graphics Backend Selection

Code outside `core/graphics/vulkan/` never includes Vulkan SDK or Volk headers directly. Instead, shared graphics code and `core/task/gpu/` use neutral types from `core/graphics/rhi/` and narrow compile-time selected headers under `core/graphics/backend_selection/`. This keeps provider details isolated inside `core/graphics/vulkan/` with zero virtual-dispatch overhead.

### Named Memory Arenas

Dynamic allocations route through explicit arenas (`CoreArena`, `GlobalArena`, `CustomArena`, `ScratchArena`) tagged with stable `Name` identifiers for memory telemetry (such as `core/task/cpu/scheduler` in `core/task/cpu/arena_names.{h,adhd}`). In `.adhd` code, explicit `*Arena` types and parameters are prohibited: arena-backed fields propagate from their root or mother arena, and local containers use `ScratchArena`.
