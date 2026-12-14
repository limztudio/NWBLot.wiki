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

## Make a cube or a volume

For a cube, pass six square images in the order +X, −X, +Y, −Y, +Z, −Z. For a volume, pass equal-sized slices in order of increasing Z.

```sh
python -m launcher tex-conv --working-directory . -- --cube px.png nx.png py.png ny.png pz.png nz.png --output sky
python -m launcher tex-conv --working-directory . -- --volume z0.png z1.png z2.png --output fog
```

Use either standard images or HDR images for the whole set. A single mask applies to every face or slice.

## Use the texture

Place the pair under your asset root. A material can refer to the 2D example as `project/textures/brick`. A separate [sampler](https://github.com/limztudio/NWBLot/blob/main/impl/assets/samplers/linear_wrap.nwb) controls how the GPU reads between pixels.

The converter makes smaller copies called mip levels. The cooker checks that `.tex` contains every level. If it reports a size mismatch, regenerate the pair from the same image.

See the [converter options](https://github.com/limztudio/NWBLot/blob/main/utilities/tex_conv/README.md), [texture format](https://github.com/limztudio/NWBLot/blob/main/impl/assets_texture/README.md), and [material guide](Shader-and-Material-System).
