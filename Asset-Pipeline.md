# Asset pipeline

Use the pipeline to prepare assets for a game or test. It follows the links between files, checks their contents, and packs the result into a volume the engine can open.

## Cook the Testbed assets

Run this from the repository root. Use `python3` on Linux.

```sh
python -m launcher pipeline --config dbg --filesystem volume --asset-root impl/assets CoolStuff/Testbed/assets --logic-root CoolStuff/Testbed/logics --subsystem-root impl/subsystems CoolStuff/Testbed/subsystems --shader-root impl/shaders CoolStuff/Testbed/shaders --output runtime/res
```

This example writes a separate copy to `runtime/res`. To build the app with assets in its own runtime folder, use [Testbed](Testbed).

The two roots give the cooker the files behind `engine/` and `project/`. With no explicit inputs, it starts from `project.nwb`. It follows `start_scene` to the scene, its subsystems, and the assets they use.

## Run a smaller cook

Keep both roots so the cooker can find references.

```sh
python -m launcher pipeline --config dbg --filesystem volume --asset-root impl/assets CoolStuff/Testbed/assets --logic-root CoolStuff/Testbed/logics --subsystem-root impl/subsystems CoolStuff/Testbed/subsystems --shader-root impl/shaders CoolStuff/Testbed/shaders --input CoolStuff/Testbed/assets/meshes/ground_plane.nwb --output runtime/ground-check/res
```

Use a separate output folder for this check. A small cook can leave out other assets the game needs.

## Inspect the dependency list

The dependency step starts with the files you ask for. It then follows their references until it has all the inputs it needs. Run this command from the repository root to keep a readable list.

```sh
python -m launcher run nwb_dependency_computer --config dbg --working-directory . -- --repo-root . --asset-root impl/assets CoolStuff/Testbed/assets --logic-root CoolStuff/Testbed/logics --subsystem-root impl/subsystems CoolStuff/Testbed/subsystems --shader-root impl/shaders CoolStuff/Testbed/shaders --output dependencies.list
```

Open `dependencies.list` as UTF-8 text. Each line names an input file. Find `project.nwb`, `scenes/main.nwb`, `entities/ground_plane.nwb` and `meshes/ground_plane.nwb`. Follow [the ground example](Asset-Flow) if one is missing.

- A project cook resolves one `project/project` asset of project type across the configured roots. It follows `start_scene` through the scene’s registered subsystem names and configured declarations, their `[subsystem_depends]` parents, `entities`, and reachable assets.
- Explicit inputs replace the starting set. The dependency step still follows their links. It keeps the requested order and appends discovered dependencies in sorted order.
- A texture's `.tex` file stays with its `.nwb` file. The texture cooker reads it directly. It does not need its own line.
- A root whose immediate parent is `impl` supplies `engine/` paths. Other roots supply `project/` paths. Multiple matching providers for the same virtual path and expected type fail instead of selecting one root by order. An unresolved, ambiguous, or wrong-type link fails before a new list is written.

## Keep the build files and pack them again

The launcher normally removes its temporary working folder when it finishes. Use `--build-directory` to keep the manifest and project files. The output directory for the game is separate.

```sh
python -m launcher pipeline --config dbg --filesystem volume --asset-root impl/assets CoolStuff/Testbed/assets --logic-root CoolStuff/Testbed/logics --subsystem-root impl/subsystems CoolStuff/Testbed/subsystems --shader-root impl/shaders CoolStuff/Testbed/shaders --build-directory runtime/testbed-built --output runtime/testbed-check/res
python -m launcher run nwb_asset_gatherer --config dbg --working-directory . -- --filesystem volume --input-list runtime/testbed-built/assets.list --configuration dbg --shader-composition-manifest runtime/testbed-built/shader_composition.manifest --output runtime/testbed-repack/res
```

The second command packs the files from the first command without reading the source again. Include `--shader-composition-manifest` when the builder emitted that file. Use it to isolate a packing failure. If you edited the source, run the first command again. Relative paths in `assets.list` start at the folder holding the list. Absolute paths can point into `__asset_cache`.

The builder writes a new manifest only after it finishes all the artifacts. A failed build may leave an older manifest in place. Check the command's exit status before packing by hand. If a directory contains `assets.list`, the gatherer uses the list. Without it, the gatherer scans the directory for `.nwba` files. That can pick up files left by an earlier cook.

## Find the step that failed

| Tool | What it does | What to check |
| --- | --- | --- |
| `dependency_computer` | Lists the selected files and everything they reference. | Check the roots, spelling, and type of each reference. Resolve any names that point to more than one asset. |
| `asset_builder` | Reads that list, builds meshes and materials, and compiles shaders. It writes `.nwba` files and a list called `assets.list`. | Check the first error. A texture needs a matching `.tex` file. A shader needs all its includes. |
| `asset_gatherer` | Checks the built files and publishes through the selected filesystem. The `volume` provider writes the segmented `graphics` volume. | Look for conflicting payloads at one virtual path. Check that the output folder is writable. |

The launcher builds the `nwb_pipeline` tools (including `slangc` when enabled) as needed. CMake also generates `adhd_shaders.list` for shaders that live with engine code. The builder reads that list alongside the asset inputs and passes any emitted `shader_composition.manifest` on to `asset_gatherer`.

## Choose a build option

| Option | When to use it |
| --- | --- |
| `--dry-run` | Print the planned commands without running the tools or writing a volume. This checks the plan. The source still needs a real cook. |
| `--skip-build` | Reuse tools that are already built. Use `--tool-directory` to supply their folder directly. |
| `--config dbg` | Select the game build configuration. With the `Ninja Multi-Config` presets and launcher, pipeline tools build and run as `fin` for `dbg`, `opt` and `fin` cooks. |
| `--configuration` | Override the asset configuration label. It follows `--config` when omitted. |
| `--asset-type graphics` | Select the supported output domain. The default is `graphics`. The builder rejects an empty value. |

For a small end-to-end check, [build the tests](Build-and-Verification) and run `ctest --preset windows-clang-arm64-dbg -R "^nwb_pipeline_cli_integration$" --output-on-failure` with the preset for your machine. The test cooks small samplers, packs independent outputs and checks that a failed cook leaves the published volume intact.

See the [launcher](https://github.com/limztudio/NWBLot/blob/main/pipeline/launch.py), [pipeline guide](https://github.com/limztudio/NWBLot/blob/main/pipeline/readme.md) and [integration checks](https://github.com/limztudio/NWBLot/blob/main/tests/integration/pipeline_cli_tests.py). For files left by a failed cook, see [Cooked volumes](Cooked-Volumes).
