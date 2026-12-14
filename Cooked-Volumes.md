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

## How the engine finds a model

1. The loader opens the `graphics` volume through [the filesystem](Filesystem).
2. The model system asks `AssetManager` for a model by its virtual path, such as `project/meshes/ground_plane/model`.
3. The filesystem finds the bytes for that path. The asset registry selects the code that can read a model.
4. The model system uses the result to create scene objects.

If the volume opens but an asset fails to load, check the path and type. A mesh and a model can come from the same source file. See [Asset flow](Asset-Flow).

## What happens when packing fails

`asset_gatherer` checks each file, writes a temporary volume, and finishes its index before it replaces the live segments. A failure during these checks leaves the live volume in place.

If replacement fails, the tool tries to restore the original segments. If it reports that recovery failed, keep the staging and backup folders. Treat the live folder as incomplete. Cook into an empty folder and verify that the app can load the scene there.

See the [volume writer](https://github.com/limztudio/NWBLot/tree/main/core/assets/volume), [publication code](https://github.com/limztudio/NWBLot/blob/main/core/filesystem/volume_staging.cpp), and [asset pipeline](Asset-Pipeline).
