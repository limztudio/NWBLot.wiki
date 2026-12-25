# Convert a texture

Use `tex-conv` to prepare images for the engine. It writes two files. The `.nwb` file describes the texture. The `.tex` file holds the compressed pixels. **Keep both files together with the same base name.**

## Convert a color image

Run this from the repository root. Use `python3` on Linux. Replace the example path with your own image.

```sh
python -m launcher tex-conv --working-directory . -- assets/textures/brick.png
```

This writes `brick.nwb` and `brick.tex` beside the image. Use `--output` to choose another base name. Use `--force` only when you want to replace an existing output.

The tool reads PNG, JPEG, JFIF, TGA, QOI, OpenEXR, and Radiance HDR files.

## Choose how to read the pixels

| Image | What to do |
| --- | --- |
| Ordinary color image | Use the default. The tool converts sRGB colors to linear light. |
| Data such as a roughness map | Add `--linear` if the stored numbers already represent linear values. |
| High dynamic range (HDR) image | The converter treats it as linear and keeps brightness values above 1. |
| Separate opacity mask | Add `--alpha mask.png`. The mask must match the image size. The red channel sets opacity. |

By default, the converter keeps the image's alpha channel. If the image has none, it uses full opacity. Use `--alpha white` for full opacity or `--alpha black` for zero opacity.

The converter decodes each pixel to four floating-point values. It converts ordinary RGB to linear light before making smaller images. It treats alpha as linear coverage throughout. For example, a stored sRGB value near 0.5 becomes about 0.214 in linear light. A roughness value of 0.5 should stay 0.5. This is why the two inputs need different options.

```sh
python -m launcher tex-conv --working-directory . -- assets/textures/roughness.png --linear
python -m launcher tex-conv --working-directory . -- assets/textures/leaf.png --alpha assets/textures/opacity.png
```

Standard RGB values must be finite and between 0 and 1. HDR values must be finite and between 0 and 65,216. The source alpha must be in the range 0 to 1 when used. A mask replaces the source alpha. Its red value must be finite and is clamped to that range.

## Make a cube or a volume

For a cube, pass six square images in the order +X, −X, +Y, −Y, +Z, −Z. For a volume, pass equal-sized slices in order of increasing Z.

```sh
python -m launcher tex-conv --working-directory . -- --cube px.png nx.png py.png ny.png pz.png nz.png --output sky
python -m launcher tex-conv --working-directory . -- --volume z0.png z1.png z2.png --output fog
```

Use either standard images or HDR images for the whole set. A single mask applies to every face or slice.

Cube faces filter separately. For a volume, the converter shrinks width, height and depth. With an odd number of slices, it weights each source slice by the amount it overlaps the output interval. This keeps the last slice in the average.

## Check the files

A 7 × 5 color image with varying alpha can produce this metadata.

```text
texture asset;
asset.format = "uastc_ldr_4x4";
asset.dimension = "2d";
asset.resolution = [7, 5];
asset.alpha_mode = "embedded_ldr";
```

The `.tex` file begins with the first compressed block. Every UASTC block stores a 4 × 4 area in 16 bytes. Edge blocks still take 16 bytes. To check one mip level, round the width and height up to whole blocks, then multiply by 16 and by the number of planes.

| Mip level | Image size | Blocks per plane | Bytes for this 2D image |
| ---: | --- | --- | ---: |
| 0 | 7 × 5 | 2 × 2 | 64 |
| 1 | 3 × 2 | 1 × 1 | 16 |
| 2 | 1 × 1 | 1 × 1 | 16 |

The example needs exactly **96 bytes**. The raw file has no header or offsets. Each level stores one plane for a 2D image, six for a cube or the current depth for a volume. The cooker derives the complete layout from the resolution. It rejects extra bytes as well as missing bytes.

### Where alpha goes

| Color format | Alpha content | Storage |
| --- | --- | --- |
| `uastc_ldr_4x4` | All opaque or varying | `opaque` or `embedded_ldr` in the primary stream. |
| `uastc_hdr_4x4` | All opaque | `opaque`, with no extra stream. |
| `uastc_hdr_4x4` | A single value below full opacity | `constant_unorm8` and `alpha_constant_unorm8` from 0 to 254 in the metadata. |
| `uastc_hdr_4x4` | Varying | `separate_uastc_ldr_4x4`. A second stream follows all the RGB levels. It repeats their layout and stores alpha in red. |

The converter chooses the mode after it builds and quantizes the mip levels. Only constant alpha uses the extra number in the metadata. An HDR image with a separate alpha stream needs twice the raw bytes of an opaque image of the same size.

## Use the texture

Place the pair under your asset root. A material can refer to the 2D example as `project/textures/brick`. A separate [sampler](https://github.com/limztudio/NWBLot/blob/main/impl/assets/samplers/linear_wrap.nwb) controls how the GPU reads between pixels.

The converter makes smaller copies called mip levels. The cooker checks that `.tex` contains every level. If it reports a size mismatch, regenerate the pair from the same image.

The cooker packs the validated bytes with a 44-byte runtime header and a 40-byte record for each mip. Runtime upload uses a format the device supports. Standard images can use linear ASTC, BC7 or RGBA8. Opaque HDR can use float ASTC, BC6H or RGBA16F. HDR with constant or variable alpha needs RGBA16F support.

## Diagnose a failed conversion

- **The image looks too dark.** Check whether the source was already linear. Check the material for a second conversion. Standard images keep eight bits per channel after conversion, which can lose detail in very dark colors.
- **The cooker rejects the metadata.** Keep the dimensions in `resolution`. Put `mip_filter` on the sampler. The texture reader rejects unknown fields.
- **The converter refuses to replace files.** Check both outputs. Either existing file requires `--force`. Existing work paths ending in `.tmp` or `.old` also block publication. If a restore failed, preserve the backups and regenerate both files under a new base name before comparing.
- **The texture works on one GPU only.** Check the color format, alpha mode and device support. An HDR alpha channel can change the required upload format.

After [building the tests](Build-and-Verification), run `ctest --preset windows-clang-arm64-dbg -R "^nwb_tex_conv_prepared_textures$" --output-on-failure` with the preset for your machine.

See the [converter options](https://github.com/limztudio/NWBLot/blob/main/utilities/tex_conv/README.md), [block and mip calculations](https://github.com/limztudio/NWBLot/blob/main/global/texture_payload.h), [texture format](https://github.com/limztudio/NWBLot/blob/main/impl/assets_texture/README.md) and [material guide](Shader-and-Material-System).
