# Build and run tests

Use the launcher from the repository root. It picks a CMake preset, sets up the build, and runs Ninja. To try the engine, start with Testbed. Build all targets when you need the full test suite.

## Install the tools

You need Git with Git LFS, CMake 3.25 or later, Ninja, and Python 3.10 or later.

Use Clang with the LLVM linker and archive tools. The C++ standard library must support C++23 `std::expected`. The default string obfuscation pass also needs host LLVM development files that exactly match your C and C++ Clang versions.

| Platform | What to install |
| --- | --- |
| Windows x64 | Windows 10 version 1709 or later, Visual Studio 2022 Build Tools with the C++ workload, and a Windows SDK |
| Windows ARM64 | The Windows tools above, including the ARM64 C++ tools |
| Linux x64 | X11 development packages. `NWB_ENABLE_WAYLAND` defaults to on; install the Wayland client, scanner, protocols, and xkbcommon development files for Wayland, or pass `-D NWB_ENABLE_WAYLAND=OFF` for an X11-only build. |

For graphics, install a [compatible Vulkan driver](Platform-and-GPU-Support). The [third-party packages](Third-Party-Packages) include the shader compiler and Vulkan headers. The Vulkan SDK is useful for validation.

## Run Testbed

On Windows, run these commands from the checkout.

```powershell
git lfs pull
python -m launcher testbed --config dbg
```

On Linux, use `python3`.

```sh
git lfs pull
python3 -m launcher testbed --config dbg
```

When the window opens, try the [camera controls](Testbed). Add `--build-only` to build without opening the window. Add `--dry-run` to print the commands without running them.

## Choose a build

| Name | Use it for |
| --- | --- |
| `dbg` | Stepping through project or engine code |
| `opt` | Checking optimized code with diagnostics |
| `fin` | Measuring performance with the final build |
| `tooldbg` | Debugging the pipeline and utility tools |

Use the lowercase names shown here. With the checked-in `Ninja Multi-Config` presets and repository launcher, pipeline tools and utilities build and run as `fin` in the first three configurations.

## Run the full test suite

Choose one row. Run both commands in that row. The launcher builds the tests. CTest runs them.

| Machine | Build | Test |
| --- | --- | --- |
| Windows x64 | `python -m launcher build all --arch x64 --config dbg` | `ctest --preset windows-clang-dbg --output-on-failure` |
| Windows ARM64 | `python -m launcher build all --arch arm64 --config dbg` | `ctest --preset windows-clang-arm64-dbg --output-on-failure` |
| Linux x64 | `python3 -m launcher build all --arch x64 --config dbg` | `ctest --preset linux-clang-dbg --output-on-failure` |

For Linux verification across the standard configurations, build each matching configuration and run the suites against the same preset tree.

```sh
ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
ctest --test-dir __cmake/build/linux-clang-x64 -C opt --output-on-failure
ctest --test-dir __cmake/build/linux-clang-x64 -C fin --output-on-failure
```

For a two-root asset smoke, follow [the Testbed pipeline example](Asset-Pipeline#cook-the-testbed-assets) and choose a fresh output directory for each configuration. The launcher runs `dependency_computer`, `asset_builder`, and `asset_gatherer` with the engine and Testbed roots in one cook.

## Run a smaller check

This example runs the metascript tests on Windows ARM64. For another target, use its architecture and matching CTest preset.

```powershell
python -m launcher build nwb_metascript_tests --arch arm64 --config dbg
ctest --preset windows-clang-arm64-dbg -R "^nwb_metascript_tests$" --output-on-failure
```

Use `ctest --list-presets` to see the available names. Use `-N` with a preset to list tests without running them. Window tests need a display. Check whether CTest marks a test as passed, failed, or skipped.

## Test software ray tracing

Use this set when you change the [BVH](BVH), transparent shadows, [caustics](Caustics) or a cut surface. It exercises the software path even on a GPU with hardware RT. These are window tests. Use a machine with a working display.

This example uses Windows x64. On Windows ARM64 use `--arch arm64` and `windows-clang-arm64-opt`. On Linux x64 use `python3` and `linux-clang-opt`.

```powershell
python -m launcher build nwb_transparent_multi_smoke nwb_transparent_csg_smoke nwb_caustic_sphere_smoke nwb_stress_test_smoke nwb_csg_shadow_smoke nwb_csg_caustic_smoke --arch x64 --config opt -D NWB_BUILD_TESTS=ON
ctest --preset windows-clang-opt -N -L software_raytracing
ctest --preset windows-clang-opt -L software_raytracing --output-on-failure
```

The first CTest command lists the matches. The second runs them. The label covers both [software scene tests](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/software_raytracing_smokes.cmake) and [CSG captures](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/csg_shadow_capture.cmake). Several tests share one program and change its scene or capture time.

- For glass, check the overlap case and the early and late views of the cut.
- For lighting, check the optical case and the shadows from both a point light and a directional light.
- For a resize failure, compare the frames on each side of the size change. Look for the [software traversal message](Ray-Tracing#compare-both-paths) and a successful presentation.

Use the [test matrix](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/software_raytracing.md) to match a failing test to its executable. Keep the capture, log and configuration together. A skipped test leaves that behavior unverified.

## If the build stops

- **LLVM package missing** — Check that Clang and LLVM have matching versions. Pass `-D LLVM_DIR=<path>` to the launcher if it cannot find the package. If you are building without string obfuscation, pass `-D NWB_OBFUSCATE_STRING_LITERALS=OFF`.
- **Missing asset** — Check Git LFS and the [asset build](Asset-Pipeline). Run the launcher again from the repository root.
- **Missing executable** — Check the target and configuration. Build files go under `__cmake/build/`. Full builds put programs under `__exec/<platform>/<arch>/full/<config>/`.

The [launcher guide](https://github.com/limztudio/NWBLot/blob/main/launcher/README.md) covers custom build folders and options. The [project README](https://github.com/limztudio/NWBLot/blob/main/readme.md) lists the full requirements.
