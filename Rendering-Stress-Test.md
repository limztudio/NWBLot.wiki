# Rendering stress test

Use this scene to check whether several effects work together. For an isolated problem, start with a [smaller scene test](Build-and-Verification#test-software-ray-tracing). The Stress mode in [Testbed](Testbed) tests physics and uses a different scene.

## What the camera sees

The window is 1280 × 900. Two rows contain ten glass bodies and ten opaque bodies. The timing harness holds the bodies at a fixed yaw by default. Pass `--animate` to rotate them with elapsed time. The glass model has five closed parts so a ray can enter and leave each part. A colored enclosure makes bounced light easier to see. Directional and point lights illuminate the scene.

The `waist_bands` profile moves two box cutters across the bodies. The [CSG](CSG-and-Transparency) test should report 25 scene instances, 20 cut receivers and 10 refractive targets. Check a populated frame. An early frame can have an empty lighting pass while resources load.

| Look at | What to check |
| --- | --- |
| Cut lines | The visible cut and its [shadow](Shadows) should move together. Inspect the soft edge and the light transmitted through glass. |
| Floor and walls | [GI](Global-Illumination) spreads color beyond the direct light. [Caustics](Caustics) add smaller bright patterns where light gathers. |
| Glass | A [reflection](Reflections) follows the view on the outside. [Refraction](Refraction) bends the view of the scene behind it. Check the order where bodies overlap. |
| Frame edges | A screen trace may lose a surface as it leaves the image. Check the [ray path](Ray-Tracing) before calling this a missing mesh. |

## Build the scene

This PowerShell example uses Windows ARM64. Run it from the repository root. For Windows x64 use `--arch x64`, `windows-clang` for the build folder and `windows/x64` for the executable path.

```powershell
python -m launcher build nwb_stress_test_smoke --arch arm64 --config fin -D NWB_BUILD_TESTS=ON
```

Use the executable and cooked runtime from the same build. Close other copies. Leave validation and profiling layers off for timing. Check the [device selection](Graphics-Device-Selection) in each log.

## Compare hardware and software

These commands keep the same quality settings for both runs. They use a full photon grid, three transparent shadow samples, half-size shadow and GI grids, and a fresh light capture each frame on the software path. The commands retain the [direct Stress program](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/subsystems/stress_test_subsystem.adhd) defaults of up to 16 GI rays per update at a three-frame trace interval, up to eight reflection optical queries and a 0.20 minimum Hybrid hardware reflection weight.

```powershell
$stress = @(
    '--executable', '__exec/windows/arm64/full/fin/stress_test_smoke.exe',
    '--working-directory', '__cmake/build/windows-clang-arm64/Testing/skinning_culling_benchmark_runtime/fin',
    '--no-logserver', '--timeout', '300', '--animate',
    '--characters-per-class', '10', '--csg-profile', 'waist_bands',
    '--shadow-transparent-sampling', 'reference_three',
    '--shadow-receiver-resolution', 'half',
    '--surfel-gi-resolve-resolution', 'half',
    '--software-shadow-backend', 'automatic',
    '--software-shadow-coverage', 'reference',
    '--software-shadow-blocker-search', 'reference_grid9',
    '--software-shadow-capture-cadence', 'every_frame',
    '--caustic-photon-grid-divisor', '1',
    '--reflection-screen-steps', '96'
)
python -B tests/smoke/stress_timing_smoke.py @stress --require-hardware-ray-tracing
python -B tests/smoke/stress_timing_smoke.py @stress --application-arg=--disable-hardware-ray-tracing
```

Run the first test on a device with hardware ray queries. Before the first measured interval, the harness checks [dispatch and resolve messages](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/stress_presentation_evidence.py) for hardware shadows, caustics, GI, reflections and refraction. A hardware reflection pass can still have no rays to trace. Use a separate run with `--reflection-diagnostics` to verify that it issued hardware queries. The second process disables hardware tracing before device creation. Its [BVH](BVH) searches can still run on the same GPU. Check the software shadow, photon, GI and screen-space messages in that log.

The harness prints a fresh output folder for each run. If you pass `--output-directory`, use a new folder outside the executable, runtime and script folders. Keep the program and its assets unchanged while the test runs.

## Read the result

| File | Check |
| --- | --- |
| `launch.json` | The executable, working folder and requested settings |
| `runtime.log` | Selected device, active effects, warnings and completed presentation intervals |
| `result.json` | Scene, motion, applied quality settings, `capture_validated`, `measurement` and `performance_target` |
| `gpu_timing.txt` | Cost of individual passes when timing data is available. Some work overlaps. |
| `failure.json` | Details if the harness rejects the run |

The [timer](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/stress_timing_smoke.py) skips five seconds of warmup and requires at least 30 seconds of measured wall time. The longer timeout also allows for startup. Divide accepted native presentations by the measured seconds. Use the total counts. Short intervals may cover different lengths of time.

To enforce a speed goal, add `--minimum-fps 120` to each Python test command. The check requires **more than 120 FPS**. Exactly 120 fails. Ten or fewer intervals with any successful presentations make the check inconclusive. A valid capture alone does not establish that a speed goal passed.

For a separate investigation, omit the speed goal and add `--cpu-diagnostics` or `--reflection-diagnostics`. These runs help locate work. They cannot qualify a timing result. See [logs and measurements](Diagnostics-and-Telemetry) and the [reference settings](https://github.com/limztudio/NWBLot/blob/main/docs/stress_rendering_performance.md).
