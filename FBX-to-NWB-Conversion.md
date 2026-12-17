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

Names match without regard to case. An exact name wins. If no exact name matches, the importer collects all partial matches. Check the list again if you see a second copy of a part in the result. A single FBX mesh can appear under several scene nodes.

## Try the built-in wedge

The repository includes a small [wedge with a hard edge](https://github.com/limztudio/NWBLot/blob/main/tests/integration/fbx_to_nwb/assets/wedge_hard_edge.fbx). This example writes two versions in the current folder.

```sh
python -m launcher fbx-to-nwb --working-directory . -- tests/integration/fbx_to_nwb/assets/wedge_hard_edge.fbx --asset-type mesh --normal-mode regenerate --output wedge_flat.nwb --yes
python -m launcher fbx-to-nwb --working-directory . -- tests/integration/fbx_to_nwb/assets/wedge_hard_edge.fbx --asset-type mesh --normal-mode smooth --output wedge_smooth.nwb --yes
```

Compare the `normals` and `vertex_refs` lists. Flat shading gives each triangle its face normal. Smooth shading shares normals at equal positions. A corner can use the same position as its neighbor and still need a different normal or texture coordinate.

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

### Link the exported model

The choice of layout changes the path used by the entity.

| Layout for `assets/characters/hero.nwb` | Model reference | Where the mesh lives |
| --- | --- | --- |
| One bunch | `project/characters/hero/model` | The `mesh` declaration in the same file. |
| `--separate-assets` | `project/characters/hero` | `assets/characters/hero/mesh.nwb` |

For the separate character layout, the importer also writes `skeleton.nwb` and `skin.nwb` in the `hero` folder. The skin points to the mesh and skeleton. The model chooses a skin and a local skeleton object. Keep the files together when you copy the package.

The importer prefixes generated references with `--virtual-root`, which defaults to `project`. It uses the output path below the last `assets` directory, or the output stem when there is no such directory. Use `--virtual-root engine` for shared engine assets. If you move a separate package after export, check the paths stored in the model and skin before cooking.

`--separate-assets` requires `--asset-type bunch`. A model, bunch, skeleton or skin export cannot mix static and skinned meshes. An export of just the mesh can combine their geometry, but it leaves out the rig.

## Check the result

- **Size and direction.** One unit is one metre. X points right, Y up, and Z forward. Use `--scale` for size or `--preserve-space` to keep source axes and units.
- **Position.** The importer applies node transforms. Use `--local` if the model should keep local coordinates.
- **Shading.** `--normal-mode imported` uses the supplied normals when available. Choose `smooth` for shared normals or `regenerate` for flat faces.

| Symptom | What to inspect |
| --- | --- |
| A face disappears from the outside | Check the vertex order. `--flip-winding` swaps the second and third corners of every triangle. Use it when the whole selection is reversed. |
| Tiny triangles disappear | The importer splits polygons into triangles and drops degenerate ones. `--triangle-area-length-squared-epsilon` defaults to `1e-20`. Raising it discards more small triangles. |
| A normal map looks wrong | Check `uv0` and the tangent message. Imported normals can keep complete source tangents. Other cases rebuild tangents from the UVs. Missing or degenerate UVs give a fallback tangent frame. |
| A surface has the wrong tint | Vertex colors come from the source when available. `--ignore-colors --default-color 1,1,1,1` gives all vertices white. |
| Parts overlap at the origin | Check whether `--local` removed the placement supplied by the FBX nodes. |

## Clean up an existing mesh document

A `.nwb` input selects refresh mode. Write a copy first so you can compare the lists.

```sh
python -m launcher fbx-to-nwb --working-directory . -- wedge_flat.nwb --output wedge_checked.nwb --yes
```

Refresh checks every mesh declaration. It combines equal values and updates their vertex references. Signed zeros and magnitudes below `1e-8` share a single printed zero. It preserves the position and skin weight pairing. It leaves the influence text and unrelated parts of the file in place. Unsupported mesh fields cause an error. `--list-meshes` requires an FBX input.

After [building the tests](Build-and-Verification), run `ctest --preset windows-clang-arm64-dbg -R "^nwb_fbx_to_nwb_" --output-on-failure` with the preset for your machine. The cases cover normals, tangents, model packages and document refresh.

See [Mesh, model and skinning](Mesh-Model-and-Skinning), the [importer options](https://github.com/limztudio/NWBLot/blob/main/utilities/fbx_to_nwb/README.md), [package writer](https://github.com/limztudio/NWBLot/blob/main/utilities/fbx_to_nwb/asset_writer.adhd) and [refresh code](https://github.com/limztudio/NWBLot/blob/main/utilities/fbx_to_nwb/mesh_refresh.adhd).
