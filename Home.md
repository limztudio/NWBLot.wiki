# NWBLot Engine Overview

NWBLot is a C++ x64 game/rendering engine built around a cooked asset pipeline, an ECS runtime, and a Vulkan-oriented graphics layer. The repository is not arranged as a single monolithic application. It is split into reusable core systems, concrete engine/content implementations, a resource cooker, a loader/runtime shell, and the Testbed project that exercises the engine.

The current engine direction is material-driven rendering over mesh shader style content. Hardware mesh shaders are used when the selected Vulkan device supports them; otherwise the renderer derives an internal compute-emulation path from the same authored mesh shader. Ray tracing is feature-gated independently and can use hardware acceleration when acceleration structures, ray tracing pipeline, and ray query support are present. When hardware ray tracing is unavailable, renderer code has software/GPU-BVH fallback paths for the shadow visibility work.

## Repository Map

The major source roots are:

- `global/`: foundational platform-independent utilities, containers, strings, smart pointers, math, filesystem helpers, compile/platform macros, synchronization primitives, process helpers, and low-level algorithms.
- `core/`: reusable engine services. This includes allocation, common application entry/log helpers, crash capture, assets, filesystem volumes, frame/window loop, input, graphics, ECS, mesh utilities, metascript parsing, performance capture, and telemetry.
- `impl/`: concrete engine implementations built on `core/`. This owns authored/cooked asset types, asset cookers, ECS scene/content components, renderer systems, mesh/skinning/model systems, CSG integration, and ImGui UI integration.
- `resource_cooker/`: the executable that scans authored asset roots and writes cooked runtime volume data.
- `loader/`: the runtime executable shell. It sets up logging, crash capture, frame/graphics/input, mounts cooked resources, registers assets, and runs project callbacks.
- `Testbed/`: the current project using the engine. It builds a startup scene with a skinned character, ground plane, camera, directional light, point light, and ImGui controls.
- `tests/`: focused GTest suites and smoke executables for core systems, rendering behavior, CSG, transparency, scene components, crash packaging, telemetry, mesh processing, and Testbed/window capture.
- `utilities/`: standalone helper tools such as `nwb_fbx_to_nwb`.
- `3rd_parties/`: flat third-party packages used by the engine.

## Build Model

The repository uses CMake with Ninja Multi-Config and Clang/LLVM. x64 is the supported target architecture; 32-bit is intentionally unsupported. The supported build configurations are:

- `dbg`: no optimization and no inlining.
- `opt`: optimized, with only primitive inlining and frame pointers available.
- `fin`: optimized final-style build with inlining and limited debugging.

Main configure presets:

- `linux-clang-x64`: full Linux build with Testbed enabled.
- `linux-clang-engine-x64`: Linux engine-only build.
- `linux-clang-testbed-x64`: Linux Testbed-oriented build.
- `windows-clang-x64`: full Windows build with Testbed enabled.
- `windows-clang-engine-x64`: Windows engine-only build.
- `windows-clang-testbed-x64`: Windows Testbed-oriented build.

Main build presets:

- `linux-clang-dbg`, `linux-clang-opt`, `linux-clang-fin`
- `windows-clang-dbg`, `windows-clang-opt`, `windows-clang-fin`
- Engine-only and Testbed-only variants also exist for each platform/configuration.

On Linux in this repository, use the bundled CMake/CTest tools:

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-dbg
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
```

The Testbed build depends on cooked assets. When `nwb_resource_cooker` is available, the Testbed target automatically cooks assets from:

- `impl/assets`
- `Testbed/assets`

The cooked output is written under the runtime `res` directory, and the cooker cache lives under `__build_obj/asset_cache/...`.

## Runtime Boot Flow

The loader is the runtime shell for projects. Its startup sequence is:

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

## Memory, Jobs, and Frame Ownership

The engine uses explicit arenas and engine-owned allocators rather than broad process-global allocation. Important runtime ownership areas include:

- graphics object arena
- project object arena
- persistent/scratch arenas
- asset arena
- crash reporting arena
- domain-specific arena names for diagnostics

`core/alloc` provides:

- global and persistent arenas
- scratch allocation
- TLSF allocation
- thread pools
- job system orchestration
- standalone allocation runtime support

The frame owns separate graphics and project scheduling resources. The graphics layer uses `Alloc::JobSystem` for orchestration-level async work, while Vulkan internals retain `Alloc::ThreadPool` for fine-grained parallel workloads.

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

`Frame` owns:

- platform setup and window lifecycle
- graphics initialization
- input dispatcher
- project update callback
- render pass execution
- frame timing
- project and graphics arenas
- project and graphics worker pools
- telemetry and frame graph capture

Project code requests shutdown through `ProjectRuntimeContext::requestQuit`, which maps to `Frame::requestQuit`.

### `core/graphics`

The graphics layer is an explicit API abstraction with a Vulkan backend selected by default in the current tree. The backend contract covers:

- device and adapter enumeration
- swapchain/backbuffer handling
- buffers, textures, heaps, and staging resources
- shader modules and shader libraries
- graphics, compute, meshlet, and ray tracing pipelines
- binding layouts, binding sets, descriptor tables, and bindless layouts
- command lists
- barriers/resource state tracking
- framebuffers and render passes
- acceleration structures and shader binding tables
- GPU timing
- GPU crash diagnostics hooks
- feature queries

Feature queries include meshlets, ray query, ray tracing acceleration structures, ray tracing pipelines, sampler feedback, variable rate shading, shader specializations, virtual resources, cooperative vector support, and several advanced ray tracing extensions.

## Authored Asset Pipeline

NWBLot separates authored text assets from runtime binary payloads.

Authored sources include:

- `.nwb`: metadata and data declarations parsed by metascript.
- `.slang`: Slang shader source.
- `.slangi`: shared Slang include source.
- `.bind`: typed material interface declarations.

The resource cooker receives:

- `--repo-root`
- one or more `--asset-root`
- `--output-directory`
- optional `--cache-directory`
- optional `--configuration`
- optional `--asset-type`

For the Testbed build, CMake invokes the cooker with both engine assets and project assets:

```sh
nwb_resource_cooker \
  --repo-root <repo> \
  --asset-root impl/assets \
  --asset-root Testbed/assets \
  --output-directory <runtime>/res \
  --cache-directory <repo>/__build_obj/asset_cache/<platform>/<arch>/<domain> \
  --configuration <dbg|opt|fin>
```

Cooked graphics/runtime data is consumed from the mounted volume at runtime. Runtime graphics does not compile shader source directly; shader-language compilation stays in cook targets.

## Concrete Asset Types

### Shader Assets

Shader assets are authored with `.nwb` metadata and Slang source. A shader asset records:

- stage, such as `mesh`, `ps`, `cs`, or ray tracing stages
- target profile, such as `spirv_1_5`
- entry point
- include roots

The cook step compiles Slang to SPIR-V bytecode and writes deterministic runtime shader payloads. Runtime `Shader` assets load bytecode only.

### Material Assets

Materials are typed and shader-driven. A material asset declares:

- `interface`
- `shaders`
- `shader_variant`
- `parameters`
- `transparent`
- `two_sided`

The material interface comes from a `.bind` file. A `.bind` file declares typed blocks, fields, defaults, and block classes:

- `material_constant`: immutable material identity data.
- `material_mutable`: default values that can be overridden by a `MaterialInstanceComponent`.

Typed material data is packed into deterministic block bytes. Runtime rendering binds material typed storage through generated typed accessors at binding `6`; legacy string lookup/fallback material binding is not part of the current renderer path.

### Mesh Assets

Mesh assets contain geometry streams and meshlet data:

- positions
- normals
- tangents
- UVs
- colors
- meshlet descriptors
- meshlet bounds
- packed local vertex references
- packed primitive indices

The renderer is built around meshlet-style submission. Hardware mesh shader devices can use the mesh path directly; devices without mesh shader support use an internal compute-emulation rendering path derived from the mesh shader source.

### Skeleton and Skin Assets

Skeleton assets contain joints, parent indices, bind poses, child ranges, child indices, and a joint-name lookup map.

Skin assets bind a mesh to a skeleton and store:

- four-weight/four-index influences
- inverse bind matrices

`impl/ecs_mesh/skinning` owns runtime skinned mesh cache resources and GPU skinning work.

### Model Assets

Model assets compose scene objects out of typed asset references. A model can contain:

- skeleton objects
- static mesh objects with material references
- skinned mesh objects with mesh, skin, material, and skeleton-object references

The model ECS system expands model assets into the runtime entities/components required by rendering and skinning.

### CSG Shape Cook Data

CSG shape metadata is cooked separately. Built-in runtime shapes include:

- plane
- box
- sphere
- capsule

Each shape type has a name, shader module include, parameter byte size, default parameter bytes, and optional CPU bounds callback. CSG receiver and cutter ECS components connect those shapes to renderer work.

## ECS Content Model

Content systems live under `impl/` and are layered on top of `core/ecs`.

Important runtime components include:

- `TransformComponent`: aligned decomposed position, rotation quaternion, and scale.
- `CameraComponent`: camera projection data.
- `ActiveCameraComponent`: identifies the active camera entity.
- `LightComponent`: light color/intensity/range state.
- `MeshComponent`: typed reference to a static mesh.
- `SkinnedMeshBindingComponent`: typed mesh/skin references, skeleton entity, and runtime mesh handle.
- `ModelComponent`: typed reference to a model asset.
- `RendererComponent`: material reference and visibility flag.
- `MaterialInstanceComponent`: mutable material parameter overrides.
- `StaticCsgMeshComponent` and `SkinnedCsgMeshComponent`: mark CSG receivers.
- `CsgCutterComponent`: shape type, receiver group, transforms, and parameter bytes.
- `UiComponent`: callback-driven ImGui drawing.

This split keeps ECS infrastructure generic while scene, model, render, CSG, and UI behavior remain in implementation modules.

## Renderer Architecture

The central renderer is `RendererSystem`. It is both an ECS system and a render pass. It owns subsystem state and delegates work to specialized subsystems:

- `RendererShaderSystem`
- `RendererMeshSystem`
- `RendererMaterialSystem`
- `RendererCsgSystem`
- `RendererDeferredSystem`
- `RendererAvboitSystem`
- `RendererRayTracingSystem`

The renderer validates and recreates frame targets when dimensions, sample count, or presentation framebuffer compatibility changes. Pipeline caches must include framebuffer/render-target compatibility, not only material or shader identity.

### Mesh and Material Pass

The material pass consumes ECS draw state from mesh/model/skinning components and material assets. Materials expose only the mesh and pixel stages for the ECS renderer. If native mesh shaders are unavailable, the renderer derives compute-emulation resources from the mesh shader internally.

The render path choice is material/device dependent:

- `MeshShader + PS` when the material has a mesh stage and the device supports mesh shaders.
- `CS + PS` through compute emulation when the device does not support mesh shaders.

### Deferred Rendering

The deferred subsystem creates frame targets for scene rendering, lighting, and final composition. It owns deferred lighting and composite pipelines. The composite pass samples the renderer's accumulated outputs and writes to the presentation framebuffer.

Scene camera and light data are uploaded through renderer-owned buffers. Camera state comes from scene ECS components, not from input/controller state.

### CSG Rendering

CSG support is integrated into the renderer. Receiver components define which meshes can be affected, and cutter components define active shape operations. Renderer CSG work includes:

- CSG frame-state building
- interval peel resources
- interval sample state upload
- receiver span building
- interval combining
- cap rendering
- opaque and transparent pass integration

CSG assets and shader includes are cooked so renderer shaders can evaluate shape modules consistently.

### Transparency

Transparent rendering uses AVBOIT-style passes. The renderer owns AVBOIT targets and binding layouts for:

- low-resolution raster/coverage
- depth warp
- extinction accumulation
- integration/transmittance
- transparent accumulation
- final composite integration with deferred targets

Transparent rendering stays material-driven and shares scene lighting data with the deferred path.

### Ray Tracing and Shadows

The renderer queries hardware ray tracing support through graphics features:

- acceleration structures
- ray tracing pipeline
- ray query

When available, runtime ray tracing builds BLAS/TLAS resources and uses ray tracing pipelines/shader tables for shadow visibility. When hardware ray tracing is unavailable, the renderer can use software/GPU-BVH shadow visibility paths built from available mesh/runtime data. The deferred lighting pass samples the same visibility image either way; when no shadow backend writes it for a frame, it is cleared to an "all lit" state so lighting does not read stale data.

### UI

`impl/ecs_ui` integrates ImGui as an ECS system. Project code creates a `UiComponent` with a draw callback. Input capture state is exposed so project camera controls can yield to UI when needed.

## Testbed Project

The Testbed is the current executable project using the engine. It links the loader/runtime pieces, scene/model/mesh/skinning/render/UI ECS systems, material/shader/mesh/model/skeleton assets, and the cooked engine/project assets.

At startup it creates:

- active camera
- 45-degree directional light
- point light
- female skinned character
- white ground plane
- ImGui control window

Camera controls are project-level state:

- `W/S`: forward/back
- `A/D`: left/right
- Shift: speed boost
- right mouse drag: mouse look

The Testbed deliberately displays the renderer as a mesh-shader path with compute-emulation fallback because the same authored mesh shader is the source for both hardware and emulated paths.

## Diagnostics, Logging, Crash Capture, and Telemetry

Logging is centralized through the logger client/server system, with standalone logger support for tools and non-server runs.

The loader installs crash capture early. Crash packages can include:

- process crash data
- metadata such as runtime and GPU debug mode
- GPU crash reports
- vendor GPU dumps when available
- minimal `gpu_crash.txt` reports when richer diagnostics are unavailable

GPU diagnostics integrate with vendor paths where present:

- NVIDIA Aftermath dumps
- AMD Radeon GPU Detective dumps
- Vulkan device fault details where supported

The frame also owns telemetry capture and upload plumbing. Renderer systems can contribute frame graph information through `IFrameGraphContributor`.

## Verification and Tests

The main debug verification path on Linux is:

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-dbg
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
```

Important test areas:

- `tests/global`: global utilities, filesystem/archive, and low-level helpers.
- `tests/math`: SIMD/scalar math behavior.
- `tests/ecs`: core ECS behavior.
- `tests/scene`: scene/camera components.
- `tests/mesh`: mesh processing and tangent/frame behavior.
- `tests/metascript`: lexer/parser behavior.
- `tests/assets_graphics`: graphics asset cooking/validation.
- `tests/csg`: CSG component/render support.
- `tests/ecs_graphics`: renderer-facing ECS behavior.
- `tests/crash`: crash packaging and GPU crash report behavior.
- `tests/logger_server`: log server crash/report handling.
- `tests/telemetry`: telemetry capture/codec behavior.
- `tests/smoke`: window capture and rendering smoke tests.

Linux convergence and deterministic cook checks are run by isolated two-root resource cooker invocations over `impl/assets` and `Testbed/assets`, with cook success tracked separately from byte-level determinism.

## Current Runtime Feature Check

Last checked: 2026-06-22 KST with the Linux debug Testbed smoke run.

Verification context:

- Build preset: `linux-clang-dbg`
- Testbed smoke output: `__cmake/build/linux-clang-x64/Testing/smoke/dbg/testbed_window_capture.bmp`
- Startup log: `__exec/linux/x64/full/dbg/testbed_20260622_004117.log`
- Captured window size: `1280x900`
- Vulkan device: `AMD BC-250 (RADV GFX1013)`

Observed feature selection:

- Native mesh shaders were not activated on this device. The renderer selected `CS + PS` by compiling mesh shaders for compute emulation because the device does not support mesh shaders.
- Ray tracing was active. Acceleration structure, ray tracing pipeline, and ray query capability were all reported as `true`.
- Runtime ray tracing setup completed, including BLAS builds, scene TLAS creation, RT shadow pipeline creation, and shader table creation.

Conclusion: on this Linux debug run, Testbed rendered through compute-emulated mesh processing while the ray tracing path was enabled.

## Important Design Invariants

Several current engine rules matter when changing code:

- Runtime graphics consumes cooked shader bytecode; do not reintroduce runtime shader source compilation paths.
- Shared CPU/GPU shader ABI constants live under `impl/assets/graphics` in macro-only headers usable by C++ and Slang.
- Material parameters are schema-driven by `.bind` files and typed generated accessors.
- ECS infrastructure stays generic; production scene/content components live in `impl`.
- Renderer camera state comes from scene camera components, not input/controller components.
- `Graphics` owns a required backend for its lifetime; required local device access is treated as an invariant.
- Vulkan feature reporting must reflect enabled feature structs and loaded function pointers, not only extension names.
- CPU/software Vulkan devices are rejected for windowed runtime initialization.
- Asset and shader authored text files use CRLF line endings in the repository.
- CMake/CTest verification in this repo should use the bundled tools under `__cmake/tool-venv/bin/`.

## Mental Model

The engine can be read as a pipeline:

1. Authored `.nwb`, `.slang`, `.slangi`, and `.bind` files describe content.
2. `nwb_resource_cooker` validates and compiles those sources into deterministic cooked volume payloads.
3. The loader mounts the cooked `graphics` volume from `res`.
4. The asset manager loads typed runtime assets from the mounted volume.
5. Project callbacks create an ECS world and project entities.
6. ECS systems expand models, update skinning, process UI, and collect renderable state.
7. `RendererSystem` prepares frame targets and submits material, CSG, deferred, transparency, shadow, and composite work.
8. The graphics backend executes Vulkan command work, presents the frame, and reports timing/telemetry/diagnostics.

That separation is the core of NWBLot: authored assets are cooked ahead of runtime, runtime data is strongly typed, scene behavior is ECS-driven, and rendering is organized around material/meshlet content with explicit feature-gated Vulkan paths.
