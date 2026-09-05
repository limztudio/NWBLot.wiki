# Diagnostics and Telemetry

NWBLot diagnostics cover logging, crash packaging, GPU crash reports, telemetry capture, frame graph capture, and smoke/regression output. Diagnostics are runtime features, not just test helpers.

## Logging

Engine tools and runtime executables use the logger client/server system where available. Standalone logger support exists for tools and non-server runs.

Important expectations:

- tools should use `NWB_LOGGER_*` APIs where practical
- non-interactive tools should avoid ad hoc console output for engine diagnostics
- logger macros support format-checked formatted calls
- logger macros also support single-argument raw message calls

The loader can attach telemetry upload through the logger client. Smoke tests may launch a log server when the target exists, or run with `--no-logserver`.

## Name Symbols

Optimized and final builds can emit `.namesym` sidecars so hash-style `Name` debug tokens can be decoded back to readable strings. `NWB_BUILDMODE` installs the runtime name-symbol registry and writes a sidecar on normal executable shutdown. The on-demand `nwb_namesym` target drives a separate build-mode preset, runs a headless resource-cooker workload and selected graceful window-capture workloads, then copies sidecars such as `resource_cooker.namesym` and `testbed.namesym` next to the normal configuration outputs.

Name-symbol resolution is server-owned in the current logger flow. The log server loads sidecars from its executable directory at startup and decodes hash tokens as it formats incoming log lines. The logger client should not load or upload its own name-symbol table in normal operation; if a client cannot see a sidecar, `Name::c_str()` falls back to hash text in optimized/final builds.

## Crash Capture

The loader installs crash capture before command-line parsing and logging setup. Early install means failures during startup can still produce a package.

Crash packages can include:

- process crash data
- runtime metadata
- GPU debug metadata
- GPU crash text report
- AMD Radeon GPU Detective dump
- NVIDIA Aftermath dump
- Vulkan device fault details

The crash path should always emit at least a minimal `gpu_crash.txt` when GPU crash capture is invoked, even if richer vendor diagnostics are unavailable.

### Log Server Crash Retention

After each crash upload, the log server applies independent retention to the extracted packages, raw uploaded archives, and invalid archives. The defaults retain 256 extracted packages, 256 raw archives, and 64 invalid archives. Operators can override those caps with `--crash-retain-packages`, `--crash-retain-raw`, and `--crash-retain-invalid`; setting an individual cap to `0` disables pruning for that category.

## GPU Crash Dumps

Vendor dump package names:

- AMD RGD/device-fault bytes: `gpu_crash.rgd`
- NVIDIA Aftermath: `gpu_crash.nv-gpudmp`
- text report: `gpu_crash.txt`

Device-lost handling captures the crash before debug-trapping error logs.

## GPU Crash Markers

The Vulkan backend has marker paths for:

- NVIDIA diagnostic checkpoints
- AMD buffer-marker breadcrumbs
- internal marker tracking

Crash reports bound marker and report data to fixed arenas so one deep or noisy marker sequence cannot exhaust diagnostic memory.

## Telemetry Capture

The frame owns telemetry capture and upload plumbing. `ProjectRuntimeContext` exposes:

- `setTelemetryCapture`
- `flushTelemetryUpload`

Telemetry capture options can include:

- disabled capture
- frame graph only
- perf only
- all events

Telemetry events include text logs, diagnostics, frame graph frames, perf frames, and memory frames depending on capture flags.

The logger-side telemetry report emits a stable `events` map for the contiguous core event kinds through `memoryFrame`, including zero-count kinds. Unrecognized kinds are bucketed as `unknown`. When adding a telemetry event kind, update the report mapping and its final counted kind so uploaded JSON stays complete and forward-compatible.

## Perf And GPU Timing

Perf capture can be enabled independently from telemetry upload. `ProjectRuntimeContext::setPerfCapture(Core::Perf::CaptureOptions::GpuTimingOnly())` enables the perf-session sink and the graphics GPU query recorder, and `ProjectRuntimeContext::gpuTimingView()` exposes the read-only timing view to project code.

Renderer command recording publishes per-pass GPU scopes such as shadow visibility, caustic photons, caustic resolve, surfel GI spawn/age-free/hash-build/trace/resolve/upsample, deferred lighting, material draws, CSG work, and AVBOIT passes. GPU timing is asynchronous: the visible timing window reflects previously collected query results rather than the work submitted later in the same project update.

The compiled GPU task graph owns a timing ticket for every timed packet. Packet count and physical-queue placement are compiler results: compatible work may serialize on Graphics when no dedicated queue exists, while a dedicated topology can expose independent Graphics/Compute work and AVBOIT packet boundaries. The `render.frame` transaction begins with the graph's frame work and publishes only after the terminal presentation packet is accepted, so it measures a critical path rather than a sum of queue durations. The dedicated path also reports `render.async_prefix`, `render.async_shadow`, `render.async_effects`, and `render.async_final`; where timestamp domains support it, `render.async_shadow_effects_overlap` is a measured intersection rather than a schedule estimate.

If a later frame packet is rejected after a frame begin was accepted, a frame-recovery submission retires the begun timestamp without publishing a partial `render.frame` sample. If that recovery cannot be accepted, the renderer requests device recreation rather than reusing incomplete state. This makes timing match the accepted-submission boundary and prevents query leakage.

GPU timing ownership follows the packet transaction. `GpuTimingSubmissionTicket` prepares scopes before native submission, confirms them only after a valid queue token, and discards or quarantines affected query ownership when the submission path fails. This remains safe when independent packets enter native submission concurrently because timing resolution is part of the serialized graph-publication tail. The implementation is separated into recorder/public API (`gpu_timing.*`), accumulation (`gpu_timing_accumulator.cpp`), listener delivery (`gpu_timing_listener.cpp`), and submission-token handling (`gpu_timing_submission.cpp`).

`RendererSystem` prewarms query reservations for its common GPU timing scopes during resource validation. Failure to prepare a reservation is non-fatal and is reported as a warning, but that scope may skip samples until query storage is available.

Smoke projects use `GpuPassTimingProbe` to fold per-pass GPU timing over short intervals and log average/min/max milliseconds per scope. When `NWB_GPU_TIMING_FILE` is set, the probe reads it through the shared smoke environment helper and appends the same interval report to that file so GUI smoke runs can be profiled by an automated harness without scraping the log-server window. Transparent multi, skinned caustic, GI, and stress smoke projects opt into this path so caustic photon, caustic resolve, surfel GI, shadow, and skinning costs are visible in runtime logs or the optional timing file.

Readable optimized/final GPU timing scope names depend on the log server having the matching `.namesym` sidecars loaded. Without those sidecars, the timing report still exists but scope tokens remain hash text.

For small shader-side A/B changes, compare the target scope against unrelated control scopes in the same run and treat changes within the control drift band as below the measurement floor.

### Manual GPU A/B Captures

Reproducible renderer experiments live under `tests/ab/`, separate from the CTest suite. Keep only independently runnable launcher workflows in the tree; captures, logs, timing tables, diff images, and result summaries stay local under `.cozter/out/ab-results/`. Capture both arms from the same source revision, use a namesym-enabled log server when readable optimized timing scopes are needed, and compare the changed scope with unrelated controls. A fold-decimated zero sample is not a performance result; report it separately instead of treating a sparse whole-frame number as confirmation.

The async-shadow M4 harness pairs `nwb_async_shadow_m4_sync_benchmark` with `nwb_async_shadow_m4_async_benchmark` on a fixed-yaw stress scene. It refuses a Graphics queue route as an async result, requires a dedicated compute-only family, checks packet scopes and measured overlap, compares the `render.frame` median critical path, captures pixel parity, and rejects Vulkan/ownership diagnostics. It writes JSON and Markdown evidence; exit code 77 means the target lacks a dedicated compute family and is an environmental skip. See [Build and Verification](Build-and-Verification) for invocation.

## Frame Graph

`Core::Telemetry::FrameGraphRegistry` owns frame graph contributors. `RendererSystem` implements `IFrameGraphContributor`, and Testbed registers it with the context frame graph registry after creating the world.

On world destruction, Testbed unregisters the renderer contributor before clearing the world.

## Smoke Test Diagnostics

Window capture smoke tests can validate:

- captured image exists
- expected output dimensions
- expected visible content
- expected transparent content
- expected CSG content
- expected caustic content
- expected log message
- rejected log message

Examples:

- compute-emulated CSG smoke expects a log message indicating `CS + PS` was selected by compiling a mesh shader for compute emulation
- transparent CSG smoke rejects `[ERROR]` and shader resolution failures
- caustic smoke tests reject `[ERROR]` and shader resolution failures while reporting per-pass GPU timing when perf capture is enabled
- GI and stress smoke tests report surfel GI timing scopes; the stress scene uses a moving mixed transparent/opaque skinned crowd inside colored walls to exercise motion, shadow, and surfel convergence together
- Testbed smoke captures `testbed_window_capture.bmp`

## Testbed Startup Log

Each Testbed run writes a timestamped startup log under the runtime output directory:

```text
__exec/<platform>/<arch>/full/<config>/testbed_<timestamp>.log
```

These logs are local, per-run, untracked artifacts, so the exact filename changes every run. The startup log records the selected Vulkan adapter and the renderer feature paths active for that run. See [Testbed](Testbed) and [Platform and GPU Support](Platform-and-GPU-Support).
