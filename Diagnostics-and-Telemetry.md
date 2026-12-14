# Logs and measurements

Start with one question. Does the app fail to start, draw the wrong image, or take too long to show a frame? Each problem needs a different check.

## The app stops at startup

Run Testbed from the repository root. This command starts a log server and limits the run to 30 seconds. Use `python3` on Linux.

```sh
python -m launcher testbed --config dbg --with-profile --run-seconds 30
```

Read the first error and the lines just above it. Check the runtime folder, the `res` folder, and the [selected graphics device](Graphics-Device-Selection). A failure to open a volume can cause many missing asset messages.

If the log shows hashes where you expect names, check for matching `.namesym` files. The [name symbol target](https://github.com/limztudio/NWBLot/blob/main/tests/name_symbols/CMakeLists.txt) can collect names and place these files beside the matching programs.

## The image looks wrong

Use a debug build with Vulkan validation installed.

```sh
python -m launcher testbed --config dbg --gpudbg
```

Check the log for `Loader: GPU debug validation enabled`. Keep the camera and scene fixed while you compare images. A [scene test](https://github.com/limztudio/NWBLot/tree/main/tests/smoke) gives you a small case to repeat.

If the device stops responding, check the crash package for `gpu_crash.txt`. Drivers with extra crash support can also produce `gpu_crash.rgd` or `gpu_crash.nv-gpudmp`. Keep the log and the matching executable with the report.

## A frame takes too long

A project can use `ProjectRuntimeContext.setTelemetryCapture` to request a frame graph, timing data, or both. The graph shows which tasks depend on each other. Timings show where the work takes time.

For the [rendering stress test](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/stress_timing_smoke.py), build `nwb_stress_test_smoke` in `fin`. Use the matching assets and leave validation off. Run one test at a time.

1. Choose the scene and quality settings. Use `--csg-profile waist_bands` for moving cuts.
2. Use `--require-hardware-ray-tracing` to check hardware tracing. For a separate software run, pass `--application-arg=--disable-hardware-ray-tracing`.
3. Check `result.json` for the scene, active settings, and successful presentations. A valid capture can still miss a speed target.
4. Divide successful presentations by elapsed seconds to get FPS. Use `gpu_timing.txt` to locate expensive passes. Some passes overlap, so adding their times can overstate the frame time.

## Memory use grows

Look at `perf.memoryRecords` in the telemetry report. Compare the same owner across frames. `usedBytes` and `reservedBytes` answer different questions. The heap total includes storage used by arenas, so adding those figures counts some memory twice.

See [memory counters](https://github.com/limztudio/NWBLot/blob/main/docs/allocation_perf_telemetry.md) and [rules and error checks](Diagnostics-and-Invariants).
