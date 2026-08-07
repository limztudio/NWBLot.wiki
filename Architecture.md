# Architecture

NWBLot is not arranged as a single monolithic application. It is organized around reusable engine infrastructure, implementation-specific engine systems, a deterministic asset cooker, a loader/runtime shell, and project code. The current project is the Testbed, but the loader/project boundary is intentionally small enough for other projects to use the same runtime path.

## Repository Map

Major source roots:

- `global/`: platform-independent utilities, containers, strings, smart pointers, math, filesystem helpers, text helpers, blocking read/write helpers, compile/platform macros, synchronization primitives, process helpers, atomics, and low-level algorithms.
- `core/`: reusable engine services, including allocation, application/log helpers, crash capture, assets, filesystem volumes, frame/window loop, input, graphics, ECS, mesh utilities, metascript parsing, performance capture, and telemetry.
- `impl/`: concrete engine implementations built on the core service layer, including authored/cooked asset types, asset cookers, ECS scene/content components, renderer systems, mesh/skinning/model systems, CSG integration, and ImGui integration. The renderer implementation is split by domain under `impl/ecs_render`: `kernel`, `shared`, `shader`, `mesh`, `material`, `deferred`, `csg`, `avboit`, and `raytrace`; the model-renderer adapter is an explicit neighboring module at `impl/ecs_model_renderer`.
- `resource_cooker/`: the executable that scans authored asset roots and writes cooked runtime volume data.
- `loader/`: the runtime executable shell. It sets up logging, crash capture, frame/graphics/input, mounts cooked resources, registers assets, and runs project callbacks.
- `CoolStuff/Testbed/`: the current project using the engine. It builds a startup scene with a skinned character, ground plane, camera, lights, and ImGui controls.
- `tests/`: focused GTest suites and smoke executables for core systems, rendering behavior, CSG, transparency, scene components, crash packaging, telemetry, mesh processing, and Testbed/window capture.
- `utilities/`: standalone helper tools such as `nwb_fbx_to_nwb`.
- `logger/`: the logging client/server system (and standalone logger) used by the loader, tools, and tests.
- `configuration/`: toolchain and build-configuration support.
- `3rd_parties/`: flat, offline third-party packages used by the engine; see [Third-Party Packages](Third-Party-Packages) for vendoring metadata and CMake wiring rules.

`global/` and `core/` are separate top-level architectural domains. Keep reusable engine services under `core/`; the retired `global/core/` layout must not be recreated by a move or revert.

## Layering

`global` is the shared substrate. It provides math, containers, string/storage primitives, filesystem helpers, process helpers, synchronization, and compiler/platform macros.

The core service layer under `core/` owns reusable engine infrastructure. It does not own production scene content. Its systems are content-agnostic: assets, ECS mechanics, frame ownership, graphics abstractions, filesystem volumes, logging, crash handling, telemetry, and common runtime utilities.

`impl` owns concrete engine behavior. Scene components, renderer-facing ECS systems, material/shader/mesh/model assets, CSG support, skinning, and UI integration live there. This keeps the core service layer generic while still letting the engine ship a complete rendering/content stack.

`loader` is the runtime shell. Project code supplies callbacks and creates an ECS world, while the loader owns the common startup/shutdown path.

`Testbed` is an engine client. It links the loader, asset modules, scene/mesh/model/skinning/render/UI ECS modules, and authored project assets. The Testbed does not directly parse authored assets at runtime; it asks the loader-provided `AssetManager` for cooked typed assets.

## Ownership Boundaries

Important ownership boundaries:

- `global` should not depend on engine systems.
- `core` should stay content-agnostic.
- `impl` may depend on the core service layer and owns engine-provided content systems.
- projects depend on the loader/project API and concrete engine modules they choose to use.
- shader-language compilation stays in cook targets.
- runtime graphics consumes cooked shader bytecode and shader archive records.
- project-authored assets live under project trees such as `CoolStuff/Testbed/assets`.
- shared reusable shader and material-interface assets live under `impl/assets`.

## Core Systems

### `global`

`global/` contains the low-level substrate used across the repository:

- scalar and SIMD math
- row-stored matrix conventions
- fixed/vector/hash containers
- string and compact string types
- shared text helpers such as trimming, prefix checks, UTF-8 decoding, BOM stripping, and JSON text escaping
- filesystem paths and archive helpers
- platform blocking I/O helpers for complete file-descriptor or handle reads/writes
- process and shared-library helpers
- platform/compiler macros
- smart pointers and refcount helpers
- synchronization and atomics
- generic arena base classes and allocation accounting; concrete arena implementations remain under `core/alloc`

The public math API lives at global scope. `SIMDMatrix` stores row vectors in `v[0..3]`, translation lives in the fourth column, and vector transforms evaluate `result = M * v`. Scene transforms use decomposed position, quaternion rotation, and scale in ECS components, while asset/model transforms use explicit matrix payloads where that better matches authored data.

Generic arena foundations are intentionally part of `global`, so low-level code can use their accounting and allocation interface without taking a dependency on the higher-level `core/alloc` domain. `core/alloc` owns the concrete global, persistent, scratch, and job-related allocator services.

### `core/assets`

The asset system is typed. Asset classes derive from `TypedAsset<T>`, expose a stable asset type name, and load binary payloads through registered codecs.

Runtime loading goes through:

- `AssetRegistry`: maps asset types to codecs.
- `AssetManager`: loads typed assets synchronously or asynchronously.
- `IAssetBinarySource`: abstracts where cooked binary data comes from.
- `AssetRef<T>`: stores typed virtual-path references between assets/components.

The loader's runtime binary source is a mounted `VolumeSession`, so assets are loaded from cooked volume records rather than directly from authored source files.

More detail:

- `TypedAsset<T>` binds a C++ type to an asset type name such as `shader`, `material`, `mesh`, `skin`, `skeleton`, or `model`.
- `AssetCodec<T>` owns binary deserialization for one typed asset class.
- cook builds can also use codecs for serialization.
- Asset modules register runtime codecs through `AssetCodecAutoRegistrar`. The generic `AssetVolumeCooker` registers through `AssetCookerAutoRegistrar`; graphics-specific cook preparation and metadata parsing use the volume-preparer and metadata-parser registries. The common `CreateAssetCodec<T>` and `CreateAssetCooker<T>` helpers construct the standard factory products, while collection deduplicates factories before registration.
- At startup the loader drains the collected codec factories into `AssetRegistry`; the resource cooker similarly drains cooker factories into `AssetCookerRegistry` before parsing command-line options.
- `AssetManager::loadSync` reads bytes from an `IAssetBinarySource`, then asks `AssetRegistry` to deserialize by asset type.
- async loading is represented by request IDs and `AssetLoadResult`, with optional external async executor support.

Shared cook infrastructure also lives here: `core/assets/bunch` expands generic asset bunches, while `core/assets/volume` owns the staged volume writer, object cache, and pack-manifest support. Asset-specific parsing and serialization remain in implementation modules.

### `core/filesystem`

The filesystem layer separates volume responsibilities by lifetime. `volume_types.h` carries shared build and mount descriptions; `volume_file_system.h` owns mounted-segment storage, metadata, direct file operations, and compaction; and `volume_session.h` is the narrow runtime/cook entry point used to load, create, push, flush, and read asset data. `volume_build.h` handles whole-map batch builds, while `volume_staging.h` owns stage-directory cleanup and transactional segment promotion.

Runtime assets are stored in cooked volume segments, and the loader looks for the `graphics` volume in `res` through a read-only `VolumeSession`.

Volume publishing is staged. The cooker builds a volume in a staging directory and promotes the finished segments into the output directory. Existing segments can be backed up and restored if promotion fails. The graphics cooker uses the session and staging APIs directly so its pack manifest can feed cached object payloads as well as in-memory bytes.

### `core/metascript`

Metascript is the parser/lexer layer used for authored `.nwb` metadata. Cookers parse source metadata through this layer and validate asset-specific schemas before producing runtime binaries.

### `core/ecs`

The ECS owns entity lifetime, component pools, system storage, queries, message buffers, and ticking. `World` is the ownership source of truth. `Entity` is the component operation facade.

Core ECS is content-agnostic. Scene/render/model/skinning components live under `impl/`, not in `core/ecs`.

The world also implements `Alloc::ITaskScheduler`, so ECS systems can be scheduled through the world-owned scheduler. Systems declare component access, and the world handles component pool creation, entity component lists, and message buffers.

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
- descriptor-buffer-compatible layouts, heap-backed resource tables, and a live global descriptor heap
- logical Graphics/AsyncCompute lanes, accepted submission dependencies, command lists, and owner-aware resource-state handoffs
- barriers and resource state tracking
- framebuffers and render passes
- acceleration structures and shader binding tables
- GPU timing
- GPU crash diagnostics hooks
- feature queries

Feature queries include meshlets, ray query, ray tracing acceleration structures, ray tracing pipelines, variable rate shading, shader specializations, wave/subgroup lane counts, cooperative vector support, and advanced ray tracing extensions. The sampler-feedback and virtual-resource identifiers remain only as deprecated unsupported compatibility slots with stable ordinals; they are not active backend capabilities. The Vulkan backend reports the lane count from core Vulkan subgroup properties; `Graphics::queryWaveLaneCount()` returns that value or a conservative 64-lane fallback when a backend cannot report one.

For loader details, see [Runtime Boot](Runtime-Boot). For project callbacks and world creation, see [Project API](Project-API).

The device owns a live global descriptor heap addressed by an opaque `GpuDescriptorHandle`. `VK_EXT_descriptor_buffer` is required: its manager owns the mapped resource and sampler segments used by every renderer pipeline, including generation-safe TLAS blocks. Descriptor indexing remains the required shader feature floor for non-uniform heap indexing, but active code has no classic descriptor-set or alternate heap transport. Pipeline-local layouts carry push constants only; all resources are selected through heap slots. The heap supplies traversal geometry, raster mesh/frame data, scene and light buffers, renderer targets, material-authored cooked texture assets and built-in resources, and UI bindings. Its descriptor segments declare Graphics/AsyncCompute sharing and become Vulkan-concurrent only when those effective lanes use distinct queue families. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

When work moves between primary command lists, `CommandListResourceStateHandoff` carries final state together with queue-sharing and exclusive-owner metadata into the consumer before its first barrier. The scheduler, rather than the handoff itself, establishes execution with accepted submission tokens: same-queue dependencies collapse to queue order, while distinct lanes wait on the producer timeline. Concurrent resources never transfer ownership; exclusive cross-family resources use paired release/acquire barriers. The renderer uses fan-in snapshots for setup and post-G-buffer sibling packets. Its default best-effort AsyncCompute route keeps shadow, software-caustic, and surfel outputs Compute-local through deferred lighting; hardware `dispatchRays` caustics use the Graphics support branch and an explicit handoff to Compute lighting. It then exports concurrent `compositeColor` for the Graphics presentation pass. The caller still retains resource lifetime; see [Renderer Frame Flow](Renderer-Frame-Flow).

## Memory, Jobs, and Ownership

The engine uses explicit arenas and engine-owned allocators rather than broad process-global allocation. Important runtime ownership areas include:

- graphics object arena
- project object arena
- persistent and scratch arenas
- asset arena
- crash reporting arena
- domain-specific arena names for diagnostics

`core/alloc` provides global and persistent arenas, scratch allocation, TLSF allocation, thread pools, job system orchestration, and standalone allocation runtime support.

The frame owns separate graphics and project scheduling resources. The graphics layer uses `Alloc::JobSystem` for orchestration-level async work, while Vulkan internals retain `Alloc::ThreadPool` for fine-grained parallel workloads. The resource cooker also creates a worker thread pool and normally uses one fewer worker than the available core count.

## Runtime Data Direction

The main runtime data direction is:

1. Cooked volume records provide binary payloads.
2. `AssetManager` loads typed assets.
3. ECS components store typed asset references and runtime state.
4. ECS systems expand content into renderer-ready caches and draw state.
5. `RendererSystem` prepares frame targets, material pipelines, CSG state, shadow state, caustic state, transparent state, and composite work.
6. `core/graphics` executes command lists through the active backend.

This direction is deliberate. Runtime code should not reach backward into authored source files for shader compilation, material parsing, or asset schema validation.
