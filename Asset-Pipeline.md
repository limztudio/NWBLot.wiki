# Asset Pipeline

NWBLot separates authored source assets from runtime binary payloads. Authors edit `.nwb` metadata, `.adhd` shader/material modules, and tools prepare binary `.tex` sidecars. The offline asset pipeline cooks and packs them into a `graphics` volume. The runtime loads it through `IFilesystem` and `AssetManager`.

Detailed contracts for specific asset domains live in:

- [Asset Flow](Asset-Flow)
- [Asset Types](Asset-Types)
- [Cooked Volumes](Cooked-Volumes)
- [Texture Conversion](Texture-Conversion)
- [Shader and Material System](Shader-and-Material-System)
- [Mesh, Model, and Skinning](Mesh-Model-and-Skinning)

## Authored Source Formats

Source files live under asset roots (`impl/assets` for shared `engine/` assets, and project trees like `CoolStuff/Testbed/assets` or `tests/smoke/assets` for `project/` assets):

- **`.nwb`**: Asset metadata and data declarations parsed by `core/metascript`.
- **`.tex`**: Raw linear UASTC texture block sidecars paired with texture `.nwb` files.
- **`.adhd` code-owned shaders & materials**: Engine and smoke shaders (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`), `[material_interface]`/`[material_constant]`/`[material_mutable]` layouts, `INwbMaterialSurfaceProvider` surface evaluators, and `INwbDeferredBxdf` lighting models compiled alongside their owning modules and collected in `adhd_shaders.list`.
- **`.slang` / `.slangi`**: Generated Slang shader/include intermediates and Slang `extern` headers compiled to SPIR-V offline.

Meanwhile, the C++ schemas and binary payload layouts for these assets are authored in **`.adhd`** files across `impl/assets_*/` (`impl/assets_shader/types.adhd`, `impl/assets_material/types.adhd`, `impl/assets_mesh/payload_types.adhd`, `impl/assets_model/types.adhd`, `impl/assets_scene/component_assets.adhd`, `impl/assets_subsystem/types.adhd`, etc.) and compiled into C++ during the build by `adhd_compiler`. See [ADHD Language](ADHD-Language).

## Runtime Asset Loading

At runtime, asset loading is strictly typed and read-only:

- Asset types derive from `TypedAsset<T>` and register codecs in `AssetRegistry`.
- `loader` mounts the cooked `res/graphics` volume through `IFilesystem` and wraps it in `FilesystemAssetBinarySource`.
- `AssetManager` reads cooked bytes by virtual path and deserializes typed assets (`Expected<UniquePtr<IAsset>>`).
- Cross-asset references use `AssetRef<T>`.

```mermaid
flowchart TD
    Roots["Asset roots<br/>impl/assets<br/>CoolStuff/Testbed/assets<br/>tests/smoke/assets"]
    Discover["pipeline/launch.py discovers .nwb files"]
    Deps["1. dependency_computer<br/>transitive asset dependencies"]
    Builder["2. asset_builder<br/>shader, material, texture, mesh, skeleton, model, CSG, scene"]
    Validate["Parse and validate<br/>metadata, dependencies, interfaces"]
    CompilePack["Compile and pack<br/>SPIR-V, typed material bytes, meshlets, model data"]
    Artifacts["Shared __asset_cache/*.nwba + project .nwba<br/>plus assets.list"]
    Gather["3. asset_gatherer publishes<br/>staged graphics volume"]
    LoaderMount["loader mounts res/graphics"]
    BinarySource["FilesystemAssetBinarySource"]
    AssetManager["AssetManager + AssetRegistry"]
    TypedAsset["Typed runtime asset"]

    Roots --> Discover --> Deps --> Builder --> Validate --> CompilePack --> Artifacts --> Gather
    Gather --> LoaderMount --> BinarySource --> AssetManager --> TypedAsset
```

## Shader Assets

Code-owned `.adhd` shaders declare concrete physical stage entrypoints directly (`[gpu_kernel]`, `gpu_for`, or `[gpu_pipeline]`) alongside `[shader_opt("none"|"default"|"high"|"maximal")]` and `[shader_define("KEY", "v0", ...)]`; virtual shader names are deduced automatically from source path and entrypoint. SPIR-V capabilities (`spvRayQueryKHR`, `spvGroupNonUniform*`), mesh `payload` parameters, and mesh compute-emulation variants (`NWB_MESH_SHADER_EMULATION_COMPUTE`) are deduced automatically. During CMake build finalization, `nwb_finalize_adhd_namespaces()` / `nwb_finalize_adhd_shaders()` invokes `adhd_compiler --emit-shader-list` to write `${CMAKE_BINARY_DIR}/adhd_shaders.list`, which `pipeline/launch.py` passes to `asset_builder --shader-list`.

During cooking:

- `ExtractAdhdShaderCookEntries` (`impl/assets_shader/cook_shader_metadata.adhd` -> `adhd_shader_bridge.*`) extracts shader entries and define sets; `ComputeSlangCompilerFingerprint` and `CompileSlangShaderVariant` (`impl/assets_shader/cook_slang_compiler.adhd`) lower `.adhd` shaders and compile SPIR-V in-process via static `nwb::slang` (`CompileSlangSourceToSpirv`), treating warnings as errors and preserving exact authored entry-point names.
- `global/source_text.{h,adhd}` owns source-line splicing (`SpliceSourceLines`) and comment masking (`MaskCStyleSourceComments`), `adhd_shader_bridge.{h,cpp}` owns `ScanAdhdShaderSourceDirectives` and `ScanAdhdInterfaceDispatchUsages`, and `impl/assets_shader/source_dependencies.adhd` resolves included files (`ResolveShaderIncludeFileCached`, rejecting unplanned macro includes, `#include_next`, and `#import`) while `StripUtf8Bom` strips BOMs in memory so source checksums and GPU-dependency sidecars (`__asset_cache/shader_gpu_deps/<hash>.deps`) stay exact.
- Before a `.spv` cache record (`<16-hex-source-checksum>.spv`) or runtime payload is accepted, `nwb_shader_bytecode` (`core/graphics/spirv_entry_point.*`) validates the complete bounded SPIR-V stream, exact entry point, and physical stage.
- At runtime, `interface IShader` defines the pure entry-point/bytecode/stage contract (`entryPoint()`, `bytecode()`, `valid()`, `stage()`), while final `[asset("...")]` concrete physical-stage classes own `ShaderPayload` storage and concrete codecs and derive their stage via `s_ShaderAssetTypes` and `RequireAssetTypeIndex`.

## Material Assets

Material schemas and metadata structures live in `impl/assets_material/types.adhd` and `impl/assets_material/cook_types.adhd`. A material `.nwb` file declares:

- `interface` (`project/...` `.adhd` file declaring `[material_interface]`, `[material_constant]`, and `[material_mutable]`)
- `surface` (`project/...` `.adhd` file implementing `INwbMaterialSurfaceProvider`) or explicit `shaders` (never both)
- `bxdf` (`project/...` `.adhd` file implementing `INwbDeferredBxdf`, required)
- `shader_variant` and `parameters`
- explicit `0`/`1` flags for `transparent`, `two_sided`, and `refractive`

When a material uses `surface`, `BuildMaterialPassPixelShaderEntries` (`impl/assets_material/material_avboit_shader_generator.adhd`) inspects the `INwbMaterialSurfaceProvider` class and programmatically instantiates the material pixel shader (`impl/ecs_render/mesh/material_ps_authoring.adhd`), paired with the shared engine mesh shader (`impl/ecs_render/mesh/shared_ms.adhd`, `SharedMeshPipeline`). If `transparent = 1`, it also instantiates the three AVBOIT pixel shaders (occupancy, extinction, accumulate). A transparent material must carry all three AVBOIT shader references, and an opaque material must carry none.

`BuildDeferredBxdfDispatchTable` and `BuildShadowSurfaceDispatchTable` (`impl/assets_material/cook_shader_generation.adhd`) assign deterministic IDs for each unique `bxdf` and `surface` source and feed `ShaderProgrammaticInstantiation` (`--interface-dispatch`, `GpuDispatchInterface<I>`). Static `GpuTexture2D` and `GpuSampler` fields in `[material_constant]` classes are stored as asset references with byte offsets. At runtime, the renderer resolves their global descriptor heap slots and patches a working copy of the material constant bytes.

## Texture Assets

A `texture asset;` `.nwb` file pairs with a same-directory, same-basename `.tex` linear UASTC file. Authors specify `format` (`uastc_ldr_4x4` or `uastc_hdr_4x4`), `dimension` (`2d`, `cube`, or `volume`), `resolution`, and `alpha_mode`. The cooker computes the full mip chain layout from `resolution` and checks the exact `.tex` byte count without re-encoding. At runtime, `CreateTextureGpuResource` and `LoadTextureGpuResource` (`impl/assets_texture/loader.adhd`) upload ASTC 4x4, BC7/BC6H, or RGBA8/RGBA16F according to cached Vulkan device support and register a global sampled-image heap slot. See [Texture Conversion](Texture-Conversion).

## Mesh, Skeleton, Skin, and Model Assets

- **Mesh (`impl/assets_mesh/payload_types.adhd`)**: Geometry streams (positions, normals, tangents, `uv0`, colors) and prebuilt meshlet descriptors, bounds, and packed references. Used by hardware mesh shaders, `VertexIndexed` cached raster, or compute-emulated mesh expansion.
- **Skeleton (`impl/assets_skeleton/joint_types.adhd`)**: Joint names, parent indices, child ranges, and local bind poses.
- **Skin (`impl/assets_mesh/skin_types.adhd`)**: Binds a mesh and a skeleton with 4-influence vertex weights and inverse bind matrices.
- **Model (`impl/assets_model/types.adhd`)**: Composes named `skeletons`, `static_meshes`, and `skinned_meshes`. Skinned model objects reference a `Skin` and local skeleton name (omitting duplicate `mesh` fields because the `Skin` owns the mesh reference).

## CSG, Physics, Scene, and Subsystem Assets

- **CSG Shapes (`impl/assets_csg/shape_id.adhd`)**: Built-in shapes (`engine/csg/plane`, `engine/csg/box`, `engine/csg/sphere`, `engine/csg/capsule`) declare `shape`, `module`, and `eval` (`.adhd` evaluators under `impl/assets/csg/`), receive deterministic GPU shape IDs derived from their canonical names, and emit generated shader evaluation includes.
- **Physics Assets (`impl/assets_physics/`)**: Cook physics materials (`physics_material`), collision layer matrices (`collision_layer_matrix`), convex/compound hulls (`convex_hull`, `compound_hull`), collision BVH meshes (`collision_mesh`), heightfields (`heightfield`), `PhysicsSubsystem`, and 13 physics component assets.
- **Scenes & Subsystems (`impl/assets_scene/`, `impl/assets_graphics/`, `impl/assets_subsystem/`)**: Scene and entity roots (`scene`, `entity`) compose `IComponent` asset records across `impl/assets_scene/`, `impl/assets_graphics/`, and `impl/assets_physics/`, plus modular subsystem assets (`[subsystem("...")]` classes).

## Pipeline Tools in `pipeline/`

The `pipeline/` folder contains four tool executables (`adhd_compiler` written in C++, and three `.adhd` asset-cook tools sharing `nwb_pipeline_tools_common` in `pipeline/CMakeLists.txt` and domain cook workspaces) plus `pipeline/launch.py`:

1. **`adhd_compiler` (`pipeline/adhd_compiler/`)**: Compiles `.adhd` source files into `.adhd.h` and `.adhd.cpp` during the CMake build.
2. **`dependency_computer` (`pipeline/dependency_computer/`)**: Finds transitive `.nwb` dependencies, including textures referenced by selected UI skins.
3. **`asset_builder` (`pipeline/asset_builder/build.adhd`)**: Compiles `.nwb` assets and code-owned ADHD shaders (`--shader-list`) into version-2 `.nwba` artifacts (64-byte `BuiltAssetFileHeader` with `0x4142574e` magic, `version = 2`, `headerSize = 64`, flags, entry count, SHA-256 input fingerprint, payload section byte size, and 64-bit FNV payload-section checksum). Standalone `.nwb` cooked assets are published directly under `__asset_cache/<sha1(lower(absolute path))>.nwba` so projects share cached cooked assets, while project-scoped `.nwba` files are written in the output directory and referenced together in `assets.list`. Already-cached standalone assets and cached shader variants notify via `info(...)`. Roots under `impl` map to `engine/`. Other roots map to `project/`.
4. **`asset_gatherer` (`pipeline/asset_gatherer/gather.adhd`)**: Validates `.nwba` artifacts and cached `.nwbobj` objects, merges identical duplicates or registered graphics metadata via `QueryAutoCollectedAssetGatherMerge()`, writes a staged `VolumeFileSystem`, and promotes the final `graphics` volume into `res/`, attempting rollback on failure.

Run the full asset pipeline from the repository root with:

```console
python -m launcher pipeline --config dbg --asset-root impl/assets CoolStuff/Testbed/assets --output-directory runtime/res
```

## Error Handling and Determinism

Fallible pipeline and volume operations return `Expected<T, E>` (see [Diagnostics and Invariants](Diagnostics-and-Invariants)).

Cooked outputs are designed to be byte-for-byte deterministic when inputs and compiler versions are unchanged. On Linux, determinism is verified by running two isolated pipeline cooks into separate output and cache folders and checking both:

1. that each cook succeeds, and
2. that the two output directories are byte-identical (`diff -qr`).

See [Build and Verification](Build-and-Verification#linux-verification-and-cook-convergence).
