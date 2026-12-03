# Glossary

Short, plain-language definitions of common terms and file types in NWBLot.

## Languages and File Types

- **`.adhd`**: NWBLot's domain implementation and schema language used across `impl/`, `pipeline/` cook tools, `utilities/`, `CoolStuff/Testbed/`, and `tests/`, plus `.adhd` modules paired with C++ files in `loader/` and `logger/`. Compiled by `adhd_compiler` into `.adhd.h` and `.adhd.cpp` files with automatic memory arenas, field layout packing, reflection, serializers, and compiler-decided inlining (with retired `native{}` blocks removed). See [ADHD Language](ADHD-Language).
- **`.nwb`**: Human-readable text file used to define assets (meshes, materials, textures, shaders, models, scenes, UI skins, fonts). Parsed by `core/metascript` during asset cooking.
- **`.nwba`**: Version-2 cooked asset artifact (`BuiltAssetFileHeader`, 64 bytes) produced by `asset_builder` before `asset_gatherer` packs it into a volume. Standalone `.nwb` cooked assets live directly under `__asset_cache/<sha1(lower(absolute path))>.nwba` and are shared across projects.
- **`.nwbobj`**: Cached content-addressed binary object stored in the cook cache to speed up repeated cooks.
- **`.tex`**: Raw linear UASTC compressed texture block file paired with a `.nwb` texture file. Produced by `tex_conv`.
- **`.slang` / `.slangi`**: Slang shader source and shared include files. Engine shaders are authored directly in `.adhd` modules (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`, `[shader(...)]`), which emit `.adhd.slangi` and lower to Slang for offline SPIR-V compilation during cooking; `.slang` / `.slangi` remain supported for Slang `extern` header imports and generated intermediates.
- **`.bind`**: Material parameter interface file declaring `material_constant` and `material_mutable` parameter blocks, textures, and samplers.
- **`.surface`**: Per-material shader hook that computes surface properties (base color, normal, roughness, F0, opacity, and refraction IOR/tint).
- **`.bxdf`**: Per-material lighting function used by deferred lighting and transparent accumulation.
- **`.namesym`**: Symbol lookup sidecar file generated in build-mode runs so the log server can turn hashed `Name` IDs back into readable text in `opt` and `fin` builds.

## Asset and Pipeline Terms

- **Asset Pipeline**: The three-step offline cook workflow (`dependency_computer` -> `asset_builder` -> `asset_gatherer`) that turns authored source files into runtime volumes.
- **Asset Bunch (`bunch`)**: A single `.nwb` file that defines multiple related assets together (for example, a mesh, skeleton, skin, and model imported from one FBX file).
- **Cooked Volume**: The segmented binary archive (mounted from `res/graphics` via `IFilesystem`) that the runtime reads assets from.
- **Virtual Path**: The logical runtime name of an asset inside a cooked volume, such as `impl/ecs_render/mesh/gpu/shared_ms/mesh` or `project/characters/female/model`.
- **`AssetRef<T>`**: A typed handle to an asset identified by its virtual path (`Name`) and asset type.
- **Scene Subsystem Asset (`[subsystem("...")]`)**: A modular slice of scene data (such as environment or subsystem configuration) referenced by a `Scene` asset.
- **Component Asset**: An `[asset("...")]` class implementing `IComponent` across `impl/assets_scene/component_binary.adhd`, `impl/assets_graphics/components.adhd`, and `impl/assets_physics/components.adhd`. It applies authored component data to an entity when the scene loads.

## Runtime and ECS Terms

- **Loader (`loader/`)**: The startup shell that initializes crash reporting, logging, `Core::Frame`, the Vulkan device, the mounted `graphics` volume, and the project callbacks.
- **`Core::Frame`**: The central runtime object that owns the OS window, input, OS services (clipboard, cursor, text input, accessibility), `GraphicsRuntime`, `CpuTaskScheduler`, `GpuTaskScheduler`, telemetry, and the main frame loop.
- **`ProjectRuntimeContext`**: The bundle of engine services passed to project code (`CoolStuff/Testbed`) at startup.
- **ECS (`Core::ECS::World`)**: Entity-Component-System container where **entities** are IDs, **components** are pure data structs (mostly authored in `.adhd`), and **systems** are update passes that process matching entities.
- **`Name`**: A hashed string identifier (`StringHash`) used for fast comparisons and lookups across assets, arenas, and shaders.
- **Arena (`CoreArena`, `GlobalArena`, `ScratchArena`, `s_ClassArena`)**: NWBLot's memory allocators. In `.adhd`, explicit `*Arena` type names and parameters are prohibited: arena-backed fields propagate from their root or mother arena, and local containers use `ScratchArena`.
- **`Expected<T, E>`**: The standard return type for operations that can either return a valid `T` value or fail with an `E` error, without throwing exceptions.

## Rendering and GPU Terms

- **`GpuTaskGraph`**: The per-frame GPU planner where renderer systems declare tasks and resource reads/writes, and the compiler automatically builds barriers, assigns queues, and forms submission packets.
- **Bindless Descriptor Heap**: The single global Vulkan descriptor buffer (`VK_EXT_descriptor_buffer`) holding all sampled images, storage images, buffers, samplers, and TLAS descriptors, indexed by 32-bit `GpuDescriptorHandle` values.
- **Meshlet**: A small cluster of vertices and triangles inside a `Mesh` asset designed for fast GPU culling and rendering.
- **VertexIndexed**: The portable mesh rendering path on devices without hardware mesh shaders that decodes object-space vertices once and draws them with standard indexed vertex rendering (`VS + PS`).
- **Compute Emulation (`CS + PS`)**: The fallback path for mesh shaders that expands meshlets into a vertex buffer using a compute shader before rasterizing.
- **AVBOIT**: Adaptive Volumetric / Order-Independent Transparency used to render layered transparent surfaces with accurate absorption and lighting.
- **CSG (Constructive Solid Geometry)**: Real-time boolean cutting of receiver meshes by analytic cutter shapes (`plane`, `box`, `sphere`, `capsule`), plus CPU-side deformable mesh cutting.
- **Surfel GI**: Screen-spawned world-space surface elements ("surfels") that accumulate multi-frame indirect diffuse bounce lighting using hardware RayQuery or software BVHs.
- **Software BVH**: A GPU-built bounding volume hierarchy of triangles and instances used to trace shadows, caustics, and GI on GPUs without hardware ray tracing.
