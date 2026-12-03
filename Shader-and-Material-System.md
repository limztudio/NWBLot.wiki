# Shader and Material System

NWBLot shader and material handling is cook-driven. Slang source, include metadata, shader variants, and material interface bindings are resolved during cooking. Runtime graphics consumes cooked, versioned shader payloads (exact entry point plus SPIR-V) and typed material payloads.

## Shader Source Layout

Authored shader and material files include:

- `.adhd`: code-owned engine and smoke shaders (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`, `[shader("...")]`) compiled via `.adhd.slangi` / Slang
- `.surface`: material surface hook source
- `.bxdf`: material lighting BXDF source
- `.bind`: typed material interface declarations

Shared engine shader and GPU ABI `.adhd` modules live alongside their owning engine domains:

- mesh runtime, culling, and binding headers (`impl/ecs_render/mesh/gpu/`)
- deferred lighting framework, composite, and debug line pipelines (`impl/ecs_render/deferred/gpu/`)
- material pixel-shader authoring helpers (`impl/ecs_render/mesh/gpu/material_ps_authoring.adhd`)
- AVBOIT shaders (`impl/ecs_render/avboit/gpu/`)
- CSG interval and ray shaders (`impl/ecs_render/csg/gpu/`)
- shadow inline RayQuery opaque trace, staged hardware transparent evaluation, light-space, and software traversal shaders (`impl/ecs_render/shadow/gpu/`)
- refractive caustic producer, geometry downsample, and resolve shaders (`impl/ecs_render/caustic/gpu/`)
- BVH build/sort shaders (`impl/ecs_render/bvh/gpu/`)
- skinning compute shaders (`impl/ecs_mesh/skinning/gpu/`)
- custom UI raster/output pipelines and effect ABI (`impl/ecs_ui/toolkit/gpu/`: `paint_pipeline.adhd`, `output_pipeline.adhd`, `effect_records.adhd`, glyph SDF/coverage helpers)
- GPU physics compute shaders (`impl/physics/gpu/` for broadphase, LBVH, narrowphase, contact/joint/island solvers, GPU-resident step, subsystems, spatial queries, and render-transform export; see [Physics and Simulation](Physics-and-Simulation))
- shared CPU/GPU bindless slots and common helpers (`impl/assets_graphics/{bindless,common}/`)

## Shader Metadata

Standalone shader `.nwb` files are retired. Code-owned `.adhd` shaders declare concrete physical stage entrypoints directly (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`, or `[shader("...")]`):

```cpp
[shader("compute"), numthreads(8, 8, 1), shader_opt("maximal"), shader_define("MODE", "0", "1")]
void main([semantic("SV_DispatchThreadID")] in u32x3u tid){
    // ...
}
```

The attribute selects or deduces the physical shader stage (mapping to `VertexShader`, `PixelShader`, `MeshShader`, `ComputeShader`, or ray-tracing shader types; [Asset Types](Asset-Types#1-shader-assets-implassets_shader) lists every supported stage). Generic `shader` `.nwb` declarations and authored `asset.stage` fields are rejected.

| Attribute | Contract |
| --- | --- |
| `[shader("stage")]` / `[gpu_kernel]` / `[gpu_pipeline]` / `gpu_for` | Declares concrete physical stage(s) and entrypoint name(s), preserved in compiled SPIR-V. |
| `[shader_define("NAME", "v0", ...)]` | Optional repeatable define axes used to expand shader variants (`Nwb...VariantName`). |
| `[shader_opt("none"\|"default"\|"high"\|"maximal")]` | Optional compiler optimization level; omission uses `default`. |
| `[shader_name("...")]` | Optional virtual shader name (defaults to repo-relative source path without `.adhd`, plus `/<EntryPoint>` when not `main`). |

SPIR-V capabilities (`spvRayQueryKHR`, `spvGroupNonUniform*`), mesh `payload` parameters, and mesh compute-emulation shadow variants (`NWB_MESH_SHADER_EMULATION_COMPUTE`) are deduced automatically by the compiler and cooker (`ExtractAdhdShaderCookEntries`). Auxiliary archive roles remain separate: `mesh_compute` selects `ComputeShader` assets, while `mesh_object_vertex` selects a `VertexShader`.

The cooker expands define combinations into shader variants and computes dependency/source checksums for cache and determinism. Define names must be ASCII identifiers. Values cannot contain semicolons, NUL/CR/LF, or leading/trailing whitespace because variant signatures must round-trip exactly. Dependency checks use stable alias roots for the repository, generated cook cache, generated material bind includes, and generated CSG modules. Source checksums also include a fingerprint of the configured compiler executable content/version and shared arguments, capabilities, stage mappings, and optimization options, computed once per nonempty shader-volume append. Each cache record is one `<16-hex-source-checksum>.spv` under the cache/configuration directory, with no paired checksum sidecar.

Dependency discovery splices escaped line endings and masks comments before resolving literal includes. It rejects unplanned macro includes, `#include_next`, and `#import`. The generated CSG evaluator macro is explicitly declared by its preparation caller. The caller separately tracks the generated source. Language-level Slang import dependency discovery remains unimplemented. Current first-party shaders use includes.

The engine owns the current SPIR-V target/profile (`spirv_1_5`) and adds `spvRayQueryKHR` automatically when RayQuery is used. Hardware ray shaders bind TLAS directly via set 2 (`s_BindlessAccelStructSetIndex`); reflection shaders retain `NWB_REFLECTION_OPTICAL_TRANSPORT` (`0`, `1`, `2`, `3`) and `NWB_RT_CSG_ENABLED` as meaningful transport variants.

## Shader Compilation

Shader compilation happens in cook targets under `NWB_COOK`. `impl/assets_shader/cook.adhd` includes `impl/assets_shader/cook_slang_compiler.adhd`, which defines `ComputeSlangCompilerFingerprint` and `CompileSlangShaderVariant` alongside compiler workspace and fingerprint support (lowering `.adhd` to Slang via `CompileAdhdShaderToSlang` in `adhd_shader_bridge.*` before invoking vendored `nwb::slangc`); `impl/assets_graphics/cook_graphics_volume_pipeline.adhd` calls them directly. `global/source_text.{h,adhd}` owns source-line splicing and comment masking, `impl/assets_shader/cook_types.adhd` parses include directives (`TryExtractIncludeDirective`), and `impl/assets_shader/source_dependencies.adhd` resolves shader includes (`ResolveShaderIncludeFile`). `ReadShaderMetadata` and `ReadShaderIncludeMetadata` consume already-parsed metascript `Document`s and own metadata validation, define/variant combinations, dependencies, and checksums. There is no compiler interface, factory, injection path, compile forwarding method, or production file parser overload. All 14 physical stages remain part of the compiler and archive contract. Compilation requests contain:

- shader name
- stage
- entry point
- variant name
- macro definitions
- include directories and resolved dependency files
- source path
- output path
- optimization and RayQuery choices
- BOM presence recorded during dependency checksum reads

Each compiler invocation owns a unique process/invocation directory for diagnostics, output, and any stripped BOM overlay. Inputs without a BOM compile directly; BOM overlays preserve nested relative includes and encode absolute-root bytes into safe directory components. Cleanup runs on success and failure. Fresh output and cache hits both require the complete bounded SPIR-V stream to contain the exact requested entry point for its physical stage. Validated compiler output is atomically promoted to the checksum-named cache record; malformed or wrong-stage cache records are rebuilt.

The compiler is invoked with warnings enabled as errors and with the option that preserves the authored entry-point identifier in SPIR-V. Required captured diagnostics must be readable before the compiler result can be accepted. A nonzero compiler exit or any emitted diagnostic prevents that variant from being cooked. `interface IShader` defines the pure entry-point/bytecode/stage contract (`entryPoint()`, `bytecode()`, `valid()`, `stage()`), while `[asset("...")]` concrete physical-stage classes own `ShaderPayload` storage and concrete codecs using one internally versioned payload layout and shared serialization. Each concrete loader/codec derives its stage via `s_ShaderAssetTypes` and `RequireAssetTypeIndex`, validating the complete bounded SPIR-V stream and exact entry point before publishing state (preserving prior storage on failure). Validation consumes unaligned byte views directly. Runtime assets do not own source strings, include roots, define combinations, or compiler state, and retain no per-object stage field. Backend shader-module validation remains at the selected API boundary.

Shared CPU/GPU graphics ABI constants live alongside their owning engine modules in `.adhd` headers (`impl/assets_graphics/{bindless,common}/`, `impl/ecs_render/**/gpu/`, `impl/ecs_ui/toolkit/gpu/`, `impl/ecs_mesh/skinning/gpu/`, `impl/physics/gpu/`). The neutral `nwb_shader_bytecode` target owns `core/graphics/spirv_entry_point.h` and `.cpp` and declares a public `nwb_common` dependency, alongside the standard internal target defaults. Shader asset runtime/cook targets use it for admission, and `nwb_graphics_backend` uses the same parser for module validation. Payload encoding, concrete types and codecs remain in `impl/assets_shader`; provider-specific headers remain behind graphics selection.

## Shader Archive

The pipeline emits a shader archive index. At runtime, the loader reads archive records and installs a shader path resolver callback in `ProjectRuntimeContext`.

Renderer systems resolve shader assets by:

- shader name
- variant name
- stage name

The resolver returns a cooked virtual path, which is then loaded through `AssetManager` with the concrete shader type and its registered codec. `ShaderAssetLoader::Load<ComputeShader>(...)` and other typed calls derive the physical stage; `LoadForStage(...)` handles genuinely dynamic stage selection. An explicit archive role affects lookup without changing the concrete asset's physical stage. Known references use types such as `AssetRef<PixelShader>`; heterogeneous material stage storage uses `AssetRef<IShader>`. Shared storage and direct getters avoid extra allocation layers, bytecode copies, and per-frame virtual stage dispatch.

## Surface And BXDF Authoring

Material authoring splits surface description from lighting:

- `.surface` defines `NWB_MATERIAL_SURFACE_FUNCTION` (`NwbMeshSurface NWB_MATERIAL_SURFACE_FUNCTION(in NwbMeshSurfaceInputs inputs)`), the per-material hook that reads typed material data and returns base color, normal, render coverage, BXDF parameters, specular F0, perceptual roughness, optical absorption tint, and shader-side refraction values. The engine packs F0 and roughness into a dedicated G-buffer target for deferred lighting and reflection shading, and captures the same values for primary glass.
- `.bxdf` defines `NWB_DEFERRED_BXDF_FUNCTION(in NwbBxdfSurface surface, in i32x2u pixel)`, the lighting model for surfaces using that material.

Shader-side surface color, BXDF color, AVBOIT color, specular F0, perceptual roughness, shadow transmittance, caustic transmission, and GI albedo paths use half-precision values where the contract supports it. Color-bearing raster payloads, G-buffer base-color and packed-normal outputs, AVBOIT accumulation and deferred presentation output use `half4` (custom UI raster color stays `f32x4` — see `impl/ecs_ui/toolkit/gpu/paint_pipeline.adhd`); world positions and other geometry-sensitive interfaces remain float. Material `.bind` files can declare `half`, `half2`, `half3`, and `half4` fields. Generated shader accessors unpack those from the typed material storage. Hardware ray payloads may keep float lanes for packing stability, then narrow back to the shared half-precision hit contracts at the producer boundary. The same bounded-temporary rule extends across the engine shaders: meshlet cone-cull sine/cosine factors (`impl/ecs_render/mesh/gpu/culling.adhd`), the skinned meshlet-bounds cone-cutoff cosine accumulator (`impl/ecs_mesh/skinning/gpu/meshlet_bounds_cs.adhd`), the software-shadow punctual sine half-angle (`impl/ecs_render/shadow/gpu/shadow_ray_setup.adhd`), the surfel SH per-ray projection scale and the software-shadow coarse edge-threshold chain, the soft-shadow guided-regression B-spline weights and reproject-merge temporal factors, the reflection screen-trace confidence chain, the refraction IOR/cosine/Fresnel path (`impl/ecs_render/optics/gpu/dielectric.adhd`), the transparent-sampling settled-history gate, and combined-wavelet normalized visibility ratios all use half precision. They widen at float comparisons, accumulators, stores, or buffer/image boundaries. Positions, depths, normals, ray extents, history counts, buffer layouts, and image stores stay on float.

For materials that declare `surface`, the cook generates a `.adhd` G-buffer pixel shader from:

- the engine pixel-shader authoring header
- the material's generated `.bind` interface include
- the material's `.surface` hook

The generated pixel shader is compiled like any other shader entry. The material mesh stage is assigned to the shared engine mesh shader `impl/ecs_render/mesh/gpu/shared_ms/mesh`.

For deferred lighting, the cook resolves every material `bxdf`, assigns deterministic shading-model ids by unique BXDF source, and emits `deferred/generated/bxdf_dispatch.adhd`. The lighting shader includes that generated dispatch module and routes each pixel by the shading-model id packed into the G-buffer. A BXDF supplies project-owned BRDF and light-loop policy and returns linear radiance; scene exposure and display mapping happen once at final presentation. The engine deliberately provides no default BXDF, so an unknown id renders magenta.

The same `NwbBxdfSurface` contract is shared by deferred lighting, the transparent AVBOIT accumulate path, and ray-hit surface shading (`impl/ecs_render/raytrace/gpu/surface_lighting.adhd`). Opaque deferred lighting builds it from the G-buffer. AVBOIT accumulate builds it directly from the material's `.surface` hook before dispatching the material BXDF. Harnesses expose `NwbBxdfLightTransmittance`, `NwbBxdfCausticIrradiance`, `NwbSceneResolveLight`, and `NwbBxdfIndirectIrradiance` (`impl/ecs_render/scene/gpu/lighting.adhd`). AVBOIT and ray-hit harnesses pass a negative pixel sentinel (`i32x2u(-1, -1)`) to the BXDF dispatch so screen-space shadow visibility and caustic irradiance resolve to unshadowed/zero without binding screen-space targets.

The cook assigns a `surfaceDispatchId` by unique `.surface` source and emits `shadow/generated/surface_dispatch.adhd`. `NwbShadowDispatchSurface` returns the hit material's surface contract, including refraction IOR and absorption tint. Staged hardware transparent gather/evaluate/overflow-continuation and software GPU-BVH traversal use those optical values to integrate Fresnel transmission and Beer-Lambert absorption across geometric entry/exit crossings. The shared soft-shadow resolve combines their colored signal with opaque visibility. If the staged hardware path cannot run, software traversal supplies transparent transmittance. The hardware opaque fast pass accepts opaque blockers without reading the surface table. Opaque occluders also terminate standalone software traversal.

For transparent materials authored with `surface`, the cook also generates per-material AVBOIT occupancy, extinction, and accumulate pixel shaders from:

- the engine AVBOIT occupancy, extinction, and accumulate authoring headers
- the material's generated `.bind` interface include
- the material's `.surface` hook

The transparent draw binds these generated shaders so transparent alpha, extinction, and color come from the same surface and BXDF logic as the opaque path. Transparent or refractive materials require a project `surface` hook; explicit `shaders` are restricted to opaque, non-refractive materials. The cooked transparent material must contain all three AVBOIT pass references. Opaque materials must contain none. The cook, material serializer, and runtime loader reject a partial set.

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

`interface` names the material interface from a project-rooted `.bind` file. The cooked material stores the extensionless interface name.

`surface` names a project-rooted `.surface` hook. When `surface` is present and `shaders` is absent, the cook generates the material pixel shader and assigns the shared engine mesh shader.

`bxdf` names a project-rooted `.bxdf` lighting model. It is required at cook time and is baked into the material as a shading-model id.

`shaders` maps stages to project-rooted shader assets for explicit materials. A material declares exactly one of `surface` or `shaders`; explicit stages are permitted only when both `transparent` and `refractive` are zero.

`shader_variant` selects the cooked shader define combination.

`parameters` supplies block-scoped authored values for the typed material layout, including texture and sampler asset paths.

`transparent` selects the transparent renderer path.

`two_sided` affects material/raster behavior.

`refractive` is a material-level caster classification used by refractive shadow and caustic paths. It is separate from `transparent`; the material flag only classifies the object, while the `.surface` hook returns `refractionIor`, `shadowAbsorptionTint`, and `renderCoverage`.

`transparent`, `two_sided`, and `refractive` are required explicit `0`/`1` authoring fields. An opaque, single-sided, non-refractive material writes all three zero values. `asset.alpha` is not a material-metadata field. Author alpha as a typed material value and/or return it from the surface hook instead.

Material-authored policy assets use the `project/` virtual root: `interface` names a project-rooted `.bind` file, `surface` names a project-rooted `.surface`, `bxdf` names a project-rooted `.bxdf`, and explicit `shaders` entries name project-rooted shader assets. Shared engine shaders can still be assigned by cook logic; the generated material path, for example, assigns `impl/ecs_render/mesh/gpu/shared_ms/mesh` as the mesh stage.

## `.bind` Files

Material interfaces are described by `.bind` files. The parser normalizes declarations into:

- structs
- instances
- fields
- attributes
- string-only attribute arguments

The parser clears output state between parses, enforces unique symbols, and does not require an authored `material_bind asset;` declaration.

Typed block classes:

- `material_constant`
- `material_mutable`

Material constant blocks represent immutable material identity/default data. Material mutable blocks represent default values that `MaterialInstanceComponent` may override.

### Static Texture And Sampler References

The material-resource ABI permits `texture2d` and `sampler` fields only in a `material_constant` block. Resource fields are plain declarations with no attributes:

```text
[material_constant]
struct NwbSurfaceMaterial {
    texture2d base_color_map;
    sampler base_color_sampler;
};
NwbSurfaceMaterial surface;
```

The material assigns typed assets through the same block and field names in `asset.parameters`:

```nwb
asset.parameters = {
    "surface": {
        "base_color_map": "project/textures/pattern",
        "base_color_sampler": "engine/samplers/linear_clamp",
    },
};
```

Both values are virtual paths to typed assets. `texture2d` currently accepts a 2D `Texture`; `sampler` accepts a `Sampler`. Project and engine roots are both supported.

The cooker records the block/field identity, resource kind/source, asset-name hash, and four-byte constant-byte offset in the cooked material. In memory, each reference owns exactly one typed asset reference selected by its kind: `AssetRef<Texture>` for `texture2d` or `AssetRef<Sampler>` for `sampler`. Loading reconstructs that typed reference from the stable virtual-path identity; it never deserializes a `GpuDescriptorHandle`, because descriptor slots are device-lifetime values. Once the global heap is available, the renderer loads/caches the typed asset through `AssetManager`, resolves its heap slot, and patches a working copy of the constant typed bytes.

The patched slot words travel through the draw and trace typed-material uploads, so the same surface hook can sample them in normal rasterization, AVBOIT, CSG, transparent-shadow traversal, surfel GI, and caustics without a pipeline-local descriptor.

Generated Slang deliberately keeps opaque resource values out of the numeric block struct and loader. Instead it emits standalone `Texture2D<float4>` and `SamplerState` accessors that read the patched word and select the global sampled-image or sampler heap with non-uniform helpers.

Resource fields cannot appear in `material_mutable` and cannot be overridden by `MaterialInstanceComponent`. The texture runtime supports cube and volume assets, while the material `texture2d` field accepts only the 2D descriptor class.

The cook-time and runtime handoff for shaders, `.bind` files, and materials looks like this:

```mermaid
flowchart LR
    ShaderSource["Code-owned shader<br/>.adhd"]
    ShaderMeta["Shader list<br/>adhd_shaders.list"]
    BindSource["Interface declarations<br/>.bind"]
    SurfaceSource["Surface hook<br/>.surface"]
    BxdfSource["Deferred lighting model<br/>.bxdf"]
    MaterialMeta["Material metadata<br/>.nwb"]
    ShaderCook["Shader cook<br/>variants + SPIR-V"]
    BindCook["Bind cook<br/>typed layout + resource refs"]
    GeneratedPS["Generated material PS"]
    GeneratedOccupancyPS["Generated AVBOIT occupancy/extinction PS"]
    GeneratedAvboitPS["Generated AVBOIT accumulate PS"]
    BxdfDispatch["Generated BXDF dispatch"]
    ShadowDispatch["Generated surface dispatch"]
    MaterialCook["Material cook<br/>typed bytes + resource/shader refs"]
    Archive["Shader archive index"]
    MaterialAsset["Material asset"]
    Runtime["Runtime renderer"]
    Binding["Typed material heap words"]

    ShaderSource --> ShaderCook
    ShaderMeta --> ShaderCook --> Archive --> Runtime
    BindSource --> BindCook --> GeneratedPS --> ShaderCook
    SurfaceSource --> GeneratedPS
    BindCook --> GeneratedOccupancyPS --> ShaderCook
    SurfaceSource --> GeneratedOccupancyPS
    BindCook --> GeneratedAvboitPS --> ShaderCook
    SurfaceSource --> GeneratedAvboitPS
    BxdfSource --> BxdfDispatch
    SurfaceSource --> ShadowDispatch
    MaterialMeta --> MaterialCook
    BindCook --> MaterialCook
    GeneratedPS --> MaterialCook
    GeneratedAvboitPS --> MaterialCook
    BxdfDispatch --> ShaderCook
    ShadowDispatch --> ShaderCook
    MaterialCook --> MaterialAsset --> Runtime --> Binding
```

## Typed Layout

The material bind cooker builds:

- layout hash
- typed layout block table
- typed layout field table
- packed typed block bytes
- block lookup
- parameter lookup

Numeric field families include:

- `bool`, `bool2`, `bool3`, `bool4`
- `char`, `char2`, `char3`, `char4`
- `uchar`, `uchar2`, `uchar3`, `uchar4`
- `short`, `short2`, `short3`, `short4`
- `ushort`, `ushort2`, `ushort3`, `ushort4`
- `int`, `int2`, `int3`, `int4`
- `uint`, `uint2`, `uint3`, `uint4`
- `half`, `half2`, `half3`, `half4`
- `float`, `float2`, `float3`, `float4`

The static-resource slice adds `texture2d` and `sampler` as distinct material-constant field kinds, not numeric field families. Each occupies one initially-zero, four-byte slot word in the constant payload. Its cooked typed-asset reference determines how the renderer patches that word. Resource kind and placement participate in layout validation so a numeric `uint` cannot masquerade as a resource field.

Half fields are packed as 16-bit values. Typed blocks are padded to the material word size used by the renderer.

## Runtime Material Binding

Material and shader parameter binding is typed-only through generated typed `.bind` helpers over the global descriptor heap (resource set 0, storage-buffer table).

The renderer requires:

- generated typed `.bind` helpers
- `NWB_MATERIAL_TYPED_BINDING == 1` for shaders that include a generated material bind
- material or shader interface-name match
- stable authored instance identifiers

In the generated material path, the pixel shader reads typed material data through the `.surface` hook and carries the typed material bind. The shared mesh shader is generic and interface-free.

Generated typed accessors over the heap material-typed lane are the renderer's material-binding path.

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

`half4` mutable overrides are supported through the half-precision material value path and are packed into the same 16-bit typed layout as authored `half4` defaults.

Static `texture2d` and `sampler` fields are intentionally absent from this override path. Their resource identities are part of the cooked material contract rather than per-instance mutable data.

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
