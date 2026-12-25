# Shaders and materials

A shader is a program that runs on the GPU. A material picks the programs and values that give an object its appearance. Several objects can share one material.

## Change the color of the ground

Open Testbed's [ground material](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/materials/mat_white_opaque.nwb). In `asset.parameters`, find `surface` and change the `base_color` line. For a light blue surface, use this value.

```text
"base_color": "f16x4(0.25h, 0.5h, 1.0h, 1.0h)",
```

Keep the `runtime.color_tint` value white. Rebuild [Testbed](Testbed) and look at the ground. The [color helper](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/material_color.adhd) multiplies the base color by the tint. Lighting also affects the color you see.

## Follow the shader selectors

The ground material selects attributed declarations by nickname from the configured shader roots.

| Material field | What the file does |
| --- | --- |
| [`asset.surface_param = "surface"`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/surface.adhd) | `[surface_param("surface")]` defines the parameter blocks and field types. Names in `asset.parameters` must match these groups and fields. |
| [`asset.surface = "default"`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/surface_provider.adhd) | `[surface("default")]` uses `INwbMaterialSurfaceProvider` to compute surface properties such as color and the direction the surface faces. |
| [`asset.bxdf = "lambert"`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/lambert_bxdf.adhd) | `[bxdf("lambert")]` uses `INwbDeferredBxdf` to describe how light interacts with that surface. |

The cooker validates the block and field names and packs typed bytes. The renderer uploads immutable `[material_constant]` blocks and per-instance `[material_mutable]` blocks through the StorageBuffer heap. Generated `GpuLoadMaterial<T>` access uses the declared layout and offsets. Use a material instance to tint one object without changing the rest.

For a textured material, put the texture and sampler in the constant block. Give each a virtual path in `asset.parameters`. The [texture test material](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/assets/smoke/texture/materials/pattern.nwb) shows the complete layout. The renderer resolves those names to [GPU resource slots](Bindless-Descriptor-Heap).

### Follow one value into the shader

[`NwbSurfaceInterface`](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/surface.adhd) groups `surface` and `runtime`. The helper calls `GpuLoadMaterial<NwbSurfaceInterface>(material)`, loads both colors and multiplies them one channel at a time. It clamps the RGB result to the range from zero to one. The Testbed helper sets the fourth lane to zero.

For example, use a base color of `(0.25, 0.5, 1.0)` and a tint of `(1.0, 0.5, 0.25)`. Their product is `(0.25, 0.25, 0.25)`. If the surface looks blue, check that the right instance supplied the tint. Check the value before lighting, since a colored light can also change the result.

The surface provider passes that color and the normal to `NwbMakeMeshSurface`. The deferred shader later reads the surface and evaluates the light response. A change to the provider can affect every use of that surface. A change to the lighting function changes how the surface responds to the scene's lights.

### Add a texture

The [texture example](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/shaders/texture_smoke_provider.adhd) reads `inputs.uv0`. It samples `base_color_map` with `base_color_sampler` at level zero. It then multiplies the sampled color, the base color and the runtime tint.

1. Supply UV coordinates on the mesh. Check the image orientation on a simple plane.
2. Add the texture and sampler fields to the material block. Match their names in the `.nwb` parameter group.
3. Reference a [cooked texture](Texture-Conversion) and a sampler, such as `engine/samplers/linear_clamp`.
4. Read the fields through the same interface in the provider. Test with white base color and tint first. Then introduce the tint so you can tell whether the texture itself was correct.

## Choose how to draw the surface

Set `transparent`, `two_sided`, and `refractive` to `0` or `1`. Choose either `surface` or an explicit `shaders` map. Transparent and refractive materials must use `surface` so the cooker can generate the optical passes. An explicit map accepts the authored `mesh` and `ps` stages. The cooker can derive a compute fallback from the mesh source.

### Choose which glass effects you need

| Goal | What else to check |
| --- | --- |
| See two tinted layers | [Transparency](CSG-and-Transparency) needs surface coverage and light loss for each layer. |
| Bend the background | Use the [glass provider and refractive material](Refraction#make-a-glass-surface). Check the index of refraction and surface direction. |
| Show the room on the glass | Check the reflected light on the glass layer in [Reflections](Reflections). |
| Put a bright patch on the floor | [Caustics](Caustics) need a supported light, a closed volume with valid optical properties and a visible receiver. |
| Color the shadow | Check transmission along the path through the material in [Shadows](Shadows). |

## Build and check a GPU program

Register the `.adhd` source with `nwb_target_adhd_sources` on the target that owns it. The build discovers GPU entry points on participating targets unless they opt out with `NO_SHADERS`. The [asset builder](Asset-Pipeline) compiles the lowered code to SPIR-V through its in-process Slang library.

If a shader fails to load, check that its stage, entry point, and variant match the request. See the [shader guide](https://github.com/limztudio/NWBLot/blob/main/impl/assets_shader/README.md) for the stage names and build options.

### Find a missing shader

1. Check whether the owning target lists the source. The compiler writes shader lists in the build directory. Look in `adhd_shaders.list` for engine stages and `adhd_smoke_shaders.list` for smoke stages. CMake writes the shared include directories to `adhd_shader_includes.list`.
2. Follow the requested stage and variant into the cooked archive. Check all stages of a multi-stage pipeline. Cooked shaders contain the compiled material hook dispatch. Shader hot reload uses `shader_composition.manifest` to recompose those hooks.
3. Check the runtime folder and the volumes it opens. If you changed the interface, cook the material values and the shader together.
4. For a draw with the right shader and wrong data, inspect the [descriptor class and slot](Bindless-Descriptor-Heap#tell-a-handle-from-a-slot), field offset and material instance.
