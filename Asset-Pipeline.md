# Asset pipeline

Use the pipeline to prepare assets for a game or test. It follows the links between files, checks their contents, and packs the result into a volume the engine can open.

## Cook the Testbed assets

Run this from the repository root. Use `python3` on Linux.

```sh
python -m launcher pipeline --config dbg --asset-root impl/assets CoolStuff/Testbed/assets --output runtime/res
```

This example writes a separate copy to `runtime/res`. To build the app with assets in its own runtime folder, use [Testbed](Testbed).

The two roots give the cooker the files behind `engine/` and `project/`. With no explicit inputs, it starts from `project.nwb`. It follows `start_scene` to the scene, its systems, and the assets they use.

## Run a smaller cook

For a single input, use Python 3.10 or later. Keep both roots so the cooker can find references.

```sh
python -m launcher pipeline --config dbg --asset-root impl/assets CoolStuff/Testbed/assets --input CoolStuff/Testbed/assets/meshes/ground_plane.nwb --output runtime/ground-check/res
```

Use a separate output folder for this check. A small cook can leave out other assets the game needs.

## Find the step that failed

| Tool | What it does | What to check |
| --- | --- | --- |
| `dependency_computer` | Lists the selected files and everything they reference. | Check the roots, spelling, and type of each reference. Resolve any names that point to more than one asset. |
| `asset_builder` | Reads that list, builds meshes and materials, and compiles shaders. It writes `.nwba` files and a list called `assets.list`. | Check the first error. A texture needs a matching `.tex` file. A shader needs all its includes. |
| `asset_gatherer` | Checks the built files and writes the `graphics` volume. | Two different assets cannot share the same type and virtual name. Check that the output folder is writable. |

The launcher builds the tools as needed. CMake also generates `adhd_shaders.list` for shaders that live with engine code. The builder reads that list alongside the asset inputs.

For separate tool commands and build options, see the [pipeline guide](https://github.com/limztudio/NWBLot/blob/main/pipeline/readme.md). For files left by a failed cook, see [Cooked volumes](Cooked-Volumes).
