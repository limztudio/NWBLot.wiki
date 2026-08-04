# Texture Conversion

`tex_conv` is the offline authoring utility for NWBLot's typed `Texture` assets. It converts LDR images into a source `.nwb` metadata file plus a raw `.tex` UASTC sidecar; `nwb_resource_cooker` then validates that pair and publishes a cooked texture payload in the graphics volume.

## Commands

Build target `nwb_tex_conv` produces `tex_conv`. Use the discovered `tex-conv` repository command; a single input creates a 2D texture:

```sh
python launcher.py tex-conv -- --help
python launcher.py tex-conv -- assets/textures/foobar.png
```

Cubemaps and volumes use explicitly ordered image lists:

```sh
python launcher.py tex-conv -- --cube posx.png negx.png posy.png negy.png posz.png negz.png --output sky
python launcher.py tex-conv -- --volume z0.png z1.png z2.png z3.png --output fog
```

`--cube` requires exactly six square faces in `+X, -X, +Y, -Y, +Z, -Z` order. `--volume` accepts one or more equal-sized images in ascending-Z order. All modes accept PNG, JPEG/JFIF, TGA, and QOI; unsupported inputs fail rather than selecting a different decoder.

The default output is `<first-input-stem>.nwb` plus `<first-input-stem>.tex` beside the first input. `--output <path-or-name>` selects another pair. `--linear` marks the source as linear instead of sRGB, and `--force` is required before either existing output can be replaced.

## Source File Contract

The generated metadata declares `texture asset;` and is a version-1 source contract. It records:

- `uastc_ldr_4x4` and its pinned UASTC specification revision
- color space, alpha flag, dimensions, depth, and texture kind: `2d`, `cube`, or `volume`
- 4x4 blocks at 16 bytes each, clamp mip addressing, and `mip_major_slice_major_blocks` layout
- the sidecar basename and every mip's dimensions, block grid, slice count, byte offset, and byte size

The `.tex` sibling has no container header. It is a contiguous UASTC LDR 4x4 block stream. Every block is 16 bytes and edge blocks use the encoder's normal clamped 4x4 representation. Mips are stored first; within a mip, planes are stored in slice order. A 2D mip has one plane, cube faces retain the command-line face order, and volume planes retain ascending-Z order. Volume mip chains reduce all three dimensions until they reach 1x1x1.

For example, a 7x5 2D source has 7x5, 3x2, and 1x1 mip records. Its payload stores 64 bytes at offset 0 for the base level, then 16 bytes for each remaining mip. The cooker checks every declared offset and size against the required complete mip chain and rejects a missing, malformed, relocated, or size-mismatched sidecar.

## Cook And Runtime

Place the generated pair below an asset root. The resource cooker derives the virtual path from the metadata file, loads the same-directory sidecar, and serializes a typed `Texture` asset into the cooked graphics volume. Runtime consumers load it through `AssetManager`; they never parse the source `.nwb` or read the loose `.tex`.

`TextureAssetLoader` creates 2D, cube, and 3D images with global sampled-image heap entries. On devices that support filtered ASTC 4x4 it transcodes UASTC blocks to ASTC; otherwise it decodes them to RGBA8. A material `texture2d` field can reference a cooked 2D asset with `[texture_asset("project/...")]`. Cube and volume assets are supported by the loader but need a consumer with the corresponding bindless descriptor class.

The `nwb_tex_conv_uastc_mips` CTest covers generated metadata, mips, cube/volume layout, overwrite protection, and color-space handling. The visible `nwb_texture_capture_smoke` then verifies a cooked texture asset through material binding and rendering.

See [Asset Pipeline](Asset-Pipeline), [Asset Types](Asset-Types), and [Shader and Material System](Shader-and-Material-System) for the wider cook, runtime, and material-binding contracts.
