# Texture Conversion

`tex_conv` is the offline authoring utility for NWBLot's typed `Texture` assets. It converts LDR and HDR images into a source `.nwb` metadata file plus a raw `.tex` UASTC sidecar; `asset_builder` then validates that pair and `asset_gatherer` publishes a cooked texture payload in the graphics volume.

## Commands

From the repository root, build the converter without starting it (`python3` on Linux):

```sh
python -m launcher tex-conv --build-only --config dbg
```

The utility owns `utilities/tex_conv/launch.py`. Its discovered shortcut selects the matching preset, configures when needed, and builds its dependencies; no manual CMake command is needed. The run examples pass `--working-directory .` before `--` so relative input and output paths resolve from the repository root.

Build target `nwb_tex_conv` produces `tex_conv`. Use the discovered `tex-conv` repository command; a single input creates a 2D texture:

```sh
python -m launcher tex-conv --working-directory . -- --help
python -m launcher tex-conv --working-directory . -- assets/textures/foobar.png
```

Cubemaps and volumes use explicitly ordered image lists:

```sh
python -m launcher tex-conv --working-directory . -- --cube posx.png negx.png posy.png negy.png posz.png negz.png --output sky
python -m launcher tex-conv --working-directory . -- --volume z0.png z1.png z2.png z3.png --output fog
```

`--cube` requires exactly six square faces in `+X, -X, +Y, -Y, +Z, -Z` order. `--volume` accepts one or more equal-sized images in ascending-Z order. All modes accept PNG, JPEG/JFIF, TGA, and QOI LDR images, plus OpenEXR (`.exr`) and Radiance (`.hdr`) HDR images. A conversion's primary images must all be LDR or all be HDR; mixed source classes fail rather than selecting a different texture type.

The default output is `<first-input-stem>.nwb` plus `<first-input-stem>.tex` beside the first input. `--output <path-or-name>` selects another pair. `--linear` marks LDR input as linear instead of sRGB; HDR input is always linear. `--force` is required before either existing output can be replaced.

`--alpha` selects an alpha source independently of RGB:

```sh
python -m launcher tex-conv --working-directory . -- rgb.png --alpha opacity.png
python -m launcher tex-conv --working-directory . -- rgb.exr --alpha black
python -m launcher tex-conv --working-directory . -- rgb.hdr --alpha white
```

An image mask uses its red channel normalized to `[0, 1]` and must match the source width and height. For cube and volume conversions, one explicitly supplied mask is applied to every face or slice. `white` and `black` select constant 1.0 and 0.0 alpha. Without `--alpha`, the converter preserves input alpha when present and otherwise uses opaque alpha.

## Source File Contract

The generated metadata declares `texture asset;`; `asset.format` selects the supported payload contract:

- LDR uses `asset.format = "uastc_ldr_4x4";`. Its normal UASTC RGBA blocks carry alpha.
- HDR uses `asset.format = "uastc_hdr_4x4";`. HDR is linear and records one alpha mode: `opaque`, `constant_unorm8`, or `uastc_ldr_4x4`.

Authors do not maintain metadata version or specification-revision fields. The cooker rejects unknown fields, including `version`, `schema_version`, `uastc_spec_revision`, `uastc_hdr_spec_revision`, and `alpha_uastc_spec_revision`. Internal cooked payload versions remain owned by the codec.

Both contracts record color space, dimensions, depth, texture kind (`2d`, `cube`, or `volume`), 4x4 blocks at 16 bytes each, clamp mip addressing, `mip_major_slice_major_blocks` layout, the sidecar basename, and every mip's dimensions, block grid, slice count, byte offset, and byte size.

The `.tex` sibling has no container header. LDR data is a contiguous UASTC LDR 4x4 block stream. HDR data is a contiguous UASTC HDR 4x4 RGB stream, directly valid ASTC HDR 4x4 data. HDR RGB values must be finite and within `[0, 65216]`, preserving radiance above 1.0. The current Basis HDR encoder is RGB-only: opaque HDR has no alpha stream, non-white constant alpha is recorded in metadata, and variable alpha is stored as a trailing, same-layout UASTC LDR mask stream. The mask encodes `(a, a, a, 255)` and the runtime reads its red channel.

Every UASTC block is 16 bytes and edge blocks use the encoder's normal clamped 4x4 representation. Mips are stored first; within a mip, planes are stored in slice order. A 2D mip has one plane, cube faces retain the command-line face order, and volume planes retain ascending-Z order. Volume mip chains reduce all three dimensions until they reach 1x1x1. When HDR has a variable alpha stream, it starts immediately after RGB and exactly mirrors RGB's mip and slice layout.

For example, a 7x5 LDR 2D source has 7x5, 3x2, and 1x1 mip records. Its payload stores 64 bytes at offset 0 for the base level, then 16 bytes for each remaining mip. The cooker checks every declared offset and size against the required complete mip chain and rejects a missing, malformed, relocated, or size-mismatched sidecar. For HDR masks it also verifies the trailing alpha range and its exact one-for-one correspondence with the RGB payload.

`tex_conv` writes that byte order directly to one temporary `.tex` sidecar: RGB first, followed by the optional alpha stream. This avoids a second concatenated payload allocation. Metadata is written to its own temporary file, and both outputs are finalized with cleanup on failure. Existing-output protection and the `--force` requirement are unchanged.

## Cook And Runtime

Place the generated pair below an asset root. The asset pipeline derives the virtual path from the metadata file, loads the same-directory sidecar, and serializes a typed `Texture` asset into the cooked graphics volume. Runtime consumers load it through `AssetManager`; they never parse the source `.nwb` or read the loose `.tex`.

At Vulkan device initialization, the backend probes each ASTC and BC candidate for 2D sampled-image and upload viability, then caches the usable support. `TextureAssetLoader` creates 2D, cube, and 3D images with global sampled-image heap entries and selects from that cache:

- LDR: ASTC 4x4, then BC7, then RGBA8, while preserving the asset's sRGB or linear color space.
- Opaque HDR: ASTC HDR 4x4, then BC6H, then `RGBA16_FLOAT`.
- HDR with constant or variable alpha: `RGBA16_FLOAT`, with the constant or decoded companion mask merged into its alpha channel.

If creating a selected compressed image still fails, the loader retries the next viable fallback. A material declares a plain `texture2d` field in its `material_constant` `.bind` block and supplies the cooked 2D asset's `project/` or `engine/` path through the corresponding block/field entry in `asset.parameters`. Cube and volume assets are supported by the loader but need a consumer with the corresponding bindless descriptor class.

The `nwb_tex_conv_uastc_mips` CTest covers generated metadata, LDR and Radiance/OpenEXR HDR sources, alpha modes, mips, cube/volume layout, overwrite protection, and color-space handling. `nwb_graphics_presentation_tests` also checks ASTC/BC mapping and family classification used by the compressed-format probe. The visible `nwb_texture_capture_smoke` then verifies a cooked texture asset through material binding and rendering.

See [Asset Pipeline](Asset-Pipeline), [Asset Types](Asset-Types), and [Shader and Material System](Shader-and-Material-System) for the wider cook, runtime, and material-binding contracts.
