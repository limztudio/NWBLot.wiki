# Shader and Material System

NWBLot shader and material handling is cook-driven. Slang source, include metadata, shader variants, and material interface bindings are resolved during cooking. Runtime graphics consumes cooked, versioned shader payloads (exact entry point plus SPIR-V) and typed material payloads.

## Shader Source Layout

Authored shader and material files are all `.adhd` sources:

- code-owned engine and smoke shaders (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`) compiled via `.adhd.slangi` / Slang
- `.adhd` material interface declarations (`[material_constant]`, `[material_mutable]`, and `[material_interface]`)
- `.adhd` material surface providers implementing `INwbMaterialSurfaceProvider`
- `.adhd` material deferred lighting models implementing `INwbDeferredBxdf`

Shared engine shader and GPU ABI `.adhd` modules live alongside their owning engine domains:

- mesh runtime, culling, and binding headers (`impl/ecs_render/mesh/`)
- deferred lighting framework, composite, and debug line pipelines (`impl/ecs_render/deferred/`)
- material pixel-shader authoring helpers (`impl/ecs_render/mesh/material_ps_authoring.adhd`)
- AVBOIT shaders (`impl/ecs_render/avboit/`)
- CSG interval and ray shaders (`impl/ecs_render/csg/`)
- shadow inline RayQuery opaque trace, staged hardware transparent evaluation, light-space, and software traversal shaders (`impl/ecs_render/shadow/`)
- refractive caustic producer, geometry downsample, and resolve shaders (`impl/ecs_render/caustic/`)
- BVH build/sort shaders (`impl/ecs_render/bvh/`)
- runtime mesh decoding, bounds, and skinning compute shaders (`impl/ecs_mesh/runtime/`, `impl/ecs_mesh/skinning/`)
- custom UI raster/output pipelines and effect ABI (`impl/ecs_ui/toolkit/gpu/`: `paint_pipeline.adhd`, `output_pipeline.adhd`, `effect_records.adhd`, glyph SDF/coverage helpers)
- GPU physics compute shaders (`impl/ecs_physics/simulation/gpu/` for broadphase, LBVH, narrowphase, contact/joint/island solvers, GPU-resident step, subsystems, spatial queries, and render-transform export; see [Physics and Simulation](Physics-and-Simulation))
- shared CPU/GPU bindless slots and common helpers (`impl/assets_graphics/{bindless,common}/`)

## Shader Metadata

Code-owned `.adhd` shaders declare concrete physical stage entrypoints directly (`[gpu_kernel]`, `gpu_for`, or `[gpu_pipeline]`):

```cpp
[shader_opt("maximal"), shader_define("MODE", "0", "1")]
[gpu_kernel(8, 8, 1)]
void UpdateTile([semantic("SV_DispatchThreadID")] in u32x3u tid){
    // ...
}
```

Each `[gpu_kernel]`, `gpu_for`, or `[gpu_pipeline]` method maps to its concrete physical shader stage (`VertexShader`, `PixelShader`, `MeshShader`, `ComputeShader`, or ray-tracing shader types; [Asset Types](Asset-Types#1-shader-assets-implassets_shader) lists all 14 stages). Generic `shader` `.nwb` declarations and authored `asset.stage` fields are rejected.

| Attribute | Contract |
| --- | --- |
| `[gpu_kernel]` / `[gpu_pipeline]` / `gpu_for` | Declares concrete physical stage(s) and entrypoint name(s), preserved in compiled SPIR-V. |
| `[shader_define("NAME", "v0", ...)]` | Optional repeatable define axes to expand shader variants (`Nwb...VariantName`). |
| `[shader_opt("none"\|"default"\|"high"\|"maximal")]` | Optional compiler optimization level; omission uses `default`. |
| `[no_param_spill]`, `[wavesize(N)]` | Enforces `<= 128B` push-constant limit without spilling and sets wave size where supported (`[no_param_spill]` applies on `[gpu_kernel]`, `[gpu_pipeline]` classes, and `gpu_for`). |

Virtual shader names are derived automatically from the repository-relative `.adhd` source path and entrypoint (`[shader_name(...)]` is prohibited). SPIR-V capabilities (`spvRayQueryKHR`, `spvGroupNonUniform*`), mesh `payload` parameters, and mesh compute-emulation shadow variants (`NWB_MESH_SHADER_EMULATION_COMPUTE`) are deduced automatically by the compiler and cooker (`ExtractAdhdShaderCookEntries`). Auxiliary archive roles remain separate: `mesh_compute` selects `ComputeShader` assets, while `mesh_object_vertex` selects a `VertexShader`.

The cooker expands define combinations into shader variants and computes dependency/source checksums for cache and determinism. Define names must be ASCII identifiers. Values cannot contain `;`, `|`, NUL/CR/LF, or leading/trailing whitespace because variant signatures must round-trip exactly. Dependency checks use stable alias roots for the repository, generated cook cache, generated material bind includes, and generated CSG modules. Source checksums also include a configuration-independent fingerprint of `SlangCompilerBuildTag()` and `AdhdShaderCompilerVersionTag()` plus shared arguments, capabilities, stage mappings, and optimization options, computed once per nonempty shader-volume append. Cache hits store `<16-hex-source-checksum>.spv` (and lowered-Slang `slang_<16-hex-checksum>.spv`) under `__asset_cache/` alongside GPU-reachable dependency sidecars in `__asset_cache/shader_gpu_deps/<hash>.deps` (`SaveShaderGpuDepSidecar` via `CollectGpuDependencies`).

Dependency discovery splices escaped line endings and masks comments before resolving literal includes. It rejects unplanned macro includes, `#include_next`, and `#import`. Language-level Slang import dependency discovery is unimplemented; first-party shaders use `#include`. Polymorphic shader interfaces (`INwbMaterialSurfaceProvider`, `INwbDeferredBxdf`, `INwbCsgShapeEvaluator`) use `GpuDispatchInterface<I>(id, fallback)` with `--interface-dispatch` (`shader_composition.adhd` / `ShaderProgrammaticInstantiation` / `shader_composition.manifest`) rather than cook-time macro concatenation.

The engine owns the current SPIR-V target/profile (`spirv_1_5`) and adds `spvRayQueryKHR` automatically when RayQuery is used. Hardware ray shaders bind TLAS directly via set 2 (`s_BindlessAccelStructSetIndex`); reflection shaders define `NWB_REFLECTION_OPTICAL_TRANSPORT` (`0`, `1`, `2`, `3`) and `NWB_RT_CSG_ENABLED` as transport variants.

## Shader Compilation

Shader compilation happens in cook targets under `NWB_COOK`. `impl/assets_shader/cook.adhd` includes `impl/assets_shader/cook_slang_compiler.adhd`, which defines `ComputeSlangCompilerFingerprint` and `CompileSlangShaderVariant` alongside compiler workspace and fingerprint support (lowering `.adhd` via `adhd_shader_bridge.*` and compiling Slang in-process to SPIR-V through static `nwb::slang` via `CompileSlangSourceToSpirv`); `impl/assets_graphics/cook_graphics_volume_pipeline.adhd` calls them directly. `global/source_text.{h,adhd}` owns source-line splicing (`SpliceSourceLines`) and comment masking (`MaskCStyleSourceComments`), `adhd_shader_bridge.{h,cpp}` owns `ScanAdhdShaderSourceDirectives` and `ScanAdhdInterfaceDispatchUsages`, and `impl/assets_shader/source_dependencies.adhd` resolves shader includes (`ResolveShaderIncludeFileCached`). `ReadShaderMetadata` and `ReadShaderIncludeMetadata` consume already-parsed metascript `Document`s and own metadata validation, define/variant combinations, dependencies, and checksums. There is no compiler interface, factory, injection path, compile forwarding method, or production file parser overload. All 14 physical stages remain part of the compiler and archive contract. Compilation requests contain:

- shader name
- stage
- entry point
- variant name
- macro definitions
- include directories and resolved dependency files
- source path
- output path
- optimization and RayQuery choices
- UTF-8 BOM stripping metadata

UTF-8 BOMs on shader sources and included files are stripped in memory (`StripUtf8Bom`) before loading modules from memory via `session->loadModuleFromSourceString(...)`. Pooled Slang global sessions isolate compilation without external temp working directories. Fresh output and cache hits both require the complete bounded SPIR-V stream to contain the exact requested entry point for its physical stage. Validated compiler output is atomically promoted to the checksum-named cache record; malformed or wrong-stage cache records are rebuilt.

The compiler treats warnings as errors and preserves the authored entry-point identifier in SPIR-V. Required captured diagnostics must be readable before the compiler result can be accepted. Any emitted diagnostic or error prevents that variant from being cooked. `interface IShader` defines the pure entry-point/bytecode/stage contract (`entryPoint()`, `bytecode()`, `valid()`, `stage()`), while `[asset("...")]` concrete physical-stage classes own `ShaderPayload` storage and concrete codecs using one internally versioned payload layout and shared serialization. Each concrete loader/codec derives its stage via `s_ShaderAssetTypes` and `RequireAssetTypeIndex`, validating the complete bounded SPIR-V stream and exact entry point before publishing state (preserving prior storage on failure). Validation consumes unaligned byte views directly. Runtime assets do not own source strings, include roots, define combinations, or compiler state, and retain no per-object stage field. Backend shader-module validation remains at the selected API boundary.

Shared CPU/GPU graphics ABI constants live alongside their owning engine modules in `.adhd` headers (`impl/assets_graphics/{bindless,common}/`, `impl/ecs_render/*/`, `impl/ecs_ui/toolkit/gpu/`, `impl/ecs_mesh/{runtime,skinning}/`, `impl/ecs_physics/simulation/gpu/`). The neutral `nwb_shader_bytecode` target owns `core/graphics/spirv_entry_point.h` and `.cpp` and declares a public `nwb_common` dependency, alongside the standard internal target defaults. Shader asset runtime/cook targets use it for admission, and `nwb_graphics_backend` uses the same parser for module validation. Payload encoding, concrete types and codecs remain in `impl/assets_shader`; provider-specific headers remain behind graphics selection.

## Shader Archive

The pipeline emits a shader archive index. At runtime, the loader reads archive records and installs a shader path resolver callback in `ProjectRuntimeContext`.

Renderer systems resolve shader assets by:

- shader name
- variant name
- stage name

The resolver returns a cooked virtual path, which is then loaded through `AssetManager` with the concrete shader type and its registered codec. `ShaderAssetLoader::Load<ComputeShader>(...)` and other typed calls derive the physical stage; `LoadForStage(...)` handles genuinely dynamic stage selection. An explicit archive role affects lookup without changing the concrete asset's physical stage. Known references use types such as `AssetRef<PixelShader>`; heterogeneous material stage storage uses `AssetRef<IShader>`. Shared storage and direct getters avoid extra allocation layers, bytecode copies, and per-frame virtual stage dispatch.

## Surface And BXDF Authoring

Material authoring splits surface description from lighting as `.adhd` interface implementations:

- An `INwbMaterialSurfaceProvider` `.adhd` class implements `evaluate(in NwbMeshSurfaceInputs inputs)const override`, calling `GpuLoadMaterial<InterfaceType>(inputs.material)` to read typed material data and returning base color, normal, render coverage, BXDF parameters, specular F0, perceptual roughness, optical absorption tint, and shader-side refraction values. The engine packs F0 and roughness into a dedicated G-buffer target for deferred lighting and reflection shading, and captures the same values for primary glass.
- An `INwbDeferredBxdf` `.adhd` class implements `evaluate(in NwbBxdfSurface surface, in i32x2u pixel, in DeferredBindlessResourceSlots resources)const override` for deferred and transparent lighting.

Shader-side surface color, BXDF color, AVBOIT color, specular F0, perceptual roughness, shadow transmittance, caustic transmission, and GI albedo paths use half precision (`f16` / `VectorHalf` / `f16x4`) where the contract supports it. Color-bearing raster payloads, G-buffer base-color and packed-normal outputs, AVBOIT accumulation and deferred presentation output use `f16x4` / `VectorHalf` (custom UI raster color stays `f32x4` — see `impl/ecs_ui/toolkit/gpu/paint_pipeline.adhd`); world positions and other geometry-sensitive interfaces remain float (`f32` / `VectorSingle`). Material `[material_constant]` and `[material_mutable]` classes can declare `f16`, `f16x2`, `f16x3`, and `f16x4` fields, unpacked directly by `GpuLoadMaterial<T>`. Hardware ray payloads may keep float lanes for packing stability, then narrow back to half-precision hit contracts at the producer boundary. The same bounded-temporary rule extends across engine shaders: meshlet cone-cull sine/cosine factors (`impl/ecs_render/mesh/culling.adhd`), skinned meshlet-bounds cone-cutoff accumulators (`impl/ecs_mesh/runtime/meshlet_bounds_cs.adhd`), software-shadow punctual sine half-angles (`impl/ecs_render/shadow/shadow_ray_setup.adhd`), surfel SH per-ray projection scales, coarse edge-threshold chains, soft-shadow guided-regression B-spline weights and reproject-merge factors, reflection screen-trace confidence chains, refraction IOR/cosine/Fresnel paths (`impl/ecs_render/optics/dielectric.adhd`), transparent-sampling settled-history gates, and combined-wavelet normalized visibility ratios use half precision (`f16`) while widening at float comparisons, accumulators, stores, or buffer/image boundaries.

For materials that declare `surface`, `BuildMaterialPassPixelShaderEntries` (`impl/assets_material/material_avboit_shader_generator.adhd`) inspects the `INwbMaterialSurfaceProvider` class (`ExtractAdhdInterfaceImplClass`) and programmatically instantiates G-buffer pixel shader pipelines using `impl/ecs_render/mesh/material_ps_authoring.adhd`, paired with the shared engine mesh shader `impl/ecs_render/mesh/shared_ms.adhd` (`SharedMeshPipeline`).

For deferred lighting, `BuildDeferredBxdfDispatchTable` (`impl/assets_material/cook_shader_generation.adhd`) assigns deterministic `shadingModelId` values by unique `bxdf` `.adhd` source and records `INwbDeferredBxdf` dispatch entries for `ShaderProgrammaticInstantiation` (`GpuDispatchInterface<INwbDeferredBxdf>` via `--interface-dispatch`). A BXDF supplies project-owned BRDF and light-loop policy and returns linear radiance; scene exposure and display mapping happen once at final presentation. An unknown id renders magenta.

The same `NwbBxdfSurface` contract is shared by deferred lighting, the transparent AVBOIT accumulate path, and ray-hit surface shading (`impl/ecs_render/raytrace/surface_lighting.adhd`). Opaque deferred lighting builds it from the G-buffer. AVBOIT accumulate builds it directly from `INwbMaterialSurfaceProvider` before dispatching `INwbDeferredBxdf`. Harnesses expose `NwbBxdfLightTransmittance`, `NwbBxdfCausticIrradiance`, `NwbSceneResolveLight`, and `NwbBxdfIndirectIrradiance` (`impl/ecs_render/scene/lighting.adhd`). AVBOIT and ray-hit harnesses pass a negative pixel sentinel (`i32x2u(-1, -1)`) to `INwbDeferredBxdf` so screen-space shadow visibility and caustic irradiance resolve to unshadowed/zero without binding screen-space targets.

`BuildShadowSurfaceDispatchTable` (`impl/assets_material/cook_shader_generation.adhd`) assigns `surfaceDispatchId` by unique `surface` `.adhd` source for `INwbMaterialSurfaceProvider` interface dispatch in `NwbShadowDispatchSurface`. Staged hardware transparent gather/evaluate/overflow-continuation and software GPU-BVH traversal use those optical values to integrate Fresnel transmission and Beer-Lambert absorption across geometric entry/exit crossings. The shared soft-shadow resolve combines their colored signal with opaque visibility. If the staged hardware path cannot run, software traversal supplies transparent transmittance. The hardware opaque fast pass accepts opaque blockers without reading the surface table. Opaque occluders also terminate standalone software traversal.

For transparent materials authored with `surface`, `BuildMaterialPassPixelShaderEntries` also instantiates per-material AVBOIT occupancy, extinction, and accumulate pixel shaders (`material_avboit_shader_generator.adhd`) from the shared engine AVBOIT pipeline templates and the material's `INwbMaterialSurfaceProvider`. Transparent draw passes bind these generated shaders so alpha, extinction, and color come from the same surface and BXDF logic as the opaque path. Transparent or refractive materials require a project `surface` provider; explicit `shaders` are restricted to opaque, non-refractive materials. Cooked transparent materials must carry all three AVBOIT pass references; opaque materials must carry none.

## Material Metadata

Material asset metadata supports these fields:

- `interface`
- `surface`
- `bxdf`
- `shaders`
- `shader_variant`
- `parameters`
- `transparent`
- `two_sided`
- `refractive`

`interface` names the project-rooted `.adhd` file declaring `[material_interface]`, `[material_constant]`, and `[material_mutable]`.

`surface` names the project-rooted `.adhd` file implementing `INwbMaterialSurfaceProvider`. When `surface` is present and `shaders` is absent, cooking instantiates the material pixel shader and assigns `SharedMeshPipeline` (`impl/ecs_render/mesh/shared_ms.adhd`).

`bxdf` names the project-rooted `.adhd` file implementing `INwbDeferredBxdf`. It is required at cook time and baked into the material as `shadingModelId`.

`shaders` maps stages to project-rooted shader assets for explicit materials. A material declares either `surface` or `shaders` (never both); explicit stages are permitted only when both `transparent` and `refractive` are zero.

`shader_variant` selects the cooked shader define combination.

`parameters` supplies block-scoped authored values for the typed material layout, including texture and sampler asset paths.

`transparent` selects the transparent renderer path.

`two_sided` affects material/raster behavior.

`refractive` is a material-level caster classification used by refractive shadow and caustic paths. It is separate from `transparent`; the material flag classifies the object, while `INwbMaterialSurfaceProvider` returns `refractionIor`, `shadowAbsorptionTint`, and `renderCoverage`.

`transparent`, `two_sided`, and `refractive` are required explicit `0`/`1` authoring fields. An opaque, single-sided, non-refractive material writes all three zero values. `asset.alpha` is not a material-metadata field; author alpha as a typed material value and return it from `INwbMaterialSurfaceProvider::evaluate`.

Material-authored policy assets use the `project/` virtual root: `interface`, `surface`, and `bxdf` point to project-rooted `.adhd` sources (for example, `"project/shaders/surface.adhd"`), and explicit `shaders` entries name project-rooted shader assets.

## `.adhd` Material Interfaces (`[material_interface]`)

Material interfaces are extracted from `.adhd` files (`ExtractAdhdMaterialInterface` in `impl/assets_material/adhd_material_bridge.*`) declaring:

- `[material_constant]`: immutable material identity and default data (plus optional static texture/sampler slots)
- `[material_mutable]`: mutable parameters that `MaterialInstanceComponent` may override
- `[material_interface]`: top-level container holding one `[material_constant]` field and an optional `[material_mutable]` field

### Static Texture And Sampler References

The material-resource ABI permits `GpuTexture2D<f32x4>` and `GpuSampler` fields only in a `[material_constant]` class, with no default initializers:

```cpp
[material_constant]
class NwbSurfaceMaterial{
    public f16x4 base_color = f16x4(1.0h, 1.0h, 1.0h, 1.0h);
    public GpuTexture2D<f32x4> base_color_map;
    public GpuSampler base_color_sampler;
}

[material_mutable]
class NwbRuntimeMaterial{
    public f16x4 color_tint = f16x4(1.0h, 1.0h, 1.0h, 1.0h);
}

[material_interface]
class NwbSurfaceInterface{
    public NwbSurfaceMaterial surface;
    public NwbRuntimeMaterial runtime;
}
```

The material `.nwb` assigns typed assets through the same block and field names in `asset.parameters`:

```nwb
asset.parameters = {
    "surface": {
        "base_color_map": "project/textures/pattern",
        "base_color_sampler": "engine/samplers/linear_clamp",
    },
};
```

Both values are virtual paths to typed assets. `GpuTexture2D<f32x4>` accepts a 2D `Texture`; `GpuSampler` accepts a `Sampler`. Project and engine roots are both supported.

The cooker records the block/field identity, resource kind/source, asset-name hash, and four-byte constant-byte offset in the cooked material. In memory, each reference owns exactly one typed asset reference selected by its kind: `AssetRef<Texture>` or `AssetRef<Sampler>`. Loading reconstructs that typed reference from the stable virtual-path identity; it never deserializes a `GpuDescriptorHandle`, because descriptor slots are device-lifetime values. Once the global heap is available, the renderer loads/caches the typed asset through `AssetManager`, resolves its heap slot, and patches a working copy of the constant typed bytes.

The patched slot words travel through the draw and trace typed-material uploads, so the same `INwbMaterialSurfaceProvider` can sample them in normal rasterization, AVBOIT, CSG, transparent-shadow traversal, surfel GI, and caustics without a pipeline-local descriptor via `GpuLoadMaterial<Interface>(inputs.material)` and `.sample(...)`.

Resource fields cannot appear in `[material_mutable]` and cannot be overridden by `MaterialInstanceComponent`. The texture runtime supports cube and volume assets, while `[material_constant]` texture fields bind 2D textures.

The cook-time and runtime handoff for shaders, material `.adhd` interfaces, and materials looks like this:

```mermaid
flowchart LR
    ShaderSource["Code-owned shader<br/>.adhd"]
    ShaderMeta["Shader list<br/>adhd_shaders.list"]
    BindSource["Material interface<br/>[material_interface] .adhd"]
    SurfaceSource["Surface provider<br/>INwbMaterialSurfaceProvider .adhd"]
    BxdfSource["Deferred BXDF<br/>INwbDeferredBxdf .adhd"]
    MaterialMeta["Material metadata<br/>.nwb"]
    ShaderCook["Shader cook<br/>variants + SPIR-V"]
    BindCook["Interface cook<br/>typed layout + resource refs"]
    GeneratedPS["Programmatic material PS"]
    GeneratedAvboitPS["Programmatic AVBOIT PSs"]
    DispatchTables["Interface dispatch tables<br/>shader_composition.adhd"]
    MaterialCook["Material cook<br/>typed bytes + resource/shader refs"]
    Archive["Shader archive index"]
    MaterialAsset["Material asset"]
    Runtime["Runtime renderer"]
    Binding["Typed material heap words"]

    ShaderSource --> ShaderCook
    ShaderMeta --> ShaderCook --> Archive --> Runtime
    BindSource --> BindCook --> MaterialCook
    SurfaceSource --> GeneratedPS --> ShaderCook
    SurfaceSource --> GeneratedAvboitPS --> ShaderCook
    BxdfSource --> DispatchTables --> ShaderCook
    SurfaceSource --> DispatchTables
    MaterialMeta --> MaterialCook
    GeneratedPS --> MaterialCook
    GeneratedAvboitPS --> MaterialCook
    MaterialCook --> MaterialAsset --> Runtime --> Binding
```

## Typed Layout

The material cooker builds:

- layout hash
- typed layout block table
- typed layout field table
- packed typed block bytes
- block lookup
- parameter lookup

Numeric field families in `[material_constant]` and `[material_mutable]` (`impl/assets_material/field_types.adhd`) include `b8`, `i8`, `u8`, `i16`, `u16`, `f16`, `i32`, `u32`, and `f32` in scalar, `x2`, `x3`, and `x4` vector forms (plus `GpuTexture2D<f32x4>` and `GpuSampler` resource handles in `[material_constant]`).

Each resource field occupies one initially-zero, four-byte slot word in the constant payload. Its cooked typed-asset reference determines how the renderer patches that word. Resource kind and placement participate in layout validation so a numeric `u32` cannot masquerade as a resource field.

16-bit `f16*` fields are packed tightly as 16-bit values, and typed blocks are padded to the material word size used by the renderer.

## Runtime Material Binding

Material and shader parameter binding is typed-only over the global descriptor heap (`GpuLoadMaterial<T>` backed by `impl/ecs_render/mesh/material_typed_{accessors,bindings,constants}.adhd`).

The renderer requires:

- `[material_interface]` typed layout matching the material binary
- consistent layout hashes and stable authored instance identifiers

In the generated material path, the pixel shader reads typed material data via `GpuLoadMaterial<T>(inputs.material)` inside `INwbMaterialSurfaceProvider` while the shared mesh shader stays generic and interface-free.

## Material Instances

`MaterialInstanceComponent` stores mutable overrides:

- material interface name
- override vector
- revision

Each override records:

- parameter name
- block name
- field name
- field type
- packed value

`f16x4` mutable overrides are packed into the same 16-bit typed layout as authored `f16x4` defaults.

Static `GpuTexture2D` and `GpuSampler` fields are intentionally absent from this override path. Their resource identities are part of the cooked material contract rather than per-instance mutable data.

The renderer prunes material instance mutable cache state during system update and gathers typed bytes for upload during material pass rendering.

Material draw and shadow gathering probe the typed-byte deduplication map with a borrowed byte span and its hash. A hit avoids a temporary owning copy and scratch allocation. A miss retains an owned key for the gather lifetime and copies it before growing the upload vector, so input that aliases that vector remains valid. Hash and length checks are followed by exact byte comparison to distinguish collisions.

## Renderer Use

The renderer consumes material data in several places:

- material pipeline creation
- shader variant selection
- generated surface pixel shader execution
- deferred BXDF dispatch by shading-model id
- surface dispatch by `surfaceDispatchId` for shadow optical evaluation
- refractive caster classification for shadow and caustic work
- material pass draw item gathering
- typed material byte upload
- static material texture/sampler resource resolution and typed-slot patching
- opaque pass rendering
- CSG receiver surface/cap rendering
- transparent AVBOIT pass rendering, including per-material occupancy, extinction, and accumulate shading

Materials expose the mesh and pixel stages for the ECS renderer. If the device lacks native mesh shader support, eligible engine mesh programs use the persistent indexed route. Other draws derive compute-emulation resources from the authored mesh shader path. Neither route requires a different authored material.
