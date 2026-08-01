# Texture Conversion

`tex_conv` is an offline authoring utility that converts one LDR image into a paired NWB texture payload and metadata file. It is a conversion tool, not a new generic typed runtime texture-asset or resource-cooker import path.

## Command Line

Build target `nwb_tex_conv` produces the `tex_conv` utility. From the directory containing an input image:

```sh
tex_conv foobar.png
```

This writes `foobar.nwb` and `foobar.tex` beside the input. Accepted inputs are PNG, JPEG/JFIF, TGA, and QOI; unsupported formats fail instead of silently selecting another decoder.

- `--output <path-or-name>` selects a different output base name (or `.nwb` filename).
- `--linear` treats and records the image as linear data instead of sRGB color.
- `--force` is required before either existing output file can be replaced.

## File Contract

The `.tex` sibling is deliberately headerless: it is a contiguous, mip-major stream of standard UASTC LDR 4x4 blocks, beginning at mip level 0 and ending at 1x1. Every block occupies 16 bytes; edge blocks use the encoder's normal clamped 4x4 representation.

The `.nwb` sibling is readable metascript metadata. It records the `uastc_ldr_4x4` format, color space, base resolution, 4x4/16-byte block layout, payload basename, and one record per mip with dimensions, block grid, byte offset, and byte size. Consumers must treat each mip's `offset_bytes` and `size_bytes` as authoritative when reading the raw payload.

For example, a 7x5 source produces 7x5, 3x2, and 1x1 mip records. Its payload stores 64 bytes at offset 0 for the base level, then 16 bytes for each remaining mip.

See [Asset Pipeline](Asset-Pipeline) for the separate authored-source, cook, and typed-runtime asset flow.
