# Architecture

NWBLot is not arranged as a single monolithic application. It is organized around reusable engine infrastructure, implementation-specific engine systems, a deterministic asset cooker, a loader/runtime shell, and the Testbed project.

## Repository Map

Major source roots:

- `global/`: platform-independent utilities, containers, strings, smart pointers, math, filesystem helpers, compile/platform macros, synchronization primitives, process helpers, and low-level algorithms.
- `core/`: reusable engine services, including allocation, application/log helpers, crash capture, assets, filesystem volumes, frame/window loop, input, graphics, ECS, mesh utilities, metascript parsing, performance capture, and telemetry.
- `impl/`: concrete engine implementations built on `core`, including authored/cooked asset types, asset cookers, ECS scene/content components, renderer systems, mesh/skinning/model systems, CSG integration, and ImGui integration.
- `resource_cooker/`: the executable that scans authored asset roots and writes cooked runtime volume data.
- `loader/`: the runtime executable shell. It sets up logging, crash capture, frame/graphics/input, mounts cooked resources, registers assets, and runs project callbacks.
- `Testbed/`: the current project using the engine. It builds a startup scene with a skinned character, ground plane, camera, lights, and ImGui controls.
- `tests/`: focused GTest suites and smoke executables for core systems, rendering behavior, CSG, transparency, scene components, crash packaging, telemetry, mesh processing, and Testbed/window capture.
- `utilities/`: standalone helper tools such as `nwb_fbx_to_nwb`.
- `3rd_parties/`: flat third-party packages used by the engine.

## Layering

`global` is the shared substrate. It provides math, containers, string/storage primitives, filesystem helpers, process helpers, synchronization, and compiler/platform macros.

`core` owns reusable engine infrastructure. It does not own production scene content. Its systems are meant to be content-agnostic: assets, ECS mechanics, frame ownership, graphics abstractions, filesystem volumes, logging, crash handling, telemetry, and common runtime utilities.

`impl` owns concrete engine behavior. Scene components, renderer-facing ECS systems, material/shader/mesh/model assets, CSG support, skinning, and UI integration live there. This keeps `core` generic while still letting the engine ship a complete rendering/content stack.

`loader` is the runtime shell. Project code supplies callbacks and creates an ECS world, while the loader owns the common startup/shutdown path.

## Core Systems

### `global`

`global/` contains the low-level substrate used across the repository:

- scalar and SIMD math
- row-stored matrix conventions
- fixed/vector/hash containers
- string and compact string types
- filesystem paths and archive helpers
- process and shared-library helpers
- platform/compiler macros
- smart pointers and refcount helpers
- synchronization and atomics

The public math API lives at global scope. `SIMDMatrix` stores row vectors in `v[0..3]`, translation lives in the fourth column, and vector transforms evaluate `result = M * v`.

### `core/assets`

The asset system is typed. Asset classes derive from `TypedAsset<T>`, expose a stable asset type name, and load binary payloads through registered codecs.

Runtime loading goes through:

- `AssetRegistry`: maps asset types to codecs.
- `AssetManager`: loads typed assets synchronously or asynchronously.
- `IAssetBinarySource`: abstracts where cooked binary data comes from.
- `AssetRef<T>`: stores typed virtual-path references between assets/components.

The loader's runtime binary source is a mounted `VolumeSession`, so assets are loaded from cooked volume records rather than directly from authored source files.

### `core/filesystem`

The filesystem layer includes volume mounting and volume segment naming. Runtime assets are stored in cooked volume segments, and the loader looks for a `graphics` volume segment in `res`.

### `core/metascript`

Metascript is the parser/lexer layer used for authored `.nwb` metadata. Cookers parse source metadata through this layer and validate asset-specific schemas before producing runtime binaries.

### `core/ecs`

The ECS owns entity lifetime, component pools, system storage, queries, message buffers, and ticking. `World` is the ownership source of truth. `Entity` is the component operation facade.

Core ECS is content-agnostic. Scene/render/model/skinning components live under `impl/`, not in `core/ecs`.

### `core/frame`

`Frame` owns platform setup, window lifecycle, graphics initialization, input dispatch, project update callbacks, render pass execution, timing, arenas, worker pools, telemetry, and frame graph capture.

Project code requests shutdown through `ProjectRuntimeContext::requestQuit`, which maps to `Frame::requestQuit`.

### `core/graphics`

The graphics layer is an explicit API abstraction with a Vulkan backend selected by default in the current tree. The backend contract covers:

- device and adapter enumeration
- swapchain and backbuffer handling
- buffers, textures, heaps, and staging resources
- shader modules and shader libraries
- graphics, compute, meshlet, and ray tracing pipelines
- binding layouts, binding sets, descriptor tables, and bindless layouts
- command lists
- barriers and resource state tracking
- framebuffers and render passes
- acceleration structures and shader binding tables
- GPU timing
- GPU crash diagnostics hooks
- feature queries

Feature queries include meshlets, ray query, ray tracing acceleration structures, ray tracing pipelines, sampler feedback, variable rate shading, shader specializations, virtual resources, cooperative vector support, and advanced ray tracing extensions.

## Runtime Boot Flow

The loader startup sequence is:

1. Install crash capture immediately, before parsing CLI options or initializing logging.
2. Parse loader options such as log server address, crash upload token, and debug GPU validation.
3. Initialize logging, either through the log server client or standalone logging.
4. Create the `Frame`, which owns graphics, input, project arenas, thread pools, job systems, performance capture, telemetry capture, and the platform window loop.
5. Initialize graphics and the platform window.
6. Resolve and mount the cooked `graphics` volume from `res`.
7. Register auto-collected asset codecs.
8. Create the `AssetManager` over the mounted volume.
9. Load shader archive records from the cooked shader archive index.
10. Build `ProjectRuntimeContext`, including graphics, input, asset manager, frame graph registry, telemetry hooks, shader path resolver, and quit callback.
11. Create project callbacks through `CreateProjectEntryCallbacks`.
12. Call `onStartup`, then enter the frame main loop.
13. Each frame calls the project update callback, ticks ECS systems, renders registered render passes, and presents.
14. On shutdown, project callbacks and engine-owned resources are torn down in order.

The project-facing API is intentionally small:

- `QueryProjectFrameClientSize`
- `QueryProjectWindowTitle`
- `CreateProjectEntryCallbacks`
- `CreateInitialProjectWorld`
- `DestroyInitialProjectWorld`

`ProjectRuntimeContext` is the bridge from project code into engine services.

## Memory, Jobs, and Ownership

The engine uses explicit arenas and engine-owned allocators rather than broad process-global allocation. Important runtime ownership areas include:

- graphics object arena
- project object arena
- persistent and scratch arenas
- asset arena
- crash reporting arena
- domain-specific arena names for diagnostics

`core/alloc` provides global and persistent arenas, scratch allocation, TLSF allocation, thread pools, job system orchestration, and standalone allocation runtime support.

The frame owns separate graphics and project scheduling resources. The graphics layer uses `Alloc::JobSystem` for orchestration-level async work, while Vulkan internals retain `Alloc::ThreadPool` for fine-grained parallel workloads.
