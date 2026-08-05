# Asset Pipeline

NWBLot separates authored source assets from runtime binary payloads. Authored files are parsed, validated, compiled, and packed by `nwb_resource_cooker`; runtime systems consume the cooked data through mounted volumes and typed asset codecs.

This page is the overview. Detailed asset contracts are split across:

- [Asset Types](Asset-Types)
- [Cooked Volumes](Cooked-Volumes)
- [Texture Conversion](Texture-Conversion)
- [Shader and Material System](Shader-and-Material-System)
- [Mesh Model and Skinning](Mesh-Model-and-Skinning)

## Authored Source Formats

Authored sources include:

- `.nwb`: metadata and data declarations parsed by metascript.
- `.tex`: raw UASTC texture sidecars paired with texture `.nwb` metadata.
- `.slang`: Slang shader source.
- `.slangi`: shared Slang include source.
- `.bind`: typed material interface declarations.
- `.surface`: material surface hook fragments.
- `.bxdf`: material lighting BXDF fragments.

The cook step is where shader-language compilation, metadata validation, typed material layout generation, and runtime payload construction happen. Runtime graphics consumes cooked shader bytecode and cooked asset records.

Source files live under asset roots. Shared engine assets live under `impl/assets`; project-specific authored assets live under project trees such as `CoolStuff/Testbed/assets` and `tests/smoke/assets`.

Cook entry points supply asset roots explicitly. Core asset-path helpers do not infer `impl/assets`; a full graphics cook that needs both shared engine assets and project assets passes both roots.

The final graphics volume cook stages its work through a pack manifest. Direct byte payloads, such as shader archive records and generated graphics metadata, remain in-memory manifest entries. Registry-backed typed assets are serialized into content-addressed `.nwbobj` files under the cook cache first, and the manifest stores the cached object path plus a payload identity made from payload size, payload hash, and cook-key hash. The volume writer revalidates that identity before pushing the bytes into the staged volume.

## Runtime Asset Loading

Runtime loading is typed:

- asset types derive from `TypedAsset<T>`
- asset codecs are registered by `AssetRegistry`
- `AssetManager` loads assets from an `IAssetBinarySource`
- the loader uses a mounted `VolumeSession` as its binary source
- cross-asset references use `AssetRef<T>`

This means runtime systems normally ask for typed assets by virtual path and type, not by parsing source files directly.

The most important invariant is direction of dependency:

```text
authored source -> cooker -> cooked volume -> typed runtime asset
```

Runtime systems should not compile shader source, parse material metadata, or inspect authored `.nwb` files directly.

At system level, that invariant passes through discovery, per-type cookers, staged volume publication, and typed codec loading:

```mermaid
flowchart TD
    Roots["Asset roots<br/>impl/assets<br/>CoolStuff/Testbed/assets<br/>tests/smoke/assets"]
    Discover["resource_cooker discovers assets"]
    TypeCookers["Registered cookers<br/>shader, material, texture, mesh, skeleton, model, CSG, volume"]
    Validate["Parse and validate<br/>metadata, dependencies, interfaces"]
    CompilePack["Compile and pack<br/>SPIR-V, typed material bytes, meshlets, model data"]
    Payloads["Per-type cooked payloads"]
    GraphicsVolume["graphics volume<br/>staged publish"]
    LoaderMount["loader mounts res/graphics"]
    BinarySource["VolumeAssetBinarySource"]
    AssetManager["AssetManager + AssetRegistry"]
    TypedAsset["Typed runtime asset"]

    Roots --> Discover --> TypeCookers --> Validate --> CompilePack --> Payloads --> GraphicsVolume
    GraphicsVolume --> LoaderMount --> BinarySource --> AssetManager --> TypedAsset
```

## Shader Assets

Shader assets are authored with `.nwb` metadata and Slang source. A shader asset records:

- stage, such as `mesh`, `ps`, `cs`, or ray tracing stages
- target profile, such as `spirv_1_5`
- entry point
- include roots

The cook step compiles Slang to SPIR-V bytecode and writes deterministic, versioned runtime shader payloads. Each payload preserves the authored entry-point spelling beside the bytecode; runtime `Shader` assets retain that entry point and bytecode, but never source strings, include roots, define combinations, or compiler state. The currently accepted target profiles are `spirv_1_5` and `spirv_1_5+spvrayquerykhr`; the latter is lowered to the base profile plus the explicit RayQuery capability.

The cooker captures compiler stdout/stderr per variant. A nonzero compiler result is a cook failure with its captured diagnostics, and warnings are enabled as errors, so emitted diagnostics also prevent publication. It asks Slang to preserve the exact entry-point name in SPIR-V; runtime pipeline creation uses the recorded name rather than assuming a normalized `main` entry point.

Before accepting a compiler result, the cooker clears stale output, reads the new binary, and rejects malformed output such as a non-word-aligned payload or missing SPIR-V magic. This makes a successful process exit insufficient on its own to publish a shader asset.

Shared CPU/GPU shader ABI constants live under `impl/assets/graphics` in macro-only headers usable by both C++ and Slang.

Shader bytecode validation is split by responsibility. The runtime `Shader` asset rejects an invalid payload header or version, an empty entry point, non-word-aligned bytecode, or a missing SPIR-V magic word before storing the decoded entry point and bytecode. The graphics backend validates the full SPIR-V word stream before creating a shader module by scanning bounded instructions and resolving that recorded entry point for the requested shader stage.

The material cook can also synthesize shader entries. Materials that declare `surface` get a generated G-buffer pixel shader in the cook cache; surface-authored transparent materials also get generated AVBOIT occupancy, extinction, and accumulate pixel shaders. Generated sources are prepared and compiled like other shader entries.

## Material Assets

Materials are typed and shader-driven. A material asset declares:

- `interface`
- `surface`
- `bxdf`
- `shaders`
- `shader_variant`
- `parameters`
- `transparent`
- `two_sided`
- `refractive`

The material interface comes from a `.bind` file. A `.bind` file declares typed blocks, fields, defaults, and block classes:

- `material_constant`: immutable material identity data.
- `material_mutable`: default values that can be overridden by a `MaterialInstanceComponent`.

The material-resource ABI accepts `texture2d` and `sampler` fields only in `material_constant` blocks. A `texture2d` field uses exactly one supported source: a built-in `[fixture(...)]` checker texture or a `[texture_asset("project/...")]` reference to a cooked 2D `Texture` asset. A sampler currently uses the built-in linear-clamp fixture. The cooker serializes field identity, kind, source kind, resource name, and constant-word offset; the renderer resolves a live global-heap slot later. Resource fields are not `parameters` and are not mutable overrides.

`bxdf` is required during cooking. Each unique `.bxdf` source receives a deterministic shading-model id, and the cook emits the deferred lighting dispatch module that routes pixels to the material-authored BXDF. There is no engine default BXDF.

Each unique `.surface` source also receives a deterministic shadow-transmittance id. The cook emits a shadow transmittance dispatch module that lets hardware RT and software GPU-BVH shadow paths evaluate a hit material's surface hook for RGB transmittance.

A material declares either `surface` or explicit `shaders`, not both. The normal generated path uses `surface`: the cook wraps the `.surface` hook with the engine pixel-shader authoring header and the material `.bind`, then points the material mesh stage at the shared engine mesh shader. If the material is transparent, the cook also wraps the same `.surface` hook with the AVBOIT occupancy, extinction, and accumulate authoring headers. Explicit `shaders` remains the direct stage-to-shader map.

The transparent AVBOIT shader set is an atomic material contract: a transparent material must carry all three occupancy, extinction, and accumulate pixel-shader references, while an opaque material must carry none. The material builder, serializer, and runtime loader all enforce that rule, so malformed cooked data cannot activate a partial transparent pass.

`refractive` classifies a material as a refractive caster for shadow and caustic work. It does not store refraction values in metadata; those values are produced by the `.surface` hook.

Material-authored policy paths are project-rooted: `interface`, `surface`, `bxdf`, and explicit stage `shaders` use the `project/` virtual root and are resolved against the supplied asset roots during graphics volume preparation. Generated engine shader pieces are assigned by the cook rather than authored through material metadata.

Typed material data is packed into deterministic block bytes. Static resource fields begin as zero slot words and are patched in a renderer-owned working copy after built-in fixtures or cooked texture assets are resolved into the global descriptor heap. Runtime rendering binds material typed storage through generated typed accessors at binding `6`; legacy string lookup/fallback material binding is not part of the current renderer path.

Material metadata fields are defined by `impl/assets_material/metadata.h`.

Material runtime payloads contain:

- shader variant string
- material interface name
- shading-model id
- shadow-transmittance model id
- typed layout hash
- typed layout block table
- typed layout field table
- typed block bytes
- static material resource-reference records
- per-stage shader references
- AVBOIT occupancy, extinction, and accumulate pixel shader references when and only when `transparent` is set
- transparent flag
- two-sided flag
- refractive flag

## Texture Assets

A texture source is a `texture asset;` `.nwb` file paired with a same-directory raw UASTC `.tex` sidecar. The `impl/assets_texture` cooker accepts the version-1 `uastc_ldr_4x4` contract and the linear version-2 `uastc_hdr_4x4` contract. It validates the pinned 4x4 block layout, color space, complete contiguous mip chain, dimension, depth, slice counts, and exact sidecar byte count before serializing a typed `Texture` payload. HDR metadata also declares an opaque, constant, or separate UASTC LDR alpha mode; a separate mask must trail RGB and mirror its mip/slice layout exactly.

The current source contract supports `2d`, `cube`, and `volume` dimensions. Cube textures preserve six faces in `+X, -X, +Y, -Y, +Z, -Z` order; volume textures preserve ascending Z slices and reduce depth with each mip. See [Texture Conversion](Texture-Conversion) for authoring commands and the complete metadata contract.

At runtime, `TextureAssetLoader` loads the typed asset through `AssetManager`, creates the corresponding device image, and registers a global sampled-image heap slot. Cached Vulkan capability probing selects LDR ASTC 4x4, BC7, or RGBA8 in that order; opaque HDR uses ASTC HDR 4x4, BC6H, or `RGBA16_FLOAT`, while HDR alpha uses `RGBA16_FLOAT` with the alpha value or mask merged into the image. Material `texture2d` fields consume only 2D texture assets today; cube and volume assets remain available through the typed loader for consumers that use their matching bindless descriptor classes.

## Mesh Assets

Mesh assets contain geometry streams and meshlet data:

- positions
- normals
- tangents
- UVs
- colors
- meshlet descriptors
- meshlet bounds
- meshlet position reference deltas
- meshlet attribute reference deltas
- packed local vertex references
- packed primitive indices

The renderer is built around meshlet-style submission. Hardware mesh shader devices can use the mesh path directly; devices without mesh shader support use an internal compute-emulation rendering path derived from the mesh shader source.

Mesh cook code is split into meshlet build, bounds, candidates, scoring, stream reorder, reference encoding, and validation helpers. Runtime mesh payloads are validated again when loaded.

## Skeleton and Skin Assets

Skeleton assets contain:

- joints
- parent indices
- bind poses
- child ranges
- child indices
- joint-name lookup maps

Skin assets bind a mesh to a skeleton and store:

- four-weight/four-index influences
- inverse bind matrices

`impl/ecs_mesh/skinning` owns runtime skinned mesh cache resources and GPU skinning work.

## Model Assets

Model assets compose scene objects out of typed asset references. A model can contain:

- skeleton objects
- static mesh objects with material references
- skinned mesh objects with mesh, skin, material, and skeleton-object references

The model ECS system expands model assets into the runtime entities/components required by rendering and skinning.

## CSG Shape Cook Data

CSG shape metadata is cooked separately. Built-in runtime shapes include:

- plane
- box
- sphere
- capsule

Each registered shape type has a name, shader module include, parameter byte size, default parameter bytes, and a required CPU bounds callback (registration rejects a null callback). Its cooked/runtime GPU type id is derived deterministically from the canonical shape name rather than registration order; the cooker and registry reject any collision. At runtime the built-in shapes are registered under namespaced names `engine/csg/plane`, `engine/csg/box`, `engine/csg/sphere`, and `engine/csg/capsule`. CSG receiver and cutter ECS components connect those shapes to renderer work.

Built-in authored shape assets currently live under:

- `impl/assets/csg/plane`
- `impl/assets/csg/box`
- `impl/assets/csg/sphere`
- `impl/assets/csg/capsule`

CSG shape cooking can emit generated include files so renderer shaders can evaluate the same registered shape set consistently.

## Asset Cook Registration

The resource cooker builds an `AssetCookerRegistry` and registers auto-collected asset cookers. Cookers receive `AssetCookOptions`:

- repository root
- asset roots
- output directory
- cache directory
- configuration
- optional asset type filter
- cook services, including worker thread pool

Runtime uses a parallel registration concept for codecs: the loader builds an `AssetRegistry` and calls auto-collected codec registration before constructing the `AssetManager`.

Volume cooking also registers prepare steps. A prepare step can append a manifest-cooker callback after it has gathered metadata, generated shader/material/CSG entries, or otherwise prepared payloads. Registry object writing is bucket-parallel through the worker thread pool, then bucket manifests are merged while checking for duplicate virtual paths.

## Cook-Side Modules

Several modules support asset cooking:

- `impl/assets_shader` — compiles Slang to SPIR-V and records shader archive entries.
- `impl/assets_material` — validates project-rooted material metadata, builds typed `.bind` layouts, assigns BXDF shading-model and shadow-transmittance ids, and emits generated material pixel shader, AVBOIT occupancy/extinction/accumulate pixel shaders, deferred BXDF, and shadow transmittance sources. The implementation is split by bind parsing, typed layout building, material metadata parsing, generated shader source, and dispatch codegen so cook contracts are easier to audit independently.
- `impl/assets_texture` — validates and serializes UASTC texture metadata and sidecars; its runtime loader creates/caches global sampled-image resources.
- `impl/assets_mesh` — cooks mesh and `skin` payloads (there is no separate `assets_skin`).
- `impl/assets_skeleton`, `impl/assets_model` — cook skeleton and model payloads.
- `impl/assets_csg` — cooks `csg_shape` metadata and generated shape includes.
- `core/assets/bunch` — expands one authored `.nwb` bundle into several individual assets.
- `impl/assets_graphics` — shared graphics cook logic that aggregates shader, material, and CSG entries into the graphics volume metadata. This is the cook-logic module and is distinct from `impl/assets/graphics`, which holds the shared CPU/GPU ABI headers.
- `core/assets/volume` — shared cooker support for the final `graphics` volume. Registered prepare steps gather per-type payloads, while this module owns the pack manifest, content-addressed registry object cache, staged volume writer, and final publication.

The concrete `nwb_resource_cooker` command-line flags are listed in [Build and Verification](Build-and-Verification).

## Determinism Expectations

Cooked payloads are expected to be deterministic. Determinism work includes:

- stable virtual paths
- stable shader dependency checks through alias roots, including generated cook-cache sources
- deterministic typed material layout metadata
- deterministic typed block bytes
- deterministic material-generated shader, BXDF dispatch, and shadow transmittance dispatch source
- deterministic meshlet and skeleton payload serialization
- staged volume publication

Determinism is verified by the Linux convergence procedure rather than by an automated in-tree byte-diff test: the asset cook tests only assert that a cook succeeds. The convergence procedure runs isolated two-root cooks over `impl/assets` and `CoolStuff/Testbed/assets` and tracks two separate outcomes:

- whether the cook succeeds
- whether independent cook outputs are byte-identical

A cook can succeed while still producing non-identical bytes, so keeping these outcomes separate makes failures easier to diagnose.

The registry object cache keeps unchanged typed asset payloads at a stable object path across repeated cooks and writes a new object file only when the serialized payload identity changes. This reduces repeated volume-pack work, but the runtime contract is unchanged: the application still loads typed assets from the published cooked volume, not from the cook cache.
