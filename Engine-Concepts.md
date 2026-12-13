# Engine Concepts

This page explains the main building blocks of NWBLot in plain, everyday language. Read this before diving into subsystem details.

---

## 1. `.adhd` Language and `adhd_compiler`

Instead of writing repetitive C++ boilerplate, reflection macros, and serialization code by hand, most first-party code outside `global/`, `core/`, and `pipeline/adhd_compiler/`—spanning `impl/`, `pipeline/` cook tools, `utilities/`, `CoolStuff/Testbed/`, and `tests/`, plus `.adhd` helper/entry/format modules paired with C++ files in `loader/` and `logger/`—is authored in `.adhd` files.

- **What you write**: Classes, `MoveOnly` resources (`MoveInto<T>`), interfaces, ECS components and systems, asset schemas (`[asset("...")]` and `[subsystem("...")]`), binary layouts (`[serialize]`, `[align(N)]`), enums, flags, free functions, and separate `.h`/`.cpp` C++ boundaries bound via domain `.h` + `extern` `.adhd` declarations (using the `libclang` importer; `native{}` blocks are prohibited).
- **What `adhd_compiler` generates**: A `<name>.adhd.h` header and `<name>.adhd.cpp` source file.
- **What happens automatically**:
  - Arena-backed fields propagate automatically from their root or mother arena and local containers use `ScratchArena`; explicit `*Arena` type names and parameters are prohibited in `.adhd`.
  - Ordinary class fields are reordered by alignment and size to reduce padding. `[serialize]` preserves field order and uses 1-byte packing when its fields do not need over-aligned storage.
  - Inlining is decided automatically by the `.adhd` compiler itself—users never write `[inline]` or `[noinline]`.
  - Safe parameter passing (`in` for read-only, `mut` for writable, `out` for output/GPU `out`, `in borrow` / `mut forward` / `mut copy`), mandatory `this.` for member access, and no raw pointers, `null`, or `NotNull`.

See [ADHD Language](ADHD-Language).

---

## 2. Loader

`loader` is the startup program that launches an NWBLot application.

Think of the loader as the stage crew that sets up the theater before the actors walk on stage:

- It sets up crash reporting and logging first.
- It creates the window and graphics device.
- It mounts the cooked `graphics` asset volume from the `res/` folder.
- It creates the `AssetManager` and loads the shader lookup table.
- Finally, it calls your project's startup code and runs the main loop.

See [Runtime Boot](Runtime-Boot).

---

## 3. Frame (`Core::Frame`)

`Core::Frame` owns the main application loop and the core runtime services that live for the whole session:

- the platform window and user input (`InputDispatcher` for keyboard, pointer, and gamepads, plus OS clipboard, cursor, accessibility, and text-input services)
- the graphics runtime (`GraphicsRuntime`) and active Vulkan device
- the shared CPU thread pool (`CpuTaskScheduler`)
- the GPU command scheduler (`GpuTaskScheduler`)
- the list of active render passes
- performance timing and telemetry capture

Your project does not write its own OS message loop. Instead, `Core::Frame` runs each frame and calls your project's `onUpdate` function.

See [Frame Life Cycle](Frame-Life-Cycle).

---

## 4. Project (`CoolStuff/Testbed`)

A **project** is the application that runs on top of the engine. `CoolStuff/Testbed` is the reference project in this repository.

A project stays small and focused:

- It lives in its own namespace (`namespace NWB::Testbed`).
- It implements four loader entry functions: `QueryProjectFrameClientSize`, `QueryProjectWindowTitle`, `ConfigureProjectRuntime`, and `CreateProjectEntryCallbacks`. Testbed also owns its `CreateInitialProjectWorld` and `DestroyInitialProjectWorld` helpers.
- It creates the ECS `World`, registers the systems it wants, loads its startup scene from `project/scenes/main` (`CoolStuff/Testbed/assets/project.nwb` `asset.start_scene`) via `ActiveSceneSubsystems::loadProjectStartScene(...)`, and updates gameplay/camera controls each frame.

See [Project API](Project-API) and [Testbed](Testbed).

---

## 5. ECS (`World`, `Entity`, `Component`, `System`)

NWBLot uses an **Entity-Component-System (ECS)** architecture to manage scene state:

- **Entity**: A lightweight ID representing an object in the scene (a camera, a light, a character, a floor mesh, or a UI panel).
- **Component**: A plain data class (usually defined in `.adhd`, such as `TransformComponent`, `CameraComponent`, `ModelComponent`, `RigidBodyComponent`, or `RendererComponent`) attached to an entity.
- **System**: Logic that queries entities with specific components and updates them each frame (for example, `SceneHierarchySystem`, `PhysicsSystem`, `ModelSystem`, `MeshSkinningSystem`, `SoftBodyMeshSystem`, `RendererSystem`, or `UiLayerSystem`).
- **World**: The container that holds all entities, component pools, and systems, and runs system updates in parallel using `CpuTaskScheduler`.

The core ECS framework in `core/ecs/` knows nothing about rendering, 3D physics, or 3D models. All concrete scene, mesh, model, CSG, 3D physics, UI, and renderer components live under `impl/ecs_*` (with CPU/GPU physics solvers under `impl/ecs_physics/simulation/`).

See [Runtime and ECS](Runtime-and-ECS) and [Physics and Simulation](Physics-and-Simulation).

---

## 6. Authored Assets vs. Cooked Volumes

NWBLot strictly separates **authored source assets** from **runtime binary data**:

```text
Authored files (.nwb, .tex) + code-owned .adhd shaders & material modules
    -> Offline Asset Pipeline (dependency_computer -> asset_builder -> asset_gatherer)
    -> Cooked Volume (res/graphics)
    -> Runtime AssetManager -> Typed C++ / .adhd Asset Objects
```

- **Authored assets** include editable text and tool-generated binary sidecars.
- **The asset pipeline** validates every field, compiles Slang shaders to SPIR-V bytecode, builds meshlets, packs material layouts, and bundles the results into segmented volume files.
- **At runtime**, the engine mounts the cooked `graphics` volume through `IFilesystem` and loads typed assets (`Mesh`, `Material`, `Texture`, `Skeleton`, `Skin`, `Model`, `Scene`, `IShader`) by virtual path (such as `project/characters/female/model`). Runtime code never compiles shader source or parses `.nwb` text files.

See [Asset Flow](Asset-Flow), [Asset Pipeline](Asset-Pipeline), and [Cooked Volumes](Cooked-Volumes).

---

## 7. Virtual Paths (`engine/` and `project/`)

Once assets are cooked into a volume, runtime code refers to them using clean virtual paths instead of OS disk paths:

- **`impl/` & `engine/...`**: shared engine CSG shapes, samplers, subsystems, UI defaults (`impl/assets/` -> `engine/...`), and code-owned GPU shaders (for example, `SharedMeshPipeline` in `impl/ecs_render/mesh/shared_ms.adhd`).
- `project/...` — project assets cooked from a project folder like `CoolStuff/Testbed/assets` (for example, `project/materials/mat_white_opaque`).

---

## 8. CPU and GPU Task Schedulers

NWBLot uses two cooperating schedulers owned by `Core::Frame`:

- **`CpuTaskScheduler` (`core/task/cpu/`)**: Runs CPU work across worker threads. ECS system updates, asset cooking, and `.adhd` `parallel` / `parallel_for` blocks all share this single scheduler instead of creating private thread pools.
- **`GpuTaskGraph` & `GpuTaskScheduler` (`core/task/gpu/`)**: Every frame, the renderer describes its GPU passes and which buffers/textures each pass reads or writes. The graph compiler computes hazard barriers, picks Graphics/Compute/Transfer queues, and groups tasks into packets. The GPU scheduler records and submits those packets.

See [CPU Task Scheduler](CPU-Task-Scheduler) and [GPU Task Graph](GPU-Task-Graph).

---

## 9. Bindless Descriptor Heap

Instead of binding different Vulkan descriptor sets for every draw call, NWBLot puts all textures, buffers, samplers, and acceleration structures into one device-wide **Bindless Descriptor Heap** backed by `VK_EXT_descriptor_buffer`.

Resources get a lightweight 32-bit `GpuDescriptorHandle` slot index, and shaders read resources directly from the global heap using that index.

See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

---

## 10. Material-Driven Renderer

`RendererSystem` (`impl/ecs_render/`) draws the scene using materials, meshlets, and deferred lighting:

- **Mesh rendering**: Uses hardware mesh shaders (`VK_EXT_mesh_shader`) when supported, or falls back automatically to cached indexed vertex drawing (`VertexIndexed`) or compute-shader mesh expansion (`CS + PS`).
- **Materials**: Defined in `.adhd` by `[material_interface]` parameter layouts, `INwbMaterialSurfaceProvider` evaluators (color, roughness, normals, IOR), and `INwbDeferredBxdf` lighting functions.
- **Shadows, Caustics, GI, Reflections, and Refraction**: Use hardware ray tracing (`VK_KHR_acceleration_structure` + `VK_KHR_ray_query`) when available, and fall back to GPU-built software BVHs or screen/light-space paths when hardware ray tracing is absent.
- **CSG and Transparency**: Real-time boolean cutters (`CSG`) and order-independent transparency (`AVBOIT`) work directly with the same material system.

See [Renderer](Renderer) and [Renderer Feature Paths](Renderer-Feature-Paths).
