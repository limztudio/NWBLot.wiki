# Build and Verification

Build projects and targets from the repository root with `python -m launcher` (`python3` on Linux). The launcher selects the matching preset, configures when needed, and builds the requested targets and their dependencies. Users do not need to run CMake commands themselves.

Real native launches require an executable artifact in the selected CMake build and configuration's File API reply, unless `--executable` supplies an explicit path. Missing metadata or artifacts fail before launch. Dry runs retain executable naming previews. The pipeline likewise accepts explicit tool paths or `--tool-directory`.

The build uses CMake with Ninja Multi-Config and LLVM/Clang internally. `CMakePresets.json` defines the supported build variants, and each target's `CMakeLists.txt` defines its sources and link dependencies.

## Supported targets

- Windows x64
- Windows ARM64
- Linux x64

All supported targets are 64-bit. The project configurations are `dbg`, `opt`, `fin`, and `tooldbg`. Under `dbg`, `opt`, and `fin`, pipeline and utility tools always build and run as `fin`. Reserve `tooldbg` strictly for debugging pipeline and utility tools, and never execute `tooldbg` builds otherwise.

## Required tools

Common tools:

- Git with Git LFS
- CMake 3.25 or newer
- Ninja
- LLVM/Clang, including `clang`, `clang++`, `llvm-ar`, and `llvm-ranlib`, with C++23-or-newer standard-library `std::expected` support
- `lld-link` for Windows
- Python 3.8 or newer for `python -m launcher` and the string-literal compiler pipeline
- The compiler host's LLVM C API shared library matching both C and C++ Clang exactly
- Slang shader compilation support when `NWB_BUILD_PIPELINE=ON` (the default), provided by vendored static `nwb::slang` (and standalone `nwb::slangc`) under `3rd_parties/slang/`
- A Vulkan loader and compatible Vulkan driver for runtime rendering

Configuration selects a supported latest/C++23 frontend flag and compiles a real `std::expected` success/error probe. Both compiler mode and target standard library must provide `__cpp_lib_expected >= 202202L`; accepting a flag alone does not qualify a toolchain. `global/expected.h` enforces the same requirement, and `global/compile.h` explicitly rejects non-Clang compilers. CMake owns real compiler/frontend detection. Headers query Clang attributes/builtins and use current SIMD implementations directly, without compiler-ID/frontend adapter macros or alternate-compiler emulations. The C++23 filesystem `Path` API always supports `char8_t` input, and `genericU8String()` returns `std::u8string`.

Run `git lfs pull` after checkout so the LFS-managed third-party runtime files are present.

### Tool discovery

The Windows and Linux toolchains find Ninja on `PATH`, through `NWB_NINJA`, or below `NWB_NINJA_ROOT`. The Windows toolchain can also use the Ninja installation supplied by Visual Studio.

LLVM tools are found on `PATH`, through `NWB_LLVM_ROOT` or `LLVM_ROOT`, and on Windows through supported Visual Studio or standalone LLVM installation paths.

The launcher resolves CMake in this order:

1. Its `--cmake` argument.
2. `CMAKE_COMMAND`.
3. `__cmake/tool-venv/` when that local environment exists.
4. `cmake` on `PATH`.

The asset pipeline compiles Slang shaders in-process inside `asset_builder` (`impl/assets_shader`) via vendored static `nwb::slang`.

### Windows

Windows hosts require Windows 10 version 1709 or newer. The launcher requires [IsWow64Process2](https://learn.microsoft.com/en-us/windows/win32/api/wow64apiset/nf-wow64apiset-iswow64process2) for native architecture discovery; frame creation uses current Per-Monitor v2 DPI APIs, including [SetProcessDpiAwarenessContext](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setprocessdpiawarenesscontext).

Install Visual Studio 2022 Build Tools or Visual Studio 2022 with:

- The Desktop development with C++ workload.
- The x86/x64 MSVC tools for x64 targets.
- The MSVC ARM64 tools for ARM64 targets.
- A Windows SDK that provides headers, libraries, `rc.exe`, and `mt.exe`.

CMake, Ninja, and LLVM may be installed separately or supplied through Visual Studio. The presets invoke `clang` and `clang++`, use `lld-link`, and target the Windows/MSVC ABI. So the Microsoft C++ runtime and Windows SDK remain required. First-party compilation requires a Clang-based compiler. GNU-style Clang/AppleClang (`-O0` / `-O2` / `-O3`) and `clang-cl` (`/Od` / `/O2` / `/O2`) frontend handling remain current (with `configuration/UnityBuild.cmake` managing unity batching exclusions and vendor headers). Native `cl.exe` compilation is unsupported.

The Vulkan SDK is optional because Vulkan headers, Volk, and Slang (`3rd_parties/slang/`) are vendored. Installing it is useful for validation layers and Vulkan diagnostic tools.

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

Use `dbg`, `opt`, or `fin` in place of `<config>`. Full presets enable both the Testbed and internal tests. Engine presets omit both. Testbed presets build the application without the internal test tree. Under Ninja Multi-Config presets, `CMAKE_CROSS_CONFIGS` keeps pipeline and utility tools built as `fin` for `dbg`, `opt`, and `fin`; invoke builds through `python -m launcher build` rather than raw `cmake --build --preset <name> --target <t>` (which builds `<t>` in `fin` unless `<t>:opt`/`<t>:dbg` is specified). Separate `*-namesym-*` configure and build presets support name-symbol capture.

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

Cook convergence is a separate check. After a `dbg` full build, run the pipeline in two separate checkouts with independent repository-local caches and output/build directories. Prefer `--skip-build` with the already-built `fin` tool directory so the comparison does not start a nested CMake build:

```bash
python3 -m launcher pipeline --skip-build \
  --tool-directory __exec/linux/x64/full/fin \
  --asset-root impl/assets \
  --asset-root CoolStuff/Testbed/assets \
  --output-directory /tmp/nwblot-cook-a/out \
  --build-directory /tmp/nwblot-cook-a/build \
  --configuration dbg
```

Run the corresponding command from the second checkout with independent `nwblot-cook-b` output and build directories, then compare the two published output directories. Record the result in two stages: each pipeline invocation must first succeed. Only then is a byte-level difference (for example, from `diff -qr`) a determinism failure. A failed cook and two successful but byte-different cooks are distinct outcomes.

The pipeline's `--asset-type` defaults to `graphics` when omitted. Explicitly empty and unsupported values are rejected, including malformed internal build requests.

Build focused targets through the launcher. Use a native project shortcut with `--build-only`, or the generic `build` command for executable, library, and aggregate targets:

```powershell
python -m launcher testbed --build-only --arch arm64 --config dbg
python -m launcher build nwb_pipeline --arch arm64 --domain engine --config dbg
python -m launcher build nwb_global_tests nwb_cpu_task_tests nwb_gpu_task_tests --arch arm64 --config dbg
```

## Build configurations

| Configuration | Configuration macros | Clang optimization | Debug information | Frame pointer |
| --- | --- | --- | --- | --- |
| `dbg` | `NWB_DEBUG`, `FOUNDATION_DEBUG` | `-O0` (`clang-cl`: `/Od`) | Enabled | Kept |
| `opt` | `NWB_OPTIMIZE`, `FOUNDATION_OPTIMIZE` | `-O2` (`clang-cl`: `/O2`) | Enabled | Kept |
| `fin` | `NWB_FINAL`, `FOUNDATION_FINAL` | `-O3` (`clang-cl`: `/O2`) | Enabled | Omitted |
| `tooldbg` | `NWB_DEBUG`, `FOUNDATION_DEBUG` | `-O0` (`clang-cl`: `/Od`) | Enabled | Kept (tool-debugging builds only) |

CMake emits these canonical `NWB_*` and `FOUNDATION_*` configuration macros directly, without intermediate aliases. First-party headers do not infer NWB modes from `DEBUG`, `_DEBUG`, `NDEBUG`, or `_NDEBUG`. Required compiler/runtime uses of those spellings remain toolchain contracts.

Configuration names are exactly lowercase `dbg`, `opt`, `fin`, and `tooldbg`. In `dbg`, `opt`, and `fin`, pipeline and utility tools always build and run as `fin`; `tooldbg` builds everything with debug options strictly for debugging pipeline and utility tools and must never be executed otherwise. In a single-config tree, omitted or explicitly empty `CMAKE_BUILD_TYPE` defaults to `dbg`. Every other nonempty value fails configuration, including `Debug`, `Release`, unknown names, `OFF`, `0`, and case variants. A false-like CMake value is still explicit input. Multi-config trees expose the same canonical names. Imported third-party libraries retain mappings to their vendor `Debug`, `Release`, and related artifact configurations. Those mappings are current dependency integration and do not create alternate first-party configuration names.

### String-literal pooling and obfuscation

Clang's ordinary C/C++ literal pooling applies on every target; clang-cl also receives `/GF`. `NWB_OBFUSCATE_STRING_LITERALS=ON` is the default in all three configurations. The compiler launcher produces optimized LLVM bitcode. It pools and encodes eligible literal globals that remain after optimization. It emits the requested object at its original code-generation level without a second LLVM optimization pipeline. One runtime object per executable or shared library decodes its records before application static initialization. Literal-backed `constexpr StringView` retains frontend compile-time evaluation and direct pointer/length access, with no per-access decode guard or heap string allocation.

Enabled builds require a Ninja or Makefiles generator, Python 3.8 or newer, and a loadable compiler-host LLVM C API library with exactly the same major, minor, and patch version as both Clang compilers. Configuration checks the library's required API exports and rejects missing libraries, version mismatches, unsupported generators, and competing compiler/linker launchers. Library discovery searches beside the compiler and in toolchain library directories. Supply an explicit path if needed:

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

The asset builder publishes shared cooked standalone `.nwb` assets under the repository-local `__asset_cache/<sha1(lower(absolute path))>.nwba` directory (notifying via `info(...)` on cache hits) alongside object, SPIR-V, and `__asset_cache/shader_gpu_deps/<hash>.deps` GPU-dependency cache files. Test runtimes, captures, and other CTest artifacts live below the matching configure tree's `Testing/` directory.

## Launcher

The root `launcher/` package is the common entry point for builds and runnable workflows. `build <targets...>` configures when required and builds one or more targets. Native project and utility shortcuts support `--build-only` to stop after building. Without that flag, they resolve the executable artifact and launch it from the correct working directory. On Windows the launcher selects the native host architecture by default. Use `--arch x64` or `--arch arm64` for an explicit target.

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

Each runnable project or utility owns its leaf `launch.py`. Category launchers dispatch to those files, and the root launcher discovers their commands. The repository launcher itself is a split Python package (`launcher/`): immutable data models in `models.py`, repo discovery/routing in `discovery.py`, platform probing in `host.py`, CMake settings in `cmake_settings.py`, build orchestration in `build.py`, process lifecycle in `process.py`, profile sessions in `profile.py`, command dispatch in `dispatch.py`, CLI construction in `cli.py`, and shared literals in `constants.py`, re-exported through the `launcher/__init__.py` package root. `CoolStuff/Testbed/launch.py` owns `testbed`, `utilities/fbx_to_nwb/launch.py` owns `fbx-to-nwb`, `utilities/tex_conv/launch.py` owns `tex-conv`, `utilities/font_builder/launch.py` owns `font-builder`, and `utilities/ui_skin/launch.py` owns `ui-skin`. Shared console argument parsing and entry wrappers live in `utilities/cli/`. The UI skin generator is a Python authoring workflow, so use `python -m launcher ui-skin --help` for its generator options. Specialized pipeline, smoke, and A/B commands keep their own options rather than inheriting native `--build-only` behavior.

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

The root launcher discovers `pipeline/launch.py` as a normal runnable directory. Build and asset options share one argument list. The pipeline launcher configures when needed with `NWB_BUILD_PIPELINE=ON`, builds `nwb_pipeline`, and runs `dependency_computer`, `asset_builder`, then `asset_gatherer` (while `adhd_compiler` in `pipeline/adhd_compiler` compiles `.adhd` source files to `.adhd.h`, `.adhd.cpp`, and `.adhd.slangi` during the CMake build and `nwb_finalize_adhd_namespaces()` / `nwb_finalize_adhd_shaders()` emits `${CMAKE_BINARY_DIR}/adhd_shaders.list` for `--shader-list`). Use `--skip-build` with `--tool-directory` to reuse already-built tools; `--dry-run` prints planned commands without writing artifacts. Within `pipeline/`, `adhd_compiler` is implemented in C++23 (with `libclang` and `nwb::slang`), while `dependency_computer`, `asset_builder`, and `asset_gatherer` are `.adhd` executables sharing `nwb_pipeline_tools_common` (`pipeline/CMakeLists.txt`, `pipeline/*.adhd`) and domain cook workspaces.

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
- `tests/smoke/`: selected graphics runtime, capture, and hardware-dependent workflows. The `tests/smoke/ui_layer/` widget-capture fixture separates arithmetic data lookup, native scene construction, posted native input, log decoding, and pixel acceptance. `combo_probe_common.py` owns the shared accepted-snapshot and displayed-pixel contract (`ComboProbe`, marker encoding, and tolerance) borrowed by both the plain and searchable combo probes.
- `tests/ab/`: manually launched performance and behavior comparisons.

Unit tests cover concrete boundaries and regressions: invalid or unsupported input, exact bounds, overflow, empty or degenerate data, aliasing, stale generations, ownership, cancellation, reentry, concurrency, ordering, and failure recovery. This scope also applies to Python parser tests. Remove routine defaults, getters/setters, argument forwarding, name mappings, successful round trips, and source-text wiring checks. Keep successful setup and controls when they prove a boundary or recovery, and remove unused fixtures and source registrations with deleted cases. Actual CLI and runtime workflows remain in integration/smoke coverage. Standalone benchmark executables remain explicit performance workloads under `tests/performance/` and `tests/smoke/`.

Keep test sources and fixtures in their owning domain. CPU and GPU task suites live under `tests/unit/task/cpu` (`nwb_cpu_task_tests`) and `tests/unit/task/gpu` (`nwb_gpu_task_tests`), physics simulation and asset cook suites live under `tests/unit/physics/` (`nwb_physics_tests`, `nwb_physics_cook_tests`) and `tests/smoke/` (`nwb_physics_stress_smoke`), scene/model/UI suites live in `nwb_ecs_scene_tests`, `nwb_ecs_model_tests`, `nwb_ui_tests`, and `nwb_ecs_ui_tests`, OS/frame lifecycle suites live in `nwb_os_tests` and `nwb_frame_lifecycle_tests`, selected public graphics contracts live under `tests/unit/graphics/`, and renderer ownership lives under `tests/unit/ecs_graphics/`. The unit suites exercise their remaining runtime boundaries. Source searches alone do not qualify as boundary coverage. Keep executable and suite names stable where possible, and name cases after the failure scenario they exercise.

Window-capture and hardware-dependent tests need a usable display and compatible Vulkan device. Tests that cannot exercise their required environment return the configured skip code instead of reporting hardware coverage. Capture files are written below `__cmake/build/<configure-preset>/Testing/smoke/<config>/`.

The renderer requires `VK_EXT_descriptor_buffer`. Selected graphics smoke coverage may skip on devices that cannot satisfy the renderer's required feature set. Use a non-`fin` build (such as `dbg` or `opt`) for GPU validation and inspect the generated logs in addition to the process exit status. CSG, caustic, and UI capture CTests select `--gpu-validation` outside `fin` and `--no-gpu-validation` in `fin`. Their wrappers default validation on for manual runs; the generic window-capture wrapper defaults it off. Final executables reject `--gpudbg`. The dedicated Testbed and refraction `gpudbg` capture tests are registered only for `dbg`. Verify requested validation through `Loader: GPU debug validation enabled` in the captured log. Continue rejecting warnings, errors, assertions, and native validation diagnostics; external loader/layer environment configuration remains part of runtime admission.

Reflection and refraction coverage runs as capture smokes against `nwb_reflection_smoke` and `nwb_refraction_smoke`: `nwb_reflection_capture_smoke` plus the `rough`, `temporal`, `optical`, `feedback`, and `feedback-diagnostics-off` variants, and `nwb_refraction_capture_smoke`, `nwb_refraction_gpudbg_capture_smoke`, `nwb_refraction_lifecycle_capture_smoke`, `nwb_refraction_lifecycle_gpudbg_capture_smoke`, `nwb_refraction_density_capture_smoke`, `nwb_refraction_query_diagnostics_smoke`, `nwb_refraction_gallery_capture_smoke`, `nwb_refraction_duplicate_capture_smoke`, `nwb_csg_refraction_capture_smoke`, and `nwb_refraction_identity_capture_smoke`. Suites select route, budget, and filter cases, check accepted-route diagnostics and framebuffer content, and skip on adapters without the required hardware ray queries. See `tests/smoke/REFLECTION.md` and `docs/refraction.md` for the feature and capture contracts. Temporal-omission coverage uses `nwb_reflection_temporal_omission_smoke`; the reusable frozen A/B timing workflow is `tests/smoke/renderer_ab_benchmark.py`.

The transparent CSG capture fixture uses an unlit green center receiver with reflection and refraction disabled. It derives oracle regions for its early, middle, and late poses and verifies receiver identity, so lighting and optical background transport cannot obscure the clipping and coverage checks. Renderer unit coverage in `nwb_ecs_graphics_tests` checks executable ownership, boundary, and failure-recovery behavior through current public contracts.

Stress timing (`stress_timing_smoke.py`) runs a twenty-body workload with ten glass and ten opaque bodies at 1280x900. It uses a five-second warmup and thirty-second accepted-presentation count in fixed view (yaw 0.6, fixed simulation delta) or rotating mode (`--animate`, wall-clock spinning). CPU diagnostics use the `--cpu-diagnostics` mode of `stress_timing_smoke.py` (CPU+GPU timing capture via `smoke_cpu_gpu_timing.py`, diagnostic only). `stress_timing_smoke.py --minimum-fps 60` enforces strictly greater count/time FPS and retains the run evidence when the requested threshold is missed. Record the selected quality settings, route, binaries, assets, and host with each result. An average FPS threshold is not a per-frame deadline guarantee. Disabled-policy runs require `Loader: hardware ray tracing disabled before device creation`, `RendererSystem: dispatched software shadow traversal`, and feature-specific software-route evidence. See `tests/smoke/software_raytracing.md` for route admission and `tests/smoke/caustic_quality_smoke.py` for caustic quality checks.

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

Use `--arch x64` on Windows x64, or `python3 -m launcher build nwb_namesym --arch x64 --config opt` on Linux. The default `full` domain selects the normal build tree. Python 3 is required. GUI capture workloads may skip without a display. The headless pipeline cook capture remains available. Expected sidecars include `dependency_computer.namesym`, `asset_builder.namesym`, `asset_gatherer.namesym`, and `testbed.namesym`. Before new capture workloads run, existing temporary sidecars are cleared cleanly; a cleanup failure aborts capture and publication while preserving the published destination sidecars.

## Adding source files

Register each new C or C++ file in the owning target's nearest `CMakeLists.txt` with `target_sources`, register each new `.adhd` file with `nwb_target_adhd_sources(<target> [NO_SHADERS] [EMIT_SLANG] NAMESPACE "NWB::..." SOURCES ...)` followed at the end of root configuration by `nwb_finalize_adhd_namespaces()`, and use `nwb_target_console_entry` for `.adhd` console executables backed by `utilities/cli/`. Exclude incompatible sources or declare vendor headers with `nwb_skip_unity_build_sources` and `nwb_declare_vendor_headers` from `configuration/UnityBuild.cmake`. Then refresh configuration and build it through `python -m launcher build <target> --configure always` with the appropriate architecture, domain, and configuration options. Visual Studio can open the repository root directly as a CMake project, but it is not a second source-list authority: do not add or maintain duplicate Visual Studio project source rules.

Before changing project code, read [`.helper/standard.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/standard.md), [`.helper/adhd.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/adhd.md) (see [ADHD Language](ADHD-Language)), and the other applicable `.helper` guides. Use project wrappers from `global/` at engine boundaries; `BitCast` from [`global/bit.h`](https://github.com/limztudio/NWBLot/blob/main/global/bit.h) is the wrapper for `std::bit_cast`.

## Third-party packages

Packages are vendored as flat top-level directories under `3rd_parties/` and are wired through repository CMake without configure-time downloads. Every package records its version, source, update time, and integration notes in `nwb_update.txt`. Follow [Third-Party Packages](Third-Party-Packages) when changing a vendored dependency.

## GPU task-graph range coverage

Buffer byte-range behavior is covered by ordinary enabled unit tests in `tests/unit/task/gpu/`, including `gpu_task_barrier_and_callback_cases.adhd` (independent intervals, partial-overwrite prefix/tail collection, same-task overlap seeding, terminal-interval exports, cross-queue fan-in on intersecting bytes, and late ownership/terminal-export grouping) and the partial-DAG placement cases in `gpu_task_queue_ownership_and_routing_cases.adhd` (multiword score preservation across queue moves and rebuilds, sparse-row scratch bounds, relation-state reset on rebuild, assignment exclusion without local assignment, and mask-allocation avoidance for ordered/unused reachability). Those tests carry correctness assertions and no wall-clock thresholds. They exercise the CPU pipeline. Native GPU frame performance requires a representative rendering workload. Run them with an optimized build:

```powershell
python -m launcher run nwb_gpu_task_tests --config opt --working-directory . -- --gtest_output=xml:gpu_task_tests.xml
```

The launcher builds and runs the target; the test executable writes the XML report in the repository root. See `core/task/gpu/README.md` for the buffer byte-range contract.
