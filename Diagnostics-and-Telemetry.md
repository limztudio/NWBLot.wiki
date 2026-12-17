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

A project can use `ProjectRuntimeContext.setTelemetryCapture` to request a frame graph, timing data, or both, and `setPerfCapture` with both `enabled` and `memory` set (such as `CaptureOptions::All()`) for in-process memory and timing views. The graph shows which tasks depend on each other. Timings show where the work takes time.

For the [rendering stress test](Rendering-Stress-Test), build `nwb_stress_test_smoke` in `fin`. Use the matching assets and leave validation off. Run one test at a time.

1. Choose the scene and quality settings. Use `--csg-profile waist_bands` for moving cuts.
2. Use `--require-hardware-ray-tracing` to check hardware tracing. For a separate software run, pass `--application-arg=--disable-hardware-ray-tracing`.
3. Check `result.json` for the scene, active settings, and successful presentations. A valid capture can still miss a speed target.
4. Divide successful presentations by elapsed seconds to get FPS. Use `gpu_timing.txt` to locate expensive passes. Some passes overlap, so adding their times can overstate the frame time.

## Trace a wrong pixel

Start with the first image that looks wrong. A difference in the final picture can come from an earlier pass.

| Symptom | First check | Then check |
| --- | --- | --- |
| A mesh disappears in the main view | Inspect the model, camera and [culling](Mesh-Model-and-Skinning). | Check the opaque depth and [G-buffer](Renderer-Frame-Flow). |
| The mesh draws but its shadow is missing | Check whether the light received a [shadow slot](Shadows). | Check the light capture or the [ray scene](Ray-Tracing). |
| A cut is visible but still blocks light | Compare the cut with the uncut mesh. | Inspect [CSG](CSG-and-Transparency) crossings and the transform used by the ray pass. |
| Glass bends the view but puts no light on the floor | Check the light type and the closed volume. | Check [photon emission and landings](Caustics). |
| A mirror loses an object near the edge | Read the [reflection mode](Reflections) and screen hits. | Check whether a hardware ray could run for that miss. |
| Color drags behind a moving object | Compare the current sample with reused lighting. | Check the prior depth, normal and [GI sample](Global-Illumination). |

Hold the camera fixed when comparing a material change. Move it slowly when checking a screen trace or reuse across frames. Save the first bad frame and the last good one with their settings.

## Memory use grows

Look at `perf.memoryRecords` in the telemetry report. Compare the same owner across frames. `usedBytes` and `reservedBytes` answer different questions. The heap total includes storage used by arenas, so adding those figures counts some memory twice.

1. Group records by `streamId`, `source` and `identity`. The full identity still works if `scope` shows a hash.
2. Put samples in `frameIndex` order. A null `delta` marks the first sample for that owner.
3. Compare `usedBytes` with `reservedBytes`. A growing reservation with stable use can mean the arena is keeping space for another burst of work.
4. Check `peakBasis` before comparing peaks. For `largestArena` the peak belongs to one arena. Several arenas can share the same owner.
5. Repeat a short action such as resizing a window. Check whether usage settles once the GPU finishes the old frames. For descriptor growth, inspect [pending slots](Bindless-Descriptor-Heap#read-the-heap-counters).

## The report is missing

A successful telemetry upload means the logger stored the raw stream. It still has to decode the stream and write the report. Look for the `.nwbs` stream in `telemetry/raw/` and the JSON, `.perf.csv`, and optional `.graph.dot` in `telemetry/reports/` under the configured storage root. A publication failure can leave a `.partial` staging file. Use the JSON for memory records and the CSV for timing samples.

A temporary storage failure can cause a retry. If the server saved a stream but the response was lost, a second copy can arrive. Check the stream and frame identities before adding samples together.

See [memory counters](https://github.com/limztudio/NWBLot/blob/main/docs/allocation_perf_telemetry.md) and [rules and error checks](Diagnostics-and-Invariants).
