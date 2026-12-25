# Cooked volumes

A volume groups many files under one name. NWBLot opens a volume called `graphics` in the app's `res` folder. It holds assets such as models, textures, materials, and compiled shaders.

**Ship the complete set of volume files together.** A volume can span several files called segments. Their names come from the volume name and segment number. You may see several files on disk even though the game opens one volume.

## Which files does the game need?

| File or folder | Who uses it |
| --- | --- |
| `.nwb`, `.tex`, `.adhd` | Authors and build tools work with these source files. |
| `__asset_cache/` | The build tools reuse finished work here, including `.nwba` files, `.nwbobj` objects, and shader code. |
| `assets.list` | The builder lists the files to pack. Some paths point into the shared cache. |
| `res/` | The loader opens the published volume here. |

Keep the build cache separate from the runtime folder. Copying a single `.nwba` file into `res` will not add it to the volume.

## Read the build output

A `.nwba` file can hold more than one asset. A mesh and a model declared in one file are a common example. The gatherer opens each file listed in `assets.list` and checks its contents before it packs the runtime bytes.

| Part of a `.nwba` file | What to check |
| --- | --- |
| 64-byte header | The first four bytes spell `NWBA`. The version is 2. The header carries flags, the entry count, an input fingerprint, the payload size and a checksum. |
| Source path | The builder records which input produced the file. |
| Asset entries | Each entry identifies a type and virtual path. The gatherer checks the payload range and checksum. |

A fingerprint answers whether the inputs match. A checksum helps catch a change to the stored bytes. The builder checks the source, the producer executable, paired files such as `.tex`, and external source files such as shader includes collected by registered hooks. A change to the pixel data or an included shader file can trigger a new cook even if the text in `.nwb` stays the same.

The cache filename for a standalone document uses the SHA-1 of its lowercase absolute path. The file can keep the same name after the contents change. When debugging a cache hit, check the build log and the manifest for the cook you just ran.

Identical duplicates at one virtual path can share one entry. The graphics merger can also combine compatible shader index records from separate builds. Different payloads with no valid merge cause a conflict. The error preserves the live volume during this check.

## Find the segments on disk

The physical filenames end in `.vol`. For segment zero, the filesystem hashes the exact text `graphics_0.vol` with 64-bit FNV and writes the hash in hexadecimal followed by `.vol`. The next name comes from `graphics_1.vol`. Sorting the filenames alphabetically does not put the segments in order.

The first segment holds the volume index.

| Part | Layout |
| --- | --- |
| Header | 48 bytes. An eight-byte marker contains `NWBVOL1` and a zero byte. Five 64-bit fields give segment size, reserved metadata size, file count, index size and the next free byte offset. |
| Index | Each entry uses 80 bytes. It holds a 64-byte path hash, an eight-byte offset and an eight-byte size. |
| File data | File offsets start after the reserved metadata. Reads can cross a segment boundary. |

For a volume with 100 files the index needs 8,000 bytes. The header adds another 48 bytes. The reserved metadata area can be larger than that sum. An index that extends beyond that area, a duplicate path hash or a file range beyond the volume can stop the mount.

## How the engine finds a model

1. The loader opens the `graphics` volume through [the filesystem](Filesystem).
2. The model system asks `AssetManager` for a model by its virtual path, such as `project/meshes/ground_plane/model`.
3. The filesystem finds the bytes for that path. The asset registry selects the code that can read a model.
4. The model system uses the result to create scene objects.

If the volume opens but an asset fails to load, check the path and type. A mesh and a model can come from the same source file. See [Asset flow](Asset-Flow).

## Locate a missing asset

1. **Check the build result.** Confirm the most recent cook succeeded. The old volume can still open after a failed build.
2. **Check the runtime folder.** Run `Get-ChildItem -LiteralPath runtime/res -Filter *.vol` in PowerShell (or `ls runtime/res/*.vol` on Linux) for the [pipeline example](Asset-Pipeline). Use the actual app's resource folder when checking a game build.
3. **Check the set of segments.** Compare the names and sizes with the same build's published output. Replace incomplete sets together. Renaming one file breaks the lookup.
4. **Check the virtual path.** If the volume opens, trace the source document through the dependency list. For a bunch, include the exported child name and request its [asset type](Asset-Types).
5. **Separate cooking from packing.** If the current `assets.list` and all its inputs are present, gather them into a fresh folder. If that fails on a checksum, rebuild the source that produced the damaged file.

## What happens when packing fails

`asset_gatherer` checks each file, writes a temporary volume, and finishes its index before it replaces the live segments. A failure during these checks leaves the live volume in place.

If segment replacement fails, the tool tries to restore the originals. If it reports that recovery failed, keep the staging and backup folders and treat the live folder as incomplete. The optional shader composition manifest is copied after segment publication. An error copying it can leave the new volume in place. Check the gatherer’s exit status and both outputs before using the package.

See the [built asset header](https://github.com/limztudio/NWBLot/blob/main/core/assets/built_asset_format.h), [segment names](https://github.com/limztudio/NWBLot/blob/main/impl/fs_volume/volume_naming.adhd), [index checks](https://github.com/limztudio/NWBLot/blob/main/impl/fs_volume/volume_metadata.adhd) and [publication code](https://github.com/limztudio/NWBLot/blob/main/impl/fs_volume/volume_staging.adhd). The [pipeline test](https://github.com/limztudio/NWBLot/blob/main/tests/integration/pipeline_cli_tests.py) shows how to inspect a small single-segment volume.
