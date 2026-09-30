# Build and Verification

NWBLot uses CMake with Ninja Multi-Config and LLVM/Clang. `CMakePresets.json` defines the supported build variants, and each target's `CMakeLists.txt` defines its sources and link dependencies.

## Supported targets

- Windows x64
- Windows ARM64
- Linux x64

All supported targets are 64-bit. The project configurations are `dbg`, `opt`, and `fin`.

## Required tools

Common tools:

- Git with Git LFS
- CMake 3.25 or newer
- Ninja
- LLVM/Clang, including `clang`, `clang++`, `llvm-ar`, and `llvm-ranlib`
- `lld-link` for Windows
- Python 3 for `python -m launcher` and builds with `NWB_BUILD_TESTS=ON`
- `slangc` when `NWB_BUILD_PIPELINE=ON`, which is the default
- A Vulkan loader and compatible Vulkan driver for runtime rendering

Run `git lfs pull` after checkout so the LFS-managed third-party runtime files are present.

### Tool discovery

The Windows and Linux toolchains find Ninja on `PATH`, through `NWB_NINJA`, or below `NWB_NINJA_ROOT`. The Windows toolchain can also use the Ninja installation supplied by Visual Studio.

LLVM tools are found on `PATH`, through `NWB_LLVM_ROOT` or `LLVM_ROOT`, and on Windows through supported Visual Studio or standalone LLVM installation paths.

The launcher resolves CMake in this order:

1. Its `--cmake` argument.
2. `CMAKE_COMMAND`.
3. `__cmake/tool-venv/` when that local environment exists.
4. `cmake` on `PATH`.

The asset pipeline resolves `slangc` through `NWB_SLANGC_EXECUTABLE`, `__cmake/slang`, `VULKAN_SDK`, or `PATH`. Missing `slangc` is fatal when `NWB_BUILD_PIPELINE=ON`.

### Windows

Install Visual Studio 2022 Build Tools or Visual Studio 2022 with:

- The Desktop development with C++ workload.
- The x86/x64 MSVC tools for x64 targets.
- The MSVC ARM64 tools for ARM64 targets.
- A Windows SDK that provides headers, libraries, `rc.exe`, and `mt.exe`.

CMake, Ninja, and LLVM may be installed separately or supplied through Visual Studio. The project invokes `clang` and `clang++`, uses `lld-link`, and targets the Windows/MSVC ABI, so the Microsoft C++ runtime and Windows SDK remain required.

The Vulkan SDK is optional because Vulkan headers and Volk are vendored. Installing it is useful for `slangc`, validation layers, and Vulkan diagnostic tools.

### Linux

In addition to the common tools, install development packages for:

- X11
- zlib
- libcurl
- oneTBB, including `tbb` and `tbbmalloc`

X11 is required even when the desktop session uses Wayland. The Wayland backend is enabled when `wayland-client`, `xkbcommon`, `wayland-scanner`, and the `xdg-shell` protocol file are available. Missing Wayland dependencies disable that backend without disabling X11. Set `-DNWB_ENABLE_WAYLAND=OFF` to skip Wayland discovery explicitly.

## Preset matrix

| Platform and domain | Configure preset | Build preset pattern | CTest preset pattern |
| --- | --- | --- | --- |
| Windows x64 full | `windows-clang-x64` | `windows-clang-<config>` | `windows-clang-<config>` |
| Windows x64 engine | `windows-clang-engine-x64` | `windows-clang-engine-<config>` | — |
| Windows x64 Testbed | `windows-clang-testbed-x64` | `windows-clang-testbed-<config>` | — |
| Windows ARM64 full | `windows-clang-arm64` | `windows-clang-arm64-<config>` | `windows-clang-arm64-<config>` |
| Windows ARM64 engine | `windows-clang-engine-arm64` | `windows-clang-engine-arm64-<config>` | — |
| Windows ARM64 Testbed | `windows-clang-testbed-arm64` | `windows-clang-testbed-arm64-<config>` | — |
| Linux x64 full | `linux-clang-x64` | `linux-clang-<config>` | `linux-clang-<config>` |
| Linux x64 engine | `linux-clang-engine-x64` | `linux-clang-engine-<config>` | — |
| Linux x64 Testbed | `linux-clang-testbed-x64` | `linux-clang-testbed-<config>` | — |

Use `dbg`, `opt`, or `fin` in place of `<config>`. Full presets enable both the Testbed and internal tests. Engine presets omit both. Testbed presets build the application without the internal test tree. Separate `*-namesym-*` configure and build presets support name-symbol capture.

## Quick verification

### Windows ARM64

```powershell
cmake --preset windows-clang-arm64
cmake --build --preset windows-clang-arm64-dbg
ctest --preset windows-clang-arm64-dbg
```

### Windows x64

```powershell
cmake --preset windows-clang-x64
cmake --build --preset windows-clang-dbg
ctest --preset windows-clang-dbg
```

### Linux x64

```bash
cmake --preset linux-clang-x64
cmake --build --preset linux-clang-dbg
ctest --preset linux-clang-dbg
```

## Linux Verification And Cook Convergence

The maintained Linux baseline uses the full `linux-clang-x64` configure preset and lowercase multi-config labels. Use the explicit CTest build tree command when recording a verification result:

```bash
cmake --preset linux-clang-x64
cmake --build --preset linux-clang-dbg
ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
```

If CMake or CTest is not on `PATH`, use the matching binaries under `__cmake/tool-venv/bin/`. The command above is equivalent to the debug test preset but records the configured build tree and configuration explicitly.

Cook convergence is a separate check. After a `dbg` full build, run the pipeline twice with independent output and cache roots over both asset roots. Prefer `--skip-build` with the already-built tool directory so the comparison does not start a nested CMake build:

```bash
python pipeline/launch.py --skip-build \
  --tool-directory __exec/linux/x64/full/dbg \
  --asset-root impl/assets \
  --asset-root CoolStuff/Testbed/assets \
  --output-directory /tmp/nwblot-cook-a/out \
  --cache-directory /tmp/nwblot-cook-a/cache \
  --configuration dbg
```

Repeat the command with independent `nwblot-cook-b` output and cache roots, then compare the two published output directories. Record the result in two stages: each pipeline invocation must first succeed; only then is a byte-level difference (for example, from `diff -qr`) a determinism failure. A failed cook and two successful but byte-different cooks are distinct outcomes.

The pipeline's `--asset-type` defaults to `graphics`. Empty `--asset-type` is accepted as graphics; other values are rejected. The old `resource_cooker` `--asset-type ""` "cook everything" selector is gone.

Build a focused target by appending `--target`:

```powershell
cmake --build --preset windows-clang-arm64-dbg --target testbed
cmake --build --preset windows-clang-engine-arm64-dbg --target nwb_pipeline
```

## Build configurations

| Configuration | Clang optimization | Debug information | Frame pointer |
| --- | --- | --- | --- |
| `dbg` | `-O0` | Enabled | Kept |
| `opt` | `-O2` | Enabled | Kept |
| `fin` | `-O3` | Enabled | Omitted |

## Build options and output layout

The main options default to:

- `NWB_BUILD_PIPELINE=ON`
- `NWB_BUILD_UTILITIES=ON`
- `NWB_BUILD_LOGSERVER=ON` on Windows and Linux
- `NWB_BUILD_LOADER=ON` on Windows and Linux
- `NWB_BUILD_TESTS=OFF` unless a full or explicit test configuration enables it

Configure trees are stored at:

```text
__cmake/build/<configure-preset>/
```

Runtime artifact roots are:

```text
engine:  __exec/<platform>/<arch>/<config>/
full:    __exec/<platform>/<arch>/full/<config>/
testbed: __exec/<platform>/<arch>/testbed/<config>/
namesym: __exec/<platform>/<arch>/namesym/<config>/
```

Internal asset caches use `__build_obj/c/<platform>/<arch>/<domain>/`. Test runtimes, captures, and other CTest artifacts live below the matching configure tree's `Testing/` directory.

## Launcher

The `launcher/` package (`python -m launcher`) configures when required, builds the selected executable, resolves its CMake artifact, and launches it from the correct working directory. On Windows it selects the native host architecture by default; use `--arch x64` or `--arch arm64` for an explicit target.

```powershell
python -m launcher testbed --config dbg
python -m launcher run testbed --config opt
python -m launcher pipeline --help
python -m launcher pipeline --config dbg --asset-root impl/assets CoolStuff/Testbed/assets --output-directory runtime/res
python -m launcher smoke --profiles
python -m launcher smoke gi-test --backend native
python -m launcher profiles
```

The root launcher discovers `pipeline/launch.py` as a normal runnable directory. Build and asset options share one argument list. The pipeline launcher configures when needed with `NWB_BUILD_PIPELINE=ON`, builds `nwb_pipeline`, and runs `dependeny_computer`, `asset_builder`, then `asset_gatherer`. Use `--skip-build` with `--tool-directory` to reuse already-built tools; `--dry-run` prints planned commands without writing artifacts. The three C++ binaries are `dependeny_computer`, `asset_builder`, and `asset_gatherer`.

Surfel-GI A/B captures use `python -m launcher renderer-baseline surfel-gi-complex` (closed 20-body skylight scene, `NWB_GI_SMOKE_COMPLEX_SCENE=1`, freeze frame 360; extend settling with `NWB_GI_SMOKE_MIN_SETTLE_SECONDS`, e.g. `100`, keeping the override and GPU-validation choice identical between reference and candidate runs; see `tests/ab/renderer_baseline/README.md`).

Use `--with-profile` to build and start `nwb_logserver` with the application. Use `--run-seconds <N>` for a bounded capture. `python -m launcher profiles` is the authoritative list of interactive and A/B workflows; hardware-specific A/B commands keep their reports under `.cozter/out/ab-results/`.

## Tests

CTest presets belong to full configure presets. A focused test run uses `-R`:

```powershell
cmake --build --preset windows-clang-arm64-dbg --target nwb_global_tests
ctest --preset windows-clang-arm64-dbg -R "^nwb_global_tests$"
ctest --preset windows-clang-arm64-dbg -R "^nwb_cpu_task_tests$"
ctest --preset windows-clang-arm64-dbg -R "^nwb_gpu_task_tests$"
```

The test tree is organized as:

- `tests/unit/`: deterministic subsystem and policy tests.
- `tests/integration/`: cross-module, asset, pipeline CLI, process, and tool tests.
- `tests/smoke/`: Vulkan, runtime, capture, and hardware validation.
- `tests/ab/`: manually launched performance and behavior comparisons.

Keep test sources focused on one domain within their suite. CPU and GPU task coverage lives under `tests/unit/task/cpu` (`nwb_cpu_task_tests`) and `tests/unit/task/gpu` (`nwb_gpu_task_tests`). Native graphics and renderer-ownership suites remain `tests/unit/graphics/` and the surviving `tests/unit/ecs_graphics/` domain suites (including `task_graph_descriptor_contract_tests.cpp`, `task_graph_effects_contract_tests.cpp`, `task_graph_geometry_contract_tests.cpp`, `task_graph_hybrid_fallback_contract_tests.cpp`, `task_graph_shadow_contract_tests.cpp`, `task_graph_smoke_contract_tests.cpp`, `task_graph_timing_contract_tests.cpp`, `light_space_capture_history_tests.cpp`, `light_space_capture_graph_tests.cpp`, `light_space_plan_tests.cpp`, `shadow_quality_settings_tests.cpp`, `caustic_quality_settings_tests.cpp`, `soft_shadow_wavelet_tests.cpp`, and `caustic_resolve_activity_tests.cpp`, plus `tests/unit/task/gpu/persistent_state_self_filter_tests.cpp` for accepted-state self-filtering); CTest executable and case names stay stable. Unit coverage was deliberately pruned to mandatory edge cases: the removed suites include the AVBOIT emulation/shared-output/async/lifecycle families, the CSG contract/gbuffer/resource families, caustics/surfel-GI graph suites, material/orchestration/presentation/queue-telemetry/resource-state/telemetry/topology/UI contract suites, `ray_tracing_shader_table_renderer_contract_tests.cpp`, `reflection_sampling_sequence_tests.cpp`, the allocator/scratch benchmarks, the scene/camera suites, and the telemetry churn suite. Smoke tests carry the behavioral coverage those unit suites used to duplicate.

Window-capture and hardware-dependent tests need a usable display and compatible Vulkan device. Tests that cannot exercise their required environment return the configured skip code instead of reporting hardware coverage. Capture files are written below `__cmake/build/<configure-preset>/Testing/smoke/<config>/`.

The renderer requires `VK_EXT_descriptor_buffer`. Vulkan smoke coverage may skip on devices that cannot satisfy the renderer's required feature set. Use debug GPU validation for Vulkan correctness checks and inspect the generated logs in addition to the process exit status.

Reflection and refraction coverage runs as capture smokes against the `nwb_reflection_smoke` and `nwb_refraction_smoke` fixtures: `nwb_reflection_capture_smoke` plus per-suite variants (`rough`, `temporal`, `optical`, `feedback`, `feedback-diagnostics-off`), `nwb_reflection_gpudbg_capture_smoke`, and `nwb_refraction_capture_smoke`/`nwb_refraction_gpudbg_capture_smoke`. Suites select route, budget, and filter cases explicitly, validate accepted-route diagnostics and actual framebuffer content, and skip on adapters without the required hardware ray queries. `tests/smoke/REFLECTION.md`, `tests/smoke/REFLECTION_PERFORMANCE.md`, `tests/smoke/REFLECTION_OPTICAL_EXPERIMENT.md`, `tests/smoke/RENDERER_OPTIMIZATION_STEPS.md`, and `docs/refraction.md` document their contracts. Kernel-level native proof (`nwb_reflection_kernel_tests`: authored depth/spatial kernels through the production cooker with native dispatch/readback against frozen references) was retired with the headless smoke-test surface at current `main`; `tests/smoke/RENDERER_OPTIMIZATION_STEPS.md` now says the native headless fixtures below its historical steps are retired while their captured results remain the decision evidence. Temporal-omission proof remains as `nwb_reflection_temporal_omission_smoke` plus `nwb_reflection_temporal_omission_analysis_unit`, optical-upload reuse proof remains as `nwb_ecs_graphics_tests` (`tests/unit/ecs_graphics/optical_scene_upload_tests.cpp`), and reusable frozen A/B timing remains as `renderer_ab_benchmark.py` with `tests/integration/renderer_ab_benchmark_tests.py`. The transparent CSG capture fixture uses its own unlit green center receiver with reflection/refraction off, per-pose (early/mid/late) oracle regions, and a green-receiver identity check; see `tests/RENDERER_VALIDATION.md` for the September 12 renderer error cleanup. The shadow/caustic/reflection/mesh/surfel native kernel suites that used to prove production shaders against frozen/native references with exact paired comparisons (shadow resolve scalar/RGB/combined stages, layered reconstruction, and guided-fit cases; caustic prepare/wavelet/upsample stages including the direct large-dilation variant; reflection depth/spatial/optical-trace kernels in half precision; mesh decode/cache/raster equivalence) were retired with the headless smoke-test surface at current `main` (tests/smoke/caustic_kernel/, tests/smoke/shadow_kernel/, tests/smoke/surfel_kernel/, tests/smoke/mesh_kernel/, tests/smoke/reflection_kernel/, tests/smoke/descriptor_buffer/, tests/smoke/raytrace/, tests/smoke/material_resources/, tests/smoke/runtime_bounds_kernel/, and tests/smoke/placed_resource_memory/ are gone from `tests/smoke/CMakeLists.txt`). What remains is source-contract coverage in `nwb_ecs_graphics_tests` (for example `soft_shadow_wavelet_tests.cpp`, `caustic_resolve_activity_tests.cpp`, `light_space_plan_tests.cpp`, `software_scene_refit_graph_tests.cpp`, and the `task_graph_*_contract_tests.cpp` domain suites), which asserts production source properties rather than native dispatch output. Stress qualification (`stress_timing_smoke.py`, `stress_timing_smoke_tests.py`, plus `stress_cpu_timing.py` / `stress_cpu_timing_tests.py` for CPU diagnostics) runs the twenty-body workload (ten glass plus ten opaque) at 1280x900 with five-second warmup and thirty-second accepted-presentation counting in both fixed view (yaw 0.6, fixed simulation delta) and rotating mode (`--animate`, wall-clock spinning); native mesh culling tests cover authored clip changes, and generated-geometry cache fixtures stay out of the culling test step. The qualified performance profile is recorded in `docs/stress_rendering_performance.md` (Snapdragon X2 Elite Extreme / Adreno X2-90): `>60` average accepted presentations per second on both routes — latest September 27 audit build 70.2965 FPS hardware RT (2,109 presentations / 30.0014887 s) and 62.4263 FPS RT-disabled (1,873 / 30.0033836 s) — with the explicit quality set: `FittedVolume` coverage, `Center1` blockers, `ReuseTwoFrames` capture cadence on software (`EveryFrame` on the hardware benchmark), `TemporalOne` transparent sampling after accepted history, quarter-resolution shadow receivers and surfel-GI gather, photon-grid divisors 2 (hardware) / 4 (software), and 96 SSR steps. The audit explicitly claims no whole-frame speedup from the CPU cleanup and no isolated benefit from the reverted caustic shared-geometry experiment; average FPS is not a per-frame 16.67 ms guarantee and does not qualify twenty independently deforming characters. `stress_timing_smoke.py --minimum-fps 60` enforces strictly-greater count/time FPS and retains full evidence on below-target runs; true no-RT runs must log both the pre-device disable decision and `RayQuery=0 RayTracingPipeline=0 RayTracingAccelStruct=0 AccelStructDescriptors=0 AccelStructLayout=0` (see `tests/smoke/software_raytracing.md`). Caustic quality has its own harness (`caustic_quality_smoke.py` / `caustic_quality_smoke_tests.py`).

## Testbed assets

Building `testbed` automatically builds `nwb_pipeline` and cooks assets from:

- `impl/assets`
- `CoolStuff/Testbed/assets`

Cooked files are published to the selected runtime root's `res` directory. Runtime graphics loads cooked assets; it does not compile authoring shaders directly.

## Name-symbol capture

The optional `nwb_namesym` target creates readable sidecars for optimized and final diagnostics. Build it from a normal full build tree:

```powershell
cmake --build --preset windows-clang-arm64-opt --target nwb_namesym
```

Use the matching x64 or Linux full build preset on those platforms. Python 3 is required. GUI capture workloads may skip without a display, while the headless pipeline cook capture remains available. Expected sidecars include `dependeny_computer.namesym`, `asset_builder.namesym`, `asset_gatherer.namesym`, and `testbed.namesym`.

## Adding source files

Register each new C or C++ file in the owning target's nearest `CMakeLists.txt` with `target_sources`, then reconfigure the matching preset. Visual Studio can open the repository root directly as a CMake project, but it is not a second source-list authority: do not add or maintain duplicate Visual Studio project source rules.

Before changing project code, read [`.helper/standard.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/standard.md) and the other applicable `.helper` guides. Use project wrappers from `global/` at engine boundaries; `BitCast` from [`global/bit.h`](https://github.com/limztudio/NWBLot/blob/main/global/bit.h) is the wrapper for `std::bit_cast`.

## Third-party packages

Packages are vendored as flat top-level directories under `3rd_parties/` and are wired through repository CMake without configure-time downloads. Every package records its version, source, update time, and integration notes in `nwb_update.txt`. Follow [Third-Party Packages](Third-Party-Packages) when changing a vendored dependency.
