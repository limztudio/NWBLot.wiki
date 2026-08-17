# Build and Verification

NWBLot uses CMake with Ninja Multi-Config and Clang/LLVM. x64 is the supported target architecture; 32-bit is intentionally unsupported. The repository supports Windows and Linux presets, but current Linux verification in this checkout uses the repo-bundled CMake/CTest tools under `__cmake/tool-venv/bin/`.

## Build Configurations

Supported build configurations:

- `dbg`: no optimization and no inlining.
- `opt`: optimized, with only primitive inlining and frame pointers available.
- `fin`: optimized final-style build with inlining and limited debugging.

Configuration labels are lowercase and matter for CTest, runtime paths, asset cache paths, and smoke runtime directories.

## Configure Presets

Main configure presets:

- `linux-clang-x64`: full Linux build with Testbed enabled.
- `linux-clang-engine-x64`: Linux engine-only build.
- `linux-clang-testbed-x64`: Linux Testbed-oriented build.
- `windows-clang-x64`: full Windows build with Testbed enabled.
- `windows-clang-engine-x64`: Windows engine-only build.
- `windows-clang-testbed-x64`: Windows Testbed-oriented build.

The presets use Ninja Multi-Config and write build trees under:

```text
__cmake/build/<configure-preset>
```

The full Linux preset sets `NWB_OUTPUT_DOMAIN=full`; engine-only and Testbed-oriented presets use their own output domains.

## Build Presets

Main build presets:

- `linux-clang-dbg`
- `linux-clang-opt`
- `linux-clang-fin`
- `windows-clang-dbg`
- `windows-clang-opt`
- `windows-clang-fin`

Engine-only and Testbed-only variants also exist for each platform/configuration.

## Linux Host Requirements

A Linux configure requires CMake 3.25 or later, Ninja, and the Clang/LLVM tools `clang`, `clang++`, `llvm-ar`, and `llvm-ranlib`. It also requires Vulkan development files (or `VULKAN_SDK` pointing to a discoverable `volk` header and library) and X11 development libraries. The Linux dependency setup calls `find_package(X11 REQUIRED)`, so X11 is required even when a Wayland session is used.

`NWB_BUILD_RESOURCE_COOKER` is enabled by default. When it is enabled, `slangc` must be available on `PATH`, in the repository-local `__cmake/slang` tool directory, under `VULKAN_SDK`, or through `NWB_SLANGC_EXECUTABLE`.

Enabling `NWB_BUILD_TESTS` requires a Python 3 interpreter because the test suite registers script-backed checks.

The native Wayland backend is attempted by default on Linux but is optional. It is enabled only when `wayland-client`, `xkbcommon`, `wayland-scanner`, and the `wayland-protocols` `xdg-shell.xml` file are available; otherwise configuration reports that it is disabled and continues with the X11 backend. Set `-DNWB_ENABLE_WAYLAND=OFF` to disable the attempt explicitly.

## Name Symbol Capture

The optional `nwb_namesym` target captures readable `Name` sidecars for optimized/final diagnostics. It configures and builds a separate build-mode preset, runs the configured capture workloads, and copies generated `.namesym` files next to the normal configuration outputs:

```sh
__cmake/tool-venv/bin/cmake --build --preset linux-clang-opt --target nwb_namesym
```

The target is explicit rather than a normal build dependency because some capture workloads launch GUI smoke tests and may skip in headless environments. The headless resource-cooker capture still covers cook-side symbols.

## Third-Party Packages

Third-party packages are vendored under `3rd_parties/` and integrated by repository CMake, not fetched during configure. See [Third-Party Packages](Third-Party-Packages) for the current layout, `nwb_update.txt` metadata requirements, and package wiring rules.

## Linux Verification Commands

On Linux in this repository, use the bundled CMake/CTest tools. The full `linux-clang-x64` preset enables both Testbed and the internal test targets, so it is the normal verification entry point:

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-dbg
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
```

The full Linux verification path then separates normal debug test failures from cook convergence failures:

```mermaid
flowchart TD
    Configure["Configure tests<br/>cmake --preset linux-clang-x64"]
    Build["Build debug<br/>cmake --build --preset linux-clang-dbg"]
    Tests["Run debug CTest<br/>ctest --test-dir __cmake/build/linux-clang-x64 -C dbg"]
    CookOne["Isolated cook root A<br/>impl/assets + CoolStuff/Testbed/assets"]
    CookTwo["Isolated cook root B<br/>impl/assets + CoolStuff/Testbed/assets"]
    Success["Record cook success"]
    Determinism["Compare cooked bytes"]
    Report["Separate failure category<br/>cook failure or byte drift"]

    Configure --> Build --> Tests
    Tests --> CookOne --> Success
    Tests --> CookTwo --> Success
    CookOne --> Determinism
    CookTwo --> Determinism
    Success --> Report
    Determinism --> Report
```

Focused tests can be run with `-R`:

```sh
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg -R nwb_crash_tests --output-on-failure
```

### Descriptor-buffer coverage

The required descriptor-buffer Vulkan path has a focused headless suite. It skips when the host has no usable descriptor-buffer Vulkan device; a device admitted by the renderer must enable `VK_EXT_descriptor_buffer`. The suite covers descriptor-manager allocation/writes, current heap and layout shapes, graph packet state seeds, a primary-Graphics fallback route, and a dedicated-family Compute → Graphics → Compute ownership probe. The dedicated cases exercise concurrent input, accepted timeline waits, frame-slot reuse, failure injection, Compute-local ray-effect results through deferred work, and the Compute-to-Graphics composite/presentation boundary; they skip cleanly when no compute-only family is available. They do not provide render or pixel-parity coverage.

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-dbg --target nwb_descriptor_buffer_tests
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg -R '^nwb_descriptor_buffer_tests$' --output-on-failure
```

### GPU task-graph coverage

The renderer's graph is covered separately from broad CTest. The focused unit suite exercises semantic dependency analysis, inferred hazards, deterministic physical-queue assignment, packet/barrier planning, ready-frontier recording, generation safety, accepted/discarded packet behavior, and recovery. The descriptor-buffer smoke suite adds real Vulkan recording/submission coverage, including topology-gated Compute and Transfer paths.

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-dbg --target nwb_graphics_task_graph_tests nwb_descriptor_buffer_tests
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg -R '^(nwb_graphics_task_graph_tests|nwb_descriptor_buffer_tests)$' --output-on-failure
```

Native packet recording is the production path. The optional command-IR and dedicated-Transfer investigations are manually launched A/B workflows:

```sh
python launcher.py command-ir
python launcher.py transfer-queue
```

### Dedicated-Transfer evidence waiver

Dedicated-Transfer setup-upload evidence is deferred by `W-TRANSFER-001`. On 2026-08-18, the available AMD BC-250 / RADV GFX1013 host had no distinct Transfer-only family, so `python launcher.py transfer-queue` returned the intentional `77` (`dedicated_transfer_family_unavailable`) skip after the Graphics control completed. This is an environment skip, not Transfer performance evidence; host completion throughput is not GPU-copy bandwidth. Public setup uploads retain their automatic valid Graphics/Compute fallback.

Closing the waiver requires buffer and texture runs on dedicated-Transfer hardware, paired explicit-Graphics and automatic Transfer-preferred routing, producer/readiness-topology verification, and an external profiler report for copy-engine overlap and bandwidth.

The task-graph migration is the accepted bounded renderer architecture, while strict redesign closeout remains conditional on all five explicitly recorded open criteria. See the repository's [acceptance audit](https://github.com/limztudio/NWBLot/blob/main/docs/gpu_task_graph_redesign_acceptance.md).

### Async-shadow M4 target-hardware validation

The M4 A/B harness is an explicit target-hardware validation step, not a normal headless test. It needs a Vulkan adapter with a dedicated compute-only family and a visible X11/Xwayland session. From the repository root, use the one-command launcher:

```sh
python launcher.py async-shadow-m4
```

The launcher configures the required test targets, builds both benchmarks and their cooked runtime assets, enables GPU validation, and writes a timestamped report directory under `.cozter/out/ab-results/async-shadow-m4/`. Forward runner options after `--`:

```sh
python launcher.py async-shadow-m4 -- --measure-seconds 30
```

The runner rejects a Graphics queue route as an async result, requires measured `render.async_shadow_effects_overlap`, compares the `render.frame` critical path rather than summing queues, checks fixed-scene pixels, and scans validation/ownership logs. Exit code 77 means the target has no dedicated compute family, uses the Graphics queue route, and is an environmental skip.

Pixel capture and timing run in separate processes. After 96 rendered frames, the capture process suspends new render submissions while keeping its native event loop alive; the runner waits for that marker before capture so the sync and async images use the same temporal-history phase. Adjust that point only for a focused investigation:

```sh
python launcher.py async-shadow-m4 -- --pixel-capture-frames 128
```

The runtime requests the lane by default, but M4 remains the target-driver parity and critical-path validation step. The corrected dedicated topology keeps shadow visibility, software-BVH caustics, and surfel GI in the Compute producer; hardware `dispatchRays` caustics run in the independent Graphics support packet so they do not extend that Compute critical path. Revalidate this topology and its state handoffs on target hardware before treating the rollout as accepted.

The runner's parser/statistics self-test is available without target hardware:

```sh
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg -R '^nwb_async_shadow_m4_harness_unit$' --output-on-failure
```

### Frame-lagged async-lighting target-hardware smoke

`nwb_frame_lagged_async_lighting_smoke` is an opt-in, visible-window Vulkan check for the frame-lagged async-lighting lifecycle. It needs a dedicated compute-only queue family and a usable native display; the Graphics queue route exits with code `77` (skip), rather than claiming asynchronous coverage. The target uses the transparent-multi scene and starts with lagged lighting enabled.

The build-aware launcher configures the required test targets, builds the smoke executable and cooked assets, and enables GPU validation by default:

```sh
python launcher.py frame-lagged-async-lighting
```

Forward lifecycle-runner options after `--`, for example `python launcher.py frame-lagged-async-lighting -- --transition-timeout 30`. Use `--no-gpu-validation` only when the target environment requires it.

The runner requires this accepted lifecycle: bootstrap → active history → F1 current-frame path → F1 re-bootstrap → active history. It rejects Vulkan validation errors, unresolved frame-recovery submissions, and failed/rejected history capture. Its parser/state-machine self-test does not require Vulkan:

```sh
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg -R '^nwb_frame_lagged_async_lighting_harness_unit$' --output-on-failure
```

## Testbed Asset Build

The Testbed build depends on cooked assets. When `nwb_resource_cooker` is available, the Testbed target automatically cooks assets from:

- `impl/assets`
- `CoolStuff/Testbed/assets`

The cooked output is written under the runtime `res` directory, and the cooker cache lives under `__build_obj/c/<platform>/<arch>/<domain>`.

## Launcher

The repository-level launcher configures/builds generic executable targets and discovers terminal `launch.py` workflows below `CoolStuff/`, `tests/`, and `utilities/`. A grouping directory is a router; only a terminal launcher becomes a flat root command. `python launcher.py profiles` lists the current commands.

```sh
python launcher.py run testbed --config dbg
python launcher.py run nwb_resource_cooker -- --help
python launcher.py testbed --config dbg
python launcher.py smoke transparent-multi --backend hw
python launcher.py fbx-to-nwb -- --help
python launcher.py tex-conv -- --help
python launcher.py profiles
```

`python launcher.py smoke ...` routes through `tests/launch.py` and `tests/smoke/launch.py`; the smoke launcher supplies `NWB_BUILD_TESTS=ON` if it must configure. The current A/B root commands are `async-shadow-m4`, `bindless-parity`, and `frame-lagged-async-lighting`; their captures, logs, timing tables, and reports are local under `.cozter/out/ab-results/`. Add `--with-profile` to a launcher run to build/start `nwb_logserver` and connect the application; add `--run-seconds <N>` for a bounded profiling capture.

## Test Areas

The targets in this section are configured only when `NWB_BUILD_TESTS=ON` was set during configuration.

The source tree is grouped by purpose:

- `tests/common/` holds shared entry points, fixtures, and helpers; it is not a CTest suite.
- `tests/unit/` holds deterministic subsystem, policy, and pure-Python helper tests. Its subdirectories cover global, math, ECS, scene, mesh, metascript, CSG, graphics, telemetry, and policy behavior.
- `tests/integration/` holds asset/tool, crash, log-server, filesystem/process, FBX, and texture-conversion tests.
- `tests/smoke/` holds runtime and hardware validation, including the required descriptor-buffer suite under `tests/smoke/descriptor_buffer/`.
- `tests/ab/` holds manually launched measurement workflows. It is separate from CTest and keeps result artifacts local under `.cozter/out/ab-results/`.

Common CTest target names include:

- `nwb_global_tests`
- `nwb_math_tests`
- `nwb_metascript_tests`
- `nwb_mesh_tests`
- `nwb_ecs_tests`
- `nwb_ecs_scene_tests`
- `nwb_ecs_csg_tests`
- `nwb_ecs_graphics_tests`
- `nwb_graphics_presentation_tests`
- `nwb_assets_graphics_tests`
- `nwb_descriptor_buffer_tests`
- `nwb_async_shadow_m4_harness_unit`
- `nwb_frame_lagged_async_lighting_harness_unit`
- `nwb_tex_conv_uastc_mips`
- `nwb_crash_tests`
- `nwb_telemetry_tests`
- `nwb_logserver_crash_tests`
- `nwb_testbed_window_capture_smoke`
- `nwb_texture_capture_smoke`
- `nwb_transparent_multi_capture_smoke`
- `nwb_transparent_multi_sw_capture_smoke`
- `nwb_caustic_sphere_capture_smoke`
- `nwb_skinned_caustic_capture_early_smoke`
- `nwb_skinned_caustic_capture_mid_smoke`
- `nwb_skinned_caustic_capture_late_smoke`
- `nwb_transparent_csg_capture_early_smoke`
- `nwb_csg_visible_capture_smoke`
- `nwb_csg_visible_compute_emulation_capture_smoke`
- `nwb_csg_skinned_visible_capture_smoke`
- `nwb_soft_shadow_test_smoke`
- `nwb_soft_shadow_test_sw_smoke`
- `nwb_gi_test_smoke`
- `nwb_stress_test_smoke`
- `nwb_skinning_culling_benchmark`

This is a representative subset. The smoke suite also configures additional CSG, transparency, and caustic variants, including forced software-emulation transparent-shadow and caustic executables for hardware/software producer comparison, sphere and transparent-sphere skinned CSG captures, early/mid/late capture timings, `nwb_rgd_decode_smoke`, and the `nwb_fbx_to_nwb_*` tool tests.

For interactive smoke reproduction, the repo-level launcher can build and launch named scenes:

```sh
python launcher.py smoke transparent-multi --backend hw
python launcher.py smoke soft-shadow-test --backend sw
python launcher.py smoke flicker-test --backend hw
```

Available smoke scenes include `texture`, `transparent-multi`, `transparent-csg`, `caustic-sphere`, `csg-visible`, `gi-test`, `stress-test`, `flicker-test`, and `soft-shadow-test`, with backend variants including `hw`, `sw`, and `compute` where configured. The `texture` scene generates a deterministic image, runs `tex_conv`, cooks the resulting texture asset, and captures material sampling of it. Add `--with-profile` to have the launcher build/start the log server and connect the launched app for profiling capture.

Smoke-project diagnostic overrides such as spin angles, soft-shadow light size, and GPU timing file output are parsed through `tests/smoke/smoke_environment.h`. Keep new smoke diagnostics on that helper path instead of adding fixed-size per-project environment buffers.

Smoke tests are configured only when their dependencies are available. Window-capture tests use a display resource lock and skip with code `77` in headless environments where a usable display server is unavailable.

## Cook Convergence

Linux convergence and deterministic cook checks are run by isolated two-root resource cooker invocations over `impl/assets` and `CoolStuff/Testbed/assets`.

The checks track cook success separately from byte-level determinism. This distinction matters because a cook can succeed while still producing non-identical bytes, and those are different failure modes.

The resource cooker receives:

- `--repo-root`
- one or more `--asset-root`
- `--output-directory`
- optional `--cache-directory`
- optional `--configuration`
- optional `--asset-type`

For the Testbed build, CMake invokes the cooker with both engine assets and project assets:

```sh
nwb_resource_cooker \
  --repo-root <repo> \
  --asset-root impl/assets \
  --asset-root CoolStuff/Testbed/assets \
  --output-directory <runtime>/res \
  --cache-directory <repo>/__build_obj/c/<platform>/<arch>/<domain> \
  --configuration <dbg|opt|fin>
```

For Linux convergence, invoke `__exec/linux/x64/full/<config>/resource_cooker` twice with independent output and cache roots, `--asset-root impl/assets`, `--asset-root CoolStuff/Testbed/assets`, and `--asset-type ""`. Record the success of each cook first, then compare their published bytes; a failed cook and a successful-but-byte-different pair are distinct outcomes.

Cooked graphics/runtime data is consumed from the mounted volume at runtime. Runtime graphics does not compile shader source directly; shader-language compilation stays in cook targets.

## Resource Cooker CLI

The cooker accepts:

- `--repo-root`
- `--asset-root`
- `--output-directory`
- `--cache-directory`
- `--configuration`
- `--asset-type`

`--repo-root`, at least one `--asset-root`, and `--output-directory` are required. Multiple `--asset-root` values may be supplied. The Testbed build supplies both `impl/assets` and `CoolStuff/Testbed/assets`.

When `--asset-type` is empty, the cooker runs through the registered cooker set rather than a single explicitly requested type.

## Skinning Culling Benchmark

`nwb_skinning_culling_benchmark` is a `fin`-only smoke/regression check when `tests/smoke/assets/characters/body.nwb` is present. It records GPU timing metrics and should tolerate noise-level timing deltas while still failing meaningful regressions.

Run it with:

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-fin --target nwb_skinning_culling_benchmark
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C fin -R nwb_skinning_culling_benchmark --output-on-failure
```
