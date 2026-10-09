# Build and Verification

Build projects and targets from the repository root with `python -m launcher` (`python3` on Linux). The launcher selects the matching preset, configures when needed, and builds the requested targets and their dependencies. Users do not need to run CMake commands themselves.

Real native launches require an executable artifact in the selected CMake build and configuration's File API reply, unless `--executable` supplies an explicit path. Missing metadata or artifacts fail before launch; dry runs retain executable naming previews. The pipeline likewise accepts explicit tool paths or `--tool-directory`.

The build uses CMake with Ninja Multi-Config and LLVM/Clang internally. `CMakePresets.json` defines the supported build variants, and each target's `CMakeLists.txt` defines its sources and link dependencies.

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
- LLVM/Clang, including `clang`, `clang++`, `llvm-ar`, and `llvm-ranlib`, with C++23-or-newer standard-library `std::expected` support
- `lld-link` for Windows
- Python 3.8 or newer for `python -m launcher` and the string-literal compiler pipeline
- The compiler host's LLVM C API shared library matching both C and C++ Clang exactly
- `slangc` when `NWB_BUILD_PIPELINE=ON`, which is the default
- A Vulkan loader and compatible Vulkan driver for runtime rendering

Configuration selects a supported latest/C++23 frontend flag and compiles a real `std::expected` success/error probe. Both compiler mode and target standard library must provide `__cpp_lib_expected >= 202202L`; accepting a flag alone does not qualify a toolchain. `global/expected.h` enforces the same requirement, and `global/compile.h` explicitly rejects non-Clang compilers. CMake owns real compiler/frontend detection; headers query Clang attributes/builtins and use current SIMD implementations directly, without compiler-ID/frontend adapter macros or older-compiler emulations. The C++23 filesystem `Path` API always supports `char8_t` input, and `genericU8String()` returns `std::u8string`.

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

Windows hosts require Windows 10 version 1709 or newer. The launcher requires [IsWow64Process2](https://learn.microsoft.com/en-us/windows/win32/api/wow64apiset/nf-wow64apiset-iswow64process2) for native architecture discovery; frame creation uses current Per-Monitor v2 DPI APIs, including [SetProcessDpiAwarenessContext](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setprocessdpiawarenesscontext).

Install Visual Studio 2022 Build Tools or Visual Studio 2022 with:

- The Desktop development with C++ workload.
- The x86/x64 MSVC tools for x64 targets.
- The MSVC ARM64 tools for ARM64 targets.
- A Windows SDK that provides headers, libraries, `rc.exe`, and `mt.exe`.

CMake, Ninja, and LLVM may be installed separately or supplied through Visual Studio. The presets invoke `clang` and `clang++`, use `lld-link`, and target the Windows/MSVC ABI, so the Microsoft C++ runtime and Windows SDK remain required. First-party compilation requires a Clang-based compiler; GNU-style Clang/AppleClang and clang-cl frontend handling remain current. Native `cl.exe` compilation is unsupported.

The Vulkan SDK is optional because Vulkan headers and Volk are vendored. Installing it is useful for `slangc`, validation layers, and Vulkan diagnostic tools.

### Linux

In addition to the common tools, install development packages for:

- X11
- zlib
- libcurl
- oneTBB, including `tbb` and `tbbmalloc`

X11 is required even when the desktop session uses Wayland. The Wayland backend is enabled when `wayland-client`, `xkbcommon`, `wayland-scanner`, and the `xdg-shell` protocol file are available. Missing Wayland dependencies disable that backend without disabling X11. Pass `-D NWB_ENABLE_WAYLAND=OFF` to a launcher build command to skip Wayland discovery explicitly.

## Preset matrix

The launcher selects these presets from the host platform, `--arch`, `--domain`, and `--config`. The matrix documents the underlying build trees and the matching CTest presets; users can choose normal builds through launcher options.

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

The build commands configure automatically and stop after building. CTest remains the separate test execution tool; the launcher has no CTest subcommand.

### Windows ARM64

```powershell
python -m launcher build all --arch arm64 --config dbg
ctest --preset windows-clang-arm64-dbg
```

### Windows x64

```powershell
python -m launcher build all --arch x64 --config dbg
ctest --preset windows-clang-dbg
```

### Linux x64

```bash
python3 -m launcher build all --arch x64 --config dbg
ctest --preset linux-clang-dbg
```

## Linux Verification And Cook Convergence

The maintained Linux baseline uses the full `linux-clang-x64` configure preset and lowercase multi-config labels. Use the explicit CTest build tree command when recording a verification result:

```bash
python3 -m launcher build all --arch x64 --config dbg
ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
```

The launcher finds CMake through the discovery rules above. If CTest is not on `PATH`, use `__cmake/tool-venv/bin/ctest` when that local environment exists. The explicit CTest command is equivalent to the debug test preset but records the configured build tree and configuration explicitly.

Cook convergence is a separate check. After a `dbg` full build, run the pipeline twice with independent output and cache roots over both asset roots. Prefer `--skip-build` with the already-built tool directory so the comparison does not start a nested CMake build:

```bash
python3 -m launcher pipeline --skip-build \
  --tool-directory __exec/linux/x64/full/dbg \
  --asset-root impl/assets \
  --asset-root CoolStuff/Testbed/assets \
  --output-directory /tmp/nwblot-cook-a/out \
  --cache-directory /tmp/nwblot-cook-a/cache \
  --configuration dbg
```

Repeat the command with independent `nwblot-cook-b` output and cache roots, then compare the two published output directories. Record the result in two stages: each pipeline invocation must first succeed; only then is a byte-level difference (for example, from `diff -qr`) a determinism failure. A failed cook and two successful but byte-different cooks are distinct outcomes.

The pipeline's `--asset-type` defaults to `graphics` when omitted. Explicitly empty and unsupported values are rejected, including malformed internal build requests.

Build focused targets through the launcher. Use a native project shortcut with `--build-only`, or the generic `build` command for executable, library, and aggregate targets:

```powershell
python -m launcher testbed --build-only --arch arm64 --config dbg
python -m launcher build nwb_pipeline --arch arm64 --domain engine --config dbg
python -m launcher build nwb_global_tests nwb_cpu_task_tests nwb_gpu_task_tests --arch arm64 --config dbg
```

## Build configurations

| Configuration | Configuration macro | Clang optimization | Debug information | Frame pointer |
| --- | --- | --- | --- | --- |
| `dbg` | `NWB_DEBUG` | `-O0` | Enabled | Kept |
| `opt` | `NWB_OPTIMIZE` | `-O2` | Enabled | Kept |
| `fin` | `NWB_FINAL` | `-O3` | Enabled | Omitted |

CMake emits these canonical configuration macros directly, without intermediate aliases. First-party headers do not infer NWB modes from `DEBUG`, `_DEBUG`, `NDEBUG`, or `_NDEBUG`. Required compiler/runtime uses of those spellings remain toolchain contracts.

Configuration names are exactly lowercase `dbg`, `opt`, and `fin`. In a single-config tree, omitted or explicitly empty `CMAKE_BUILD_TYPE` defaults to `dbg`. Every other nonempty value fails configuration, including `Debug`, `Release`, unknown names, `OFF`, `0`, and case variants; a false-like CMake value is still explicit input. Multi-config trees expose the same canonical names. Imported third-party libraries retain mappings to their vendor `Debug`, `Release`, and related artifact configurations. Those mappings are current dependency integration and do not create alternate first-party configuration names.

### String-literal pooling and obfuscation

Clang's ordinary C/C++ literal pooling applies on every target; clang-cl also receives `/GF`. `NWB_OBFUSCATE_STRING_LITERALS=ON` is the default in all three configurations. The compiler launcher emits optimized LLVM bitcode, pools and encodes eligible surviving literal globals, and emits the requested object with its original code-generation level and without another LLVM optimization pipeline. One runtime object per executable or shared library decodes its records before application static initialization. Literal-backed `constexpr StringView` retains frontend compile-time evaluation and direct pointer/length access, with no per-access decode guard or heap string allocation.

Enabled builds require a Ninja or Makefiles generator, Python 3.8 or newer, and a loadable compiler-host LLVM C API library with exactly the same major, minor, and patch version as both Clang compilers. Configuration checks the library's required API exports and rejects missing libraries, version mismatches, unsupported generators, and competing compiler/linker launchers. Library discovery searches beside the compiler and in toolchain library directories; supply an explicit path if needed:

```powershell
python -m launcher build all --config opt -D "NWB_LLVM_C_LIBRARY=C:/Program Files/LLVM/bin/LLVM-C.dll"
```

Use `-D NWB_OBFUSCATE_STRING_LITERALS=OFF` for ordinary pooling without encoding. Both settings are cached; pass `-D NWB_OBFUSCATE_STRING_LITERALS=ON` to reenable the default. Unsupported transformed object modes, including LTO and multi-source object commands, fail explicitly, and failures preserve a prior successful object.

Equal eligible narrow, UTF-16, and UTF-32 records pool by bytes, character width, and alignment within each linked image. Encoding adds headers, alignment, writable storage, and one startup decode pass, so net memory savings depend on duplicate literal volume. Named arrays, address-significant or explicitly retained objects, optimized immediates, debug data, and name-symbol data are outside the transformation's coverage. Decoded text remains readable in memory. COFF, ELF, and Mach-O handling in the compiler pipeline does not add application-platform support beyond the target list above.

The focused `nwb_string_literal_compiler_tests` CTest exercises early static-constructor reads, escaping cross-translation-unit views, UTF-16/UTF-32 embedded NUL content, named-array identity, recursive response files, rejected modes/version mismatches, and failure recovery:

```powershell
python -m launcher build nwb_global_tests --arch arm64 --config opt
ctest --preset windows-clang-arm64-opt -R "^nwb_string_literal_compiler_tests$"
```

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

The root `launcher/` package is the common entry point for builds and runnable workflows. `build <targets...>` configures when required and builds one or more targets. Native project and utility shortcuts support `--build-only` to stop after building; without that flag, they resolve the executable artifact and launch it from the correct working directory. On Windows the launcher selects the native host architecture by default; use `--arch x64` or `--arch arm64` for an explicit target.

```powershell
python -m launcher build all --config opt
python -m launcher testbed --build-only --config dbg
python -m launcher testbed --config dbg
python -m launcher run testbed --config opt
python -m launcher pipeline --help
python -m launcher pipeline --config dbg --asset-root impl/assets CoolStuff/Testbed/assets --output-directory runtime/res
python -m launcher smoke --profiles
python -m launcher smoke gi-test --backend native
python -m launcher profiles
```

Each runnable project or utility owns its leaf `launch.py`; category launchers dispatch to those files, and the root launcher discovers their commands. The repository launcher itself is a split Python package (`launcher/`): immutable data models in `models.py`, repo discovery/routing in `discovery.py`, platform probing in `host.py`, CMake settings in `cmake_settings.py`, build orchestration in `build.py`, process lifecycle in `process.py`, profile sessions in `profile.py`, command dispatch in `dispatch.py`, CLI construction in `cli.py`, and shared literals in `constants.py`, re-exported through the `launcher/__init__.py` package root. `CoolStuff/Testbed/launch.py` owns `testbed`, `utilities/fbx_to_nwb/launch.py` owns `fbx-to-nwb`, `utilities/tex_conv/launch.py` owns `tex-conv`, `utilities/font_builder/launch.py` owns `font-builder`, and `utilities/ui_skin/launch.py` owns `ui-skin`. The UI skin generator is a Python authoring workflow, so use `python -m launcher ui-skin --help` for its generator options. Specialized pipeline, smoke, and A/B commands keep their own options rather than inheriting native `--build-only` behavior.

Common build controls are:

- `--config dbg`, `opt`, or `fin` selects the configuration.
- `--domain full`, `engine`, or `testbed` selects the build variant; the default is `full`.
- `--jobs 8` sets parallel build work.
- `--configure always` refreshes configuration; `--configure never` requires an existing configured tree.
- `-D KEY=VALUE` supplies a configuration setting and triggers configuration.
- `--dry-run` prints the plan without configuring, building, or starting applications.

A fresh custom build directory is configured automatically from the selected preset. Relative `--build-dir` paths resolve against the selected repository root (`--repo-root` may select another checkout):

```powershell
python -m launcher build testbed --config opt --build-dir "__cmake/build/custom project"
```

Build-only commands reject application arguments after `--` and contradictory `--skip-build` requests before making changes. Installed toolchain dependencies are still required. See the source-managed [launcher guide](https://github.com/limztudio/NWBLot/blob/main/launcher/README.md) for the complete build workflow.

The root launcher discovers `pipeline/launch.py` as a normal runnable directory. Build and asset options share one argument list. The pipeline launcher configures when needed with `NWB_BUILD_PIPELINE=ON`, builds `nwb_pipeline`, and runs `dependency_computer`, `asset_builder`, then `asset_gatherer`. Use `--skip-build` with `--tool-directory` to reuse already-built tools; `--dry-run` prints planned commands without writing artifacts. The three C++ binaries are `dependency_computer`, `asset_builder`, and `asset_gatherer`.

Surfel-GI A/B captures use `python -m launcher renderer-baseline surfel-gi-complex` (closed 20-body skylight scene, `NWB_GI_SMOKE_COMPLEX_SCENE=1`, freeze frame 360; extend settling with `NWB_GI_SMOKE_MIN_SETTLE_SECONDS`, e.g. `100`, keeping the override and GPU-validation choice identical between reference and candidate runs; see `tests/ab/renderer_baseline/README.md`).

Use `--with-profile` on a native project run to build and start `nwb_logserver` with the application. Combined with `--build-only`, it only prepares the profiling dependencies and starts neither the application nor the profiling server. Use `--run-seconds <N>` for a bounded capture. `python -m launcher profiles` is the authoritative list of interactive and A/B workflows; hardware-specific A/B commands keep their reports under `.cozter/out/ab-results/`.

## Tests

CTest presets belong to full configure presets. A focused test run uses `-R`:

```powershell
python -m launcher build nwb_global_tests nwb_cpu_task_tests nwb_gpu_task_tests --arch arm64 --config dbg
ctest --preset windows-clang-arm64-dbg -R "^nwb_global_tests$"
ctest --preset windows-clang-arm64-dbg -R "^nwb_cpu_task_tests$"
ctest --preset windows-clang-arm64-dbg -R "^nwb_gpu_task_tests$"
```

The test tree is organized as:

- `tests/unit/`: deterministic subsystem and policy tests.
- `tests/integration/`: cross-module, asset, pipeline CLI, process, and tool tests.
- `tests/smoke/`: selected graphics runtime, capture, and hardware-dependent workflows. The `tests/smoke/ui_layer/` widget-capture fixture separates arithmetic data lookup, native scene construction, posted native input, log decoding, and pixel acceptance; `combo_probe_common.py` owns the shared accepted-snapshot and displayed-pixel contract (`ComboProbe`, marker encoding, and tolerance) borrowed by both the plain and searchable combo probes.
- `tests/ab/`: manually launched performance and behavior comparisons.

Unit tests cover concrete boundaries and regressions: invalid or unsupported input, exact bounds, overflow, empty or degenerate data, aliasing, stale generations, ownership, cancellation, reentry, concurrency, ordering, and failure recovery. This scope also applies to Python parser tests and harness self-tests registered as unit suites. Remove routine defaults, getters/setters, argument forwarding, name mappings, successful round trips, and source-text wiring checks. Keep successful setup and controls when they prove a boundary or recovery, and remove unused fixtures and source registrations with deleted cases. Actual CLI and runtime workflows remain in integration/smoke coverage; disabled benchmarks remain explicit performance workloads.

Keep test sources and fixtures in their owning domain. CPU and GPU task suites live under `tests/unit/task/cpu` (`nwb_cpu_task_tests`) and `tests/unit/task/gpu` (`nwb_gpu_task_tests`), selected public graphics contracts under `tests/unit/graphics/`, and renderer ownership under `tests/unit/ecs_graphics/`. The unit suites exercise their remaining runtime boundaries; source searches alone do not qualify as boundary coverage. Keep executable and suite names stable where possible, and name cases after the failure scenario they exercise.

Window-capture and hardware-dependent tests need a usable display and compatible Vulkan device. Tests that cannot exercise their required environment return the configured skip code instead of reporting hardware coverage. Capture files are written below `__cmake/build/<configure-preset>/Testing/smoke/<config>/`.

The renderer requires `VK_EXT_descriptor_buffer`. Selected graphics smoke coverage may skip on devices that cannot satisfy the renderer's required feature set. Use `dbg` or `opt` for GPU validation and inspect the generated logs in addition to the process exit status. CSG, caustic, and UI capture CTests select `--gpu-validation` in `dbg`/`opt` and `--no-gpu-validation` in `fin`. Their wrappers default validation on for manual runs; the generic window-capture wrapper defaults it off. Final executables reject `--gpudbg`. The dedicated Testbed and refraction `gpudbg` capture tests are registered only for `dbg`. Verify requested validation through `Loader: GPU debug validation enabled` in the captured log. Continue rejecting warnings, errors, assertions, and native validation diagnostics; external loader/layer environment configuration remains part of runtime admission.

Reflection and refraction coverage runs as capture smokes against the `nwb_reflection_smoke` and `nwb_refraction_smoke` fixtures: `nwb_reflection_capture_smoke` plus per-suite variants (`rough`, `temporal`, `optical`, `feedback`, `feedback-diagnostics-off`), and `nwb_refraction_capture_smoke`/`nwb_refraction_gpudbg_capture_smoke`. Suites select route, budget, and filter cases explicitly, validate accepted-route diagnostics and actual framebuffer content, and skip on adapters without the required hardware ray queries. `tests/smoke/REFLECTION.md`, `tests/smoke/REFLECTION_PERFORMANCE.md`, `tests/smoke/REFLECTION_OPTICAL_EXPERIMENT.md`, `tests/smoke/RENDERER_OPTIMIZATION_STEPS.md`, and `docs/refraction.md` document their contracts. Kernel-level native proof (`nwb_reflection_kernel_tests`: authored depth/spatial kernels through the production cooker with native dispatch/readback against frozen references) was retired with the headless smoke-test surface at current `main`; `tests/smoke/RENDERER_OPTIMIZATION_STEPS.md` now says the native headless fixtures below its historical steps are retired while their captured results remain the decision evidence. Temporal-omission proof remains as `nwb_reflection_temporal_omission_smoke` plus `nwb_reflection_temporal_omission_analysis_unit`, and reusable frozen A/B timing remains as `renderer_ab_benchmark.py` with `tests/integration/renderer_ab_benchmark_tests.py`. The retired private optical-upload fixture's captured results remain historical evidence in `tests/smoke/RENDERER_OPTIMIZATION_STEPS.md`; the current ECS suite does not reproduce its native submission/readback proof. The transparent CSG capture fixture uses its own unlit green center receiver with reflection/refraction off, per-pose (early/mid/late) oracle regions, and a green-receiver identity check; see `tests/RENDERER_VALIDATION.md` for the September 12 renderer error cleanup. The shadow/caustic/reflection/mesh/surfel native kernel suites that used to prove production shaders against frozen/native references with exact paired comparisons (shadow resolve scalar/RGB/combined stages, layered reconstruction, and guided-fit cases; caustic prepare/wavelet/upsample stages including the direct large-dilation variant; reflection depth/spatial/optical-trace kernels in half precision; mesh decode/cache/raster equivalence) were retired with the headless smoke-test surface at current `main` (tests/smoke/caustic_kernel/, tests/smoke/shadow_kernel/, tests/smoke/surfel_kernel/, tests/smoke/mesh_kernel/, tests/smoke/reflection_kernel/, tests/smoke/descriptor_buffer/, tests/smoke/raytrace/, tests/smoke/material_resources/, tests/smoke/runtime_bounds_kernel/, and tests/smoke/placed_resource_memory/ are gone from `tests/smoke/CMakeLists.txt`). Renderer unit coverage retains executable boundary and regression checks in `nwb_ecs_graphics_tests`; source-only wiring checks are removed. Stress qualification (`stress_timing_smoke.py`, `stress_timing_smoke_tests.py`, plus `stress_cpu_timing.py` / `stress_cpu_timing_tests.py` for CPU diagnostics) runs the twenty-body workload (ten glass plus ten opaque) at 1280x900 with five-second warmup and thirty-second accepted-presentation counting in both fixed view (yaw 0.6, fixed simulation delta) and rotating mode (`--animate`, wall-clock spinning). The qualified performance profile is recorded in `docs/stress_rendering_performance.md` (Snapdragon X2 Elite Extreme / Adreno X2-90): `>60` average accepted presentations per second on both routes — latest September 27 audit build 70.2965 FPS hardware RT (2,109 presentations / 30.0014887 s) and 62.4263 FPS RT-disabled (1,873 / 30.0033836 s) — with the explicit quality set: `FittedVolume` coverage, `Center1` blockers, `ReuseTwoFrames` capture cadence on software (`EveryFrame` on the hardware benchmark), `TemporalOne` transparent sampling after accepted history, quarter-resolution shadow receivers and surfel-GI gather, photon-grid divisors 2 (hardware) / 4 (software), and 96 SSR steps. The audit explicitly claims no whole-frame speedup from the CPU cleanup and no isolated benefit from the reverted caustic shared-geometry experiment; average FPS is not a per-frame 16.67 ms guarantee and does not qualify twenty independently deforming characters. `stress_timing_smoke.py --minimum-fps 60` enforces strictly-greater count/time FPS and retains full evidence on below-target runs; disabled-policy runs require `Loader: hardware ray tracing disabled before device creation`, `RendererSystem: dispatched software shadow traversal`, and feature-specific software-route evidence (see `tests/smoke/software_raytracing.md`). Caustic quality has its own harness (`caustic_quality_smoke.py` / `caustic_quality_smoke_tests.py`).

## Testbed assets

Building `testbed` automatically builds `nwb_pipeline` and cooks assets from:

- `impl/assets`
- `CoolStuff/Testbed/assets`

Cooked files are published to the selected runtime root's `res` directory. Runtime graphics loads cooked assets; it does not compile authoring shaders directly.

## Name-symbol capture

The optional `nwb_namesym` target creates readable sidecars for optimized and final diagnostics. Build it from a normal full build tree:

```powershell
python -m launcher build nwb_namesym --arch arm64 --config opt
```

Use `--arch x64` on Windows x64, or `python3 -m launcher build nwb_namesym --arch x64 --config opt` on Linux. The default `full` domain selects the normal build tree. Python 3 is required. GUI capture workloads may skip without a display, while the headless pipeline cook capture remains available. Expected sidecars include `dependency_computer.namesym`, `asset_builder.namesym`, `asset_gatherer.namesym`, and `testbed.namesym`. Before new capture workloads run, old sidecars must be removed successfully; a cleanup failure aborts capture and publication, preserving the previously published destination sidecars.

## Adding source files

Register each new C or C++ file in the owning target's nearest `CMakeLists.txt` with `target_sources`, then refresh configuration and build it through `python -m launcher build <target> --configure always` with the appropriate architecture, domain, and configuration options. Visual Studio can open the repository root directly as a CMake project, but it is not a second source-list authority: do not add or maintain duplicate Visual Studio project source rules.

Before changing project code, read [`.helper/standard.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/standard.md) and the other applicable `.helper` guides. Use project wrappers from `global/` at engine boundaries; `BitCast` from [`global/bit.h`](https://github.com/limztudio/NWBLot/blob/main/global/bit.h) is the wrapper for `std::bit_cast`.

## Third-party packages

Packages are vendored as flat top-level directories under `3rd_parties/` and are wired through repository CMake without configure-time downloads. Every package records its version, source, update time, and integration notes in `nwb_update.txt`. Follow [Third-Party Packages](Third-Party-Packages) when changing a vendored dependency.

## Follow-up optimization verification: 2026-10-06

The command-recording/resource-range-planning follow-up passes launcher `build all` in Windows ARM64 Debug, Optimize, and Final without compiler diagnostics. All 28 selected native CTest entries pass in each configuration: 2,707 active GoogleTest cases in Debug, 2,707 in Optimize, and 2,712 in Final, with no failures or skips. This is native-suite coverage; rendered runtime qualification is separately recorded for Optimize.

Eight disabled `GpuTaskGraphRangePlanning` workloads cover whole overwrites, half overwrites, repeated same-task uses, and fragmented fan-in at 128 and 512 uses. They live under `tests/unit/task/gpu/` and use the existing neutral compiler entry with public compiled-result checks. They contain no provider types, fake backend, private planner entry, or new production hooks. Their internal compiler header is not a public API. Build and opt into them through the launcher and normal test executable:

```powershell
python -m launcher build nwb_gpu_task_tests --arch arm64 --config opt --configure always --jobs 6
& "__exec/windows/arm64/full/opt/gpu_task_tests.exe" --gtest_also_run_disabled_tests "--gtest_filter=GpuTaskGraphRangePlanning.*:GpuTaskGraphBufferRange.DISABLED_PendingEpilogueGroupingBenchmark1024Tasks" "--gtest_output=xml:range_planning.xml"
```

Compare preserved original and candidate binaries in alternating serial rounds, outside builds or application smoke runs. Each new case measures 64 compiles with a fresh scratch arena per compile after one warm compile of persistent output. The pending-epilogue control uses its existing shared-arena lifetime; its peak is not directly comparable to those fresh-arena cases.

Three fresh sustained M4 repeats pass the unchanged gate. Four rendered workflows also pass without skips: Testbed startup/shutdown, all four byte-identical UI raster direct/replay pairs, 65 TextArea checkpoints, and software CSG analytic shadows across 26 regions. The complete application-log audit covers 25 logs with GPU validation activated and no unexpected runtime diagnostics. Manual review covers 23 fresh originals and one baseline original across those workflows and M4, rather than every capture. See the [optimization audit](https://github.com/limztudio/NWBLot/blob/main/docs/project_optimization_audit.md#october-6-2026-command-recording-and-resource-state-planning) for exact measurements, source/binary manifests, rejected experiments, and qualification limits.

## Temporary code cleanup verification: 2026-10-07

The cleanup source base includes pulled main `507a2e7ee` and the subsequent reviewed upstream integrations through `46e8cee23658438e7d4563590bc7079e84567495`. Windows ARM64 / Clang builds and the fresh optimized asset cook passed. The launcher edge suite passed 40/40, including owned profile-logserver cleanup after a stop failure with detach both disabled and enabled. Optimized and debug selected CTest runs each passed 33/33 entries and 2,707 native cases without skips. After its initial FBX CLI diagnostic regression was fixed, the complete Final rerun passed 33/33 CTest entries and 2,712 native cases without skips. The FBX utility rebuilt in all three configurations, and its three integrations also passed fresh optimized/debug reruns.

The FBX model-package integration requires stderr explanations for retired aliases and six malformed argument cases while preserving the destination. The texture integration checks occupied work paths, rollback after a second-output backup failure, destination byte preservation, and recovery. These failure checks remain separate from native unit-suite counts.

Four fresh optimized rendered workflows passed with GPU validation: Testbed startup/capture/shutdown, four UI direct/replay framebuffer pairs with identical hashes and zero differing pixels, all 65 TextArea stages, and 26 software CSG analytic-shadow oracle regions. Normal visual logs contain no warning, error, assertion, fatal, or native validation diagnostic; manual review covered representative logger, Testbed, UI image/paint, TextArea, and CSG captures, plus both post-fix M4 round-2 images. It does not claim inspection of every capture.

The initial new M4 attempt was incomplete: its synchronous window retained only the first accepted presentation and supplied no GPU scope rows. The old `NWB_RENDER_UNFOCUSED` harness setup had no renderer consumer. M4 and hardware-shadow-boundary fixtures now request continuous rendering through their existing selected render pass's `shouldRenderUnfocused()` contract; M4 waits for the real startup marker. This is separate from the fixture's automatic presentation-measurement/quit mode. The no-op flag is also removed from three other A/B harnesses. Production focus behavior, frozen yaw, timing admission, sample requirements, routes, and rollout/pixel thresholds are unchanged. All four shared fixture consumers rebuilt in optimized, debug, and Final configurations, and all four existing A/B runner self-tests passed. The initial failed collection is retained as evidence of the harness gap.

Three serial post-fix M4 repeats passed the unchanged gate with four seconds of warmup and thirty seconds of admitted measurement per arm. Each supplied 60 frame samples per arm and 60 positive async-shadow samples, dedicated Compute index 1 distinct from Graphics index 0, and no forbidden messages. Sync/async frame medians were 13.11580/11.63690 ms, 12.94100/12.16390 ms, and 13.11845/11.54250 ms; the respective deltas were -11.275713%, -6.004946%, and -12.013233%. Pixel maxima were 5/4/6 against limit 16 and means 0.162475/0.157948/0.159478 against limit 0.75. This qualifies the current sync-versus-async workload on the recorded device, without isolating a shader before/after improvement.

Hardware-shadow-boundary coverage passed with validation disabled by default and again with `--gpu-validation`. Each used four seconds of warmup and twelve seconds of measurement, with 25 positive frame/opaque intervals per arm and 25 positive transparent trace/resolve intervals in the healthy RayQuery arm. The natural opaque baseline had no positive transparent timing. All four gates and native diagnostic checks passed; required-log, runtime-forbidden, and semantic-forbidden arrays were empty. The same current executable runs different opaque/transparent workloads with no frame-regression gate, so this is route/runtime coverage rather than an optimization comparison.

Three alternating preserved/current logger pairs also passed the real HTTP-before/after-idle, fresh-file, visible-row/glyph, diagnostic, and clean-close controls. The preserved original reports 0.987181-0.998190 of one CPU core during three-second active-window idle samples; each current run reports no measurable CPU-time increase at `GetProcessTimes` resolution. Only the original fails the unchanged idle CPU gate. This is an idle logger process measurement, not an FPS or memory result. See the [cleanup audit](https://github.com/limztudio/NWBLot/blob/main/docs/hacky_code_cleanup_audit.md) for exact paired measurements, current qualification status, and limits. Native results apply to the recorded Windows ARM64 host; source portability changes do not establish other-platform execution.

## Macro and namespace migration verification: 2026-10-08

The migration uses source base `b5181049e735e800cd2d845ea12d5b7f007df8a1`, pulled before editing. NWBLot-owned macro APIs now use `NWB_`; root `engine_namespace.h` owns the engine wrappers, and Testbed's independent `namespace.h` owns `TESTBED_BEGIN`/`TESTBED_END` for application symbols. The six required loader adapters remain in `NWB`. Existing external/compiler spellings, shader resource aliases, public `NWB::Impl` contracts, and selected graphics boundaries are preserved. See [Architecture](Architecture#namespace-ownership) and [Project API](Project-API#namespace-ownership).

Full optimized, debug, and Final builds passed on Windows ARM64 / Clang 23.1.2 without compiler or asset-cook diagnostics. Selected CTest runs passed 34/34 optimized, 35/35 debug, and 34/34 Final entries: all 103 executions, without failures or skips. Recorded native case executions were 2,707, 2,707, and 2,712 respectively. All 40 launcher cases passed.

Rendered qualification on Qualcomm Adreno X2-90 passed with GPU validation: Testbed startup/capture/shutdown; four pixel-identical UI raster direct/replay pairs with maximum channel error 0; all 26 software CSG shadow regions; all 13 Testbed gallery pages through real Next navigation; all 65 TextArea gates; and all 38 Slider gates. The gallery contact sheet was manually reviewed, and normal application logs passed the strict diagnostic checks.

The initial TextArea run caught a native harness ordering gap after resize: pointer relocation followed an asynchronous button release without fixture-thread capture-retirement acknowledgment. Failed evidence remains preserved. Four test-only Python files now share the GUI-thread capture query, explicitly declare the Win32 ABI, and wait within bounded deadlines before relocation. The complete corrected TextArea and affected Slider workflows passed with their exact assertions unchanged; production input behavior and X11 transport were unchanged. Python-only final changes required no C++ rebuild.

The [migration audit](https://github.com/limztudio/NWBLot/blob/main/docs/macro_namespace_migration_audit.md) records exact build durations, source-policy checks, preserved failed evidence, and platform limits. This is a naming/header ownership change, with no CPU or memory improvement claimed; mechanically migrated platform branches were not natively executed outside Windows ARM64.

## Current-contract cleanup verification: 2026-10-09

The cleanup starts from pulled main `0eab80acff6cd408aea9c31d6caf89847c716923`. It deletes unused first-party compatibility and experimental implementation paths, including direct-backend copy replay, orphaned pipeline/resource helpers, retired local shader binding names, empty binding headers, unused launcher/build metadata, and dead test support. Current generic authoring APIs, backend selection, hardware/software rendering routes, external interop, and serialized capture identifiers remain current contracts. All 173 retained shader function signatures/bodies and 23 retained struct bodies are token-identical after removing comments; the previously compact GPU payload layouts are unchanged.

Both optimized launcher `build all` runs passed without compiler/build diagnostics. Twelve selected native targets and eighteen distinct rendered/runtime targets passed, including hardware/software CSG, ordinary GI/Testbed, skinned rendering, caustics, reflection history, UI input, plain/skinned nested popups, and raster replay. Four UI direct/replay pairs are pixel-identical, with maximum channel error zero. Existing launcher/capture Python edge suites passed 41/64 cases respectively. All 160 tracked first-party Python files compile and 159 host-supported modules import; the unchanged Linux-only X11 helper requires `libX11` and is explicitly excluded on Windows.

An initial nested-popup runtime check caught a removed reexport still consumed by its caller. The caller now imports the helper directly from its owner. Both affected rendered cases passed afterward with their assertions unchanged, and the first failure remains in local evidence. The updated retirement rule requires tracing reexports and verifying entry-module imports as well as syntax.

The four fresh settled CSG runs each reached graphics frame 360 and then waited at least 30 live steady-clock seconds before acquiring 32 frames. Independent admission verified all 128 captures, exact source-frame schedules, hashes, readbacks, required cap-state observations, and clean strict runtime diagnostics with validation enabled. Full core regions have p95 temporal ranges of at most two display levels; cap-state regions have zero temporal range. Representative CSG and UI captures were manually reviewed. Coarse direct-shadow spatial steps remain visible, so this does not claim zero jitter.

See the [current cleanup audit](https://github.com/limztudio/NWBLot/blob/main/docs/hacky_code_cleanup_audit.md#current-contract-and-stale-code-follow-up-2026-10-09) for exact scope, preserved current contracts, failure correction, and evidence paths. Qualification applies to Windows ARM64 / Qualcomm Adreno X2-90. This deletion pass does not independently establish FPS, CPU, physical-memory, or other-platform results.
