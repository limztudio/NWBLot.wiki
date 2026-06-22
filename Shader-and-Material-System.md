# Shader and Material System

NWBLot shader and material handling is cook-driven. Slang source, include metadata, shader variants, and material interface bindings are resolved during cooking. Runtime graphics consumes cooked SPIR-V bytecode and typed material payloads.

## Shader Source Layout

Authored shader files include:

- `.slang`: shader source
- `.slangi`: shared include source
- `.nwb`: shader or include metadata

Shared engine shader assets live under `impl/assets/graphics`, including:

- mesh runtime and binding headers
- deferred lighting/composite shaders
- AVBOIT shaders
- CSG interval shaders
- shadow ray tracing and software traversal shaders
- BVH build/sort shaders
- skinning compute shaders
- ImGui shaders
- shared CPU/GPU macro headers

## Shader Metadata

Shader metadata records:

- shader name
- stage
- archive stage (derived from `stage`, not authored separately)
- target profile
- entry point
- source path
- include roots
- explicit define value sets
- implicit defines
- whether mesh compute shadow emission is enabled

The cooker expands define combinations into shader variants and computes dependency/source checksums for cache and determinism.

## Shader Compilation

Shader compilation happens in cook targets under `NWB_COOK`. The shader cooker creates compiler requests containing:

- shader name
- stage
- target profile
- entry point
- variant name
- macro definitions
- include directories
- source path
- output path

The runtime `Shader` asset stores SPIR-V bytecode only. It does not own source strings, include roots, define combinations, or compiler state.

## Shader Archive

The cooker emits a shader archive index. At runtime, the loader reads archive records and installs a shader path resolver callback in `ProjectRuntimeContext`.

Renderer systems resolve shader assets by:

- shader name
- variant name
- stage name

The resolver returns a cooked virtual path, which is then loaded through `AssetManager`.

## Material Metadata

Material asset metadata supports these fields:

- `interface`
- `shaders`
- `shader_variant`
- `parameters`
- `transparent`
- `two_sided`

`interface` names the material interface from a `.bind` file.

`shaders` maps stages to shader assets.

`shader_variant` selects the cooked shader define combination.

`parameters` override defaults from the typed material layout.

`transparent` selects the transparent renderer path.

`two_sided` affects material/raster behavior.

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

The cook-time and runtime handoff for shaders, `.bind` files, and materials looks like this:

```mermaid
flowchart LR
    ShaderSource["Shader source<br/>.slang / .slangi"]
    ShaderMeta["Shader metadata<br/>.nwb"]
    BindSource["Interface declarations<br/>.bind"]
    MaterialMeta["Material metadata<br/>.nwb"]
    ShaderCook["Shader cook<br/>variants + SPIR-V"]
    BindCook["Bind cook<br/>typed layout"]
    MaterialCook["Material cook<br/>typed bytes + shader refs"]
    Archive["Shader archive index"]
    MaterialAsset["Material asset"]
    Runtime["Runtime renderer"]
    Binding["Typed binding 6"]

    ShaderSource --> ShaderCook
    ShaderMeta --> ShaderCook --> Archive --> Runtime
    BindSource --> BindCook --> MaterialCook
    MaterialMeta --> MaterialCook --> MaterialAsset --> Runtime --> Binding
```

## Typed Layout

The material bind cooker builds:

- layout hash
- typed layout block table
- typed layout field table
- packed typed block bytes
- block lookup
- parameter lookup

Supported field families include:

- `bool`, `bool2`, `bool3`, `bool4`
- `char`, `char2`, `char3`, `char4`
- `uchar`, `uchar2`, `uchar3`, `uchar4`
- `short`, `short2`, `short3`, `short4`
- `ushort`, `ushort2`, `ushort3`, `ushort4`
- `int`, `int2`, `int3`, `int4`
- `uint`, `uint2`, `uint3`, `uint4`
- `half`, `half2`, `half3`, `half4`
- `float`, `float2`, `float3`, `float4`

Half fields are packed as 16-bit values. Typed blocks are padded to the material word size used by the renderer.

## Runtime Material Binding

Material and shader parameter binding is typed-only at binding `6`.

The renderer requires:

- generated typed `.bind` helpers
- `NWB_MATERIAL_TYPED_BINDING == 1` for dependent mesh shaders
- material or shader interface-name match
- stable authored instance identifiers

Legacy binding `5` and string fallback material lookup are not part of the current renderer path.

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

The renderer prunes material instance mutable cache state during system update and gathers typed bytes for upload during material pass rendering.

## Renderer Use

The renderer consumes material data in several places:

- material pipeline creation
- shader variant selection
- material pass draw item gathering
- typed material byte upload
- opaque pass rendering
- CSG receiver surface/cap rendering
- transparent AVBOIT pass rendering

Materials expose the mesh and pixel stages for the ECS renderer. If the device lacks native mesh shader support, the renderer derives compute-emulation resources from the authored mesh shader path rather than requiring a different authored material.
