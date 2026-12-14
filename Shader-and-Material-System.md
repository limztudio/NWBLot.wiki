# Shaders and materials

A shader is a program that runs on the GPU. A material picks the programs and values that give an object its appearance. Several objects can share one material.

## Change the color of the ground

Open Testbed's [ground material](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/materials/mat_white_opaque.nwb). In `asset.parameters`, find `surface` and change the `base_color` line. For a light blue surface, use this value.

```text
"base_color": "f16x4(0.25h, 0.5h, 1.0h, 1.0h)",
```

Keep the `runtime.color_tint` value white. Rebuild [Testbed](Testbed) and look at the ground. The [color helper](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/shaders/material_color.adhd) multiplies the base color by the tint. Lighting also affects the color you see.

## Read the three shader files

The ground material points to three ADHD files.

| Material field | What the file does |
| --- | --- |
| [`asset.interface`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/shaders/surface.adhd) | Defines the groups of values the material can hold. Names in `asset.parameters` must match these groups and fields. |
| [`asset.surface`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/shaders/surface_provider.adhd) | Uses `INwbMaterialSurfaceProvider` to compute surface properties such as color and the direction the surface faces. |
| [`asset.bxdf`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/shaders/lambert_bxdf.adhd) | Uses `INwbDeferredBxdf` to describe how light interacts with that surface. |

The cooker packs each `[material_constant]` block into shared data. Values in a `[material_mutable]` block can vary by object. Use a material instance to tint one object without changing the rest.

For a textured material, put the texture and sampler in the constant block. Give each a virtual path in `asset.parameters`. The [texture test material](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/assets/smoke/texture/materials/pattern.nwb) shows the complete layout. The renderer resolves those names to [GPU resource slots](Bindless-Descriptor-Heap).

## Choose how to draw the surface

Set `transparent`, `two_sided`, and `refractive` to `0` or `1`. Use a surface provider for transparent or refractive objects. This lets the renderer use the same material when it draws layers and computes shadows. Only opaque materials without refraction can supply an explicit `shaders` map.

## Build and check a GPU program

Register the `.adhd` source with `nwb_target_adhd_sources` on the target that owns it. The compiler finds the GPU entry points. The [asset builder](Asset-Pipeline) uses Slang to compile them to SPIR-V, the code Vulkan reads.

If a shader fails to load, check that its stage, entry point, and variant match the request. See the [shader guide](https://github.com/limztudio/NWBLot/blob/main/impl/assets_shader/README.md) for the stage names and build options.
