# Asset Pipeline

NWBLot separates authored source assets from runtime binary payloads. Authored files are parsed, validated, compiled, and packed by `nwb_resource_cooker`; runtime systems consume the cooked data through mounted volumes and typed asset codecs.

## Authored Source Formats

Authored sources include:

- `.nwb`: metadata and data declarations parsed by metascript.
- `.slang`: Slang shader source.
- `.slangi`: shared Slang include source.
- `.bind`: typed material interface declarations.

The cook step is where shader-language compilation, metadata validation, typed material layout generation, and runtime payload construction happen. Runtime graphics consumes cooked shader bytecode and cooked asset records.

## Runtime Asset Loading

Runtime loading is typed:

- asset types derive from `TypedAsset<T>`
- asset codecs are registered by `AssetRegistry`
- `AssetManager` loads assets from an `IAssetBinarySource`
- the loader uses a mounted `VolumeSession` as its binary source
- cross-asset references use `AssetRef<T>`

This means runtime systems normally ask for typed assets by virtual path and type, not by parsing source files directly.

## Shader Assets

Shader assets are authored with `.nwb` metadata and Slang source. A shader asset records:

- stage, such as `mesh`, `ps`, `cs`, or ray tracing stages
- target profile, such as `spirv_1_5`
- entry point
- include roots

The cook step compiles Slang to SPIR-V bytecode and writes deterministic runtime shader payloads. Runtime `Shader` assets load bytecode only.

Shared CPU/GPU shader ABI constants live under `impl/assets/graphics` in macro-only headers usable by both C++ and Slang.

## Material Assets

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

Material metadata fields are defined by `impl/assets_material/metadata.h`.

## Mesh Assets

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

Each shape type has a name, shader module include, parameter byte size, default parameter bytes, and optional CPU bounds callback. CSG receiver and cutter ECS components connect those shapes to renderer work.
