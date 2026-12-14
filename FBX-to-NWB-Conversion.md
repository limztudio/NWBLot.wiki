# Import an FBX model

Use `fbx-to-nwb` to turn a binary or text FBX file into assets the [pipeline](Asset-Pipeline) can cook. The launcher builds the tool as needed.

## Choose the mesh

Run these commands from the repository root. Use `python3` on Linux. Replace the example paths with your own files. The options after `--` go to the importer.

First, list the visible meshes.

```sh
python -m launcher fbx-to-nwb --working-directory . -- assets/models/crate.fbx --list-meshes
```

Then export the first mesh to a new file.

```sh
python -m launcher fbx-to-nwb --working-directory . -- assets/models/crate.fbx --mesh first --asset-type mesh --output assets/models/crate.nwb --yes
```

`--mesh` also accepts an index starting at zero, a node name, or a mesh name. A partial name can match several meshes. The importer combines all selected meshes. If you omit `--mesh`, it selects all visible meshes. Add `--include-hidden` to include hidden ones.

`--yes` accepts the default options without prompting. To replace an existing output in a script, you must also pass `--force`.

## Choose the output

| `--asset-type` | What you get |
| --- | --- |
| `bunch` | The default. One file holds the model, mesh, and any skin and skeleton. |
| `mesh` | Geometry only. |
| `model` | A model that refers to assets you supply. |
| `skeleton` | Joints and starting poses from a skinned source. |
| `skin` | Weights and links to a mesh and skeleton you supply. |

For a character, select skinned meshes together. Export static parts separately. To put the model and its parts in separate files, use `bunch` with `--separate-assets`.

```sh
python -m launcher fbx-to-nwb --working-directory . -- assets/characters/hero.fbx --asset-type bunch --separate-assets --yes
```

The model goes in `assets/characters/hero.nwb`. Its parts go in `assets/characters/hero/`. Choose an output below your asset root so the generated references match the project.

## Check the result

- **Size and direction.** One unit is one metre. X points right, Y up, and Z forward. Use `--scale` for size or `--preserve-space` to keep source axes and units.
- **Position.** The importer applies node transforms. Use `--local` if the model should keep local coordinates.
- **Shading.** `--normal-mode imported` uses the supplied normals when available. Choose `smooth` for shared normals or `regenerate` for flat faces.

See [Mesh, model, and skinning](Mesh-Model-and-Skinning) for the output fields. The [importer guide](https://github.com/limztudio/NWBLot/blob/main/utilities/fbx_to_nwb/README.md) covers every option and how to refresh a mesh from `.nwb`.
