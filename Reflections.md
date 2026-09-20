# Reflections

NWBLot renders reflections by combining hierarchical screen-space tracing with bounded hardware continuation. One graph domain produces per-frame reflection radiance for opaque surfaces and primary glass; the final composite blends that radiance with deferred lighting, AVBOIT accumulation, and the refraction resolve.

The public contract is `ReflectionSettings` in `impl/ecs_render/reflection/settings.h`, applied through `RendererSystem::setReflectionSettings`. `ValidateReflectionSettings` rejects invalid values before they reach shaders or history state. The fixture-level acceptance contract lives in `tests/smoke/REFLECTION.md`, and measured costs in `tests/smoke/REFLECTION_PERFORMANCE.md`.

## Routes

`ReflectionTraceMode` selects the route:

- `Disabled`: identity reflection outputs. No classification, tracing, filtering, or statistics work is declared.
- `ScreenSpace`: hierarchical screen tracing only.
- `Hardware`: the bounded hardware ray queue only.
- `Hybrid` (default): screen tracing first; unresolved or uncertain screen samples continue through hardware.

Route selection is per frame and does not change device capability reporting. When hardware preparation is not ready, the graph dispatches its prepared fallback pipeline while retaining the declared resource set, and logs the substitution once.

## Settings

Notable `ReflectionSettings` fields:

- `temporalEnabled` with `temporalMaxSamples` (default 16): strict static-scene accumulation, not motion reprojection. It requires trusted, unchanged view, content, and settings.
- `spatialFilterEnabled` with `spatialRadius` (default 2): filtering runs separately from temporal accumulation.
- `roughnessCutoff` (default 0.8): very rough pixels are excluded.
- `maxHardwareRaysPerFrame` (default 262144): bounds the hardware ray queue storage.
- `maxOpticalQueries`: total scene queries per admitted path, including optional initial-medium discovery.
- `screenMaxSteps`, `screenThickness`, `screenConfidenceThreshold`, `screenEdgeFade`: screen traversal depth, world-space surface uncertainty, acceptance confidence, and viewport-edge fade.
- `maxRayDistance`, `distanceFadeStart`: world-space reflected path limits and fade.
- `environmentTop`, `environmentBottom`: linear HDR radiance for ordinary exterior misses. Unresolved optical paths retain only accumulated radiance.
- `samplingSeed`: deterministic sampling seed.
- `debugView` selects `TraceSource` or `Confidence` visualizations; `diagnosticsEnabled` enables completed-frame statistics.

## Frame Work

The reflection graph domain (`DeclareReflectionTasks` in `impl/ecs_render/reflection/task_graph_reflection.cpp`) declares:

1. Depth hierarchy: a min/max visible-depth pyramid in `RG32_FLOAT` (`RGBA32_FLOAT` when the format query rejects RG32 for a required use; neither means the feature fails closed). Mip zero conservatively bounds a 3x3 neighborhood of camera depth samples; coarser levels shrink both bounds and preserve odd-sized edge coverage. A ray skips a cell when its depth interval is disjoint from the cell's visible-depth interval, including when tracing back toward the camera.
2. Classification: eligible opaque and glass pixels from the G-buffer and primary-glass capture, split into screen candidates and hardware candidates. Hardware queue storage, counters, and indirect argument buffers are sized by the configured budget.
3. Build arguments: an indirect pass derives dispatch dimensions from the live counters.
4. Hardware resolve: bounded continuation for screen misses. Actual rays equal the minimum of candidates and effective budget, including on warm-up frames. A zero budget keeps candidate classification truthful without issuing rays.
5. Screen trace: hierarchical traversal with world-space tangent-plane validation against exact camera depth, thickness-based acceptance, and a confidence threshold. Provisional wall-mirror color at a candidate is not an accepted hit until it meets confidence.
6. Optical transport: a reflected path that enters an authored optical volume traces bounded secondary transmission (entry/exit, absorption over traveled distance, Fresnel) within `maxOpticalQueries`.
7. Temporal accumulation and spatial filtering as configured. `TemporalTask::record` (`impl/ecs_render/reflection/task_graph_postprocess.cpp`) resolves the late hardware-readiness/history outcome and returns before render-pass termination, binding, push constants, timing, or dispatch when history is not reusable or `temporalMaxSamples` is 1. Classification and hardware resolve already populated the current bank; the graph task, resource declarations, reservation, and accepted/discarded callbacks stay intact, so accepted frames still publish the correct bank and sample sequence. The spatial kernel (`impl/assets/graphics/reflection/spatial_cs.slang`) first loads each in-bounds pixel's radiance/specular/depth eligibility inputs, then a workgroup-wide flag selects the path: uniformly ineligible tiles copy source values without halo, position, or normal loads, while active tiles reuse eligibility inputs and populate disjoint center/halo cache entries before the existing bilateral filter. Radius-zero, alpha, finite-value, roughness, and F0 rules are unchanged.
8. Publication: opaque and glass radiance targets plus feedback state are committed only by accepted packets; feedback imports, frozen selectors, and accepted/discarded publication stay inside the reflection graph domain.

Scene metadata uploads are reused across unchanged frames. `impl/ecs_render/raytrace/optical_scene_upload.*` preserves an immutable CPU payload only after an exact comparison of every header and instance byte, and `impl/ecs_render/raytrace/task_graph_optical_scene_upload.*` with the buffer-bound `RayTracingOpticalUploadState` imports the accepted writer completion with zero upload tasks and zero graph upload blobs when the payload is unchanged. `ReflectionFrameSnapshot::hasHardwareWork()` (hardware enabled and `maxHardwareRays > 0`) gates the shared scene import on both the task-declaration and frame scene-import boundaries, so a zero hardware-ray budget declares no hardware consumer.

Material surface hooks supply RGB specular F0 and perceptual roughness. These values are packed into a dedicated G-buffer target and captured for primary glass, so reflection quality is material-driven like every other shading input.

## Screen-Miss Feedback

`screenFeedbackEnabled` lets stable, smooth Hybrid tiles bypass proven screen misses, with periodic probes re-testing the miss so a changed scene recovers. It is disabled by default: paired frame comparisons in the published benchmark did not establish a reduction beyond the predeclared practical threshold.

## Statistics

With `diagnosticsEnabled`, `RendererSystem::tryGetLatestReflectionStatistics` returns the latest completed-frame counters without waiting:

- eligible opaque/glass pixels, hardware candidates/rays/hits, screen attempts/accepted hits, and fallback pixels
- source frame, requested mode, dimensions, requested and effective budgets, queue capacity, resource generation, and the accepted submission token including physical queue/device generation

Counters describe completed traversal work; they do not establish GPU speedup. Accepted outcomes satisfy `opaquePixels + glassPixels = screenHits + hardwareHits + fallbackPixels`, and hardware rays never exceed either the effective budget or the candidate count.

## Measured Costs

The published benchmark (see `tests/smoke/REFLECTION_PERFORMANCE.md`) measured 120,748 completed GPU frame samples on a Qualcomm Adreno X2-90. The September 12, 2026 deferred-appearance optimization was rejected and removed (see `tests/smoke/REFLECTION_OPTICAL_EXPERIMENT.md`): it passed scoped correctness checks but the fixed 16-trial experiment did not establish a useful GPU-time reduction, so the existing reflection implementation and defaults remain. Follow-on renderer optimization work is recorded stepwise in `tests/smoke/RENDERER_OPTIMIZATION_STEPS.md`, with frozen two-build A/B campaigns, paired full-frame inference, and control-equivalence checks; rejected candidates are restored and documented rather than discarded:

- Fewer hardware rays or screen-depth loads do not necessarily reduce total frame time; Hardware was faster than Hybrid in the qualified long-miss and productive-floor comparisons.
- Spatial filtering is a substantial quality cost in the roughness fixture (about 0.8 ms dispatch and frame difference relative to raw Hardware). Temporal-only accumulation measured near 0.06 ms dispatch; its total-frame difference is unresolved.
- Bounded secondary optical transport is the significant limitation: in the clear-volume stress scene, the hardware-reflection resolve alone averaged about 37 ms of a roughly 52 ms frame. That scene is not performance-qualified for a typical real-time budget on that adapter.
- The current-pose optical bounds step publishes skinning-computed per-meshlet AABB partials reduced into a skinning-owned bounds resource, transformed with the exact TLAS snapshot into GPU-resolved optical metadata. Unchanged accepted poses reuse local bounds; accepted skinned bounds also feed hardware optical traversal. Open character geometry keeps its explicit unsupported-path termination: unsupported-path and exterior-eligible ratios are reported in stress diagnostics, and unresolved optical paths retain only accumulated radiance.
- A frozen-scene Unspecified-boundary specialization (`ECSRender_ReflectionUnspecifiedOpticalHardware`) omits closed-medium stacks and bootstrap event sorting arrays while keeping ray queries, material reconstruction, alpha handling, unsupported-policy termination, and query/event limits. Any transparent ClosedNested, ClosedPriority, or unknown policy selects the general shader; missing snapshots stay conservative. It is a compiler specialization, not an exterior-ray shortcut.
- The reflection spatial kernel (`spatial_cs.slang`) accumulates in half precision matching its RGBA16F transport, preserving HDR range; the change is a correctness fix with native parity coverage, not a claimed speedup.

Route and filter controls stay explicit; single-adapter measurements do not change the defaults.

## Tests

- `nwb_reflection_smoke` renders the reflection fixture; `reflection_smoke.py` drives capture suites (`baseline`, `screen`, `budget`, `rough`, `temporal`, `optical`, `feedback`, `feedback-diagnostics-off`, and `all`) as CTest tests such as `nwb_reflection_capture_smoke`, with a `--require-hardware` mode for qualified adapters.
- `reflection_benchmark.py` produces the GPU-timing report used for the measured-cost evidence.
- Unit suites under `tests/unit/ecs_graphics/` cover settings validation, sampling sequences, history, statistics, feedback, the ray surface lighting contract, and the optical scene, including the temporal-omission contract/history tests, the zero-budget behavior test, and the optical-upload lifecycle/graph-declaration tests (`optical_scene_upload_tests.cpp`).
- `tests/smoke/reflection_kernel` (`nwb_reflection_kernel_tests`) compiles the actual authored depth/spatial kernels through the production shader cooker and runs validation-enabled native dispatch/readback against a frozen pre-change reference, including copy/alpha/zero-value checks and partial-group coverage. The spatial oracle is `tests/smoke/reflection_kernel/reference/spatial_cs.slang`, frozen at the pre-change production text (contract in `tests/smoke/reflection_kernel/reference/README.md`): it carries no `NWB_REFLECTION_SPATIAL_RADIUS` specialization and keeps float4 radiance/specular tiles, while the production kernel adds the radius specialization with half4 color caches plus the tile-eligibility flag. The fixture always compiles the reference on the dynamic radius-zero path and compares every radius variant (1..3) against it; frozen references are immutable to style/optimization sweeps and change only through an explicit reference-contract update. A second oracle, `tests/smoke/reflection_kernel/reference/classify_cs.slang` (frozen from `e3f8c9a39`, CRLF SHA-256 `27cffd1a03e54fe8115bcab5e6a26512e71be43bb0a4ed7a551ac5c09c37fb3f`), pins the production classifier after two rejected scheduling experiments (surface-parallel two-surface grouping; retained-group constant-surface calls with shared feedback acquisition): `ClassifyPreservesOutputsFeedbackAndCanonicalQueueBlocks` compares candidate against reference on both surfaces, counters, feedback, queue budgets, and canonical per-tile candidate order across extents, modes, budgets, feedback states, and probe indices, while workgroup reservation order may differ as atomic scheduling permits. Rejected scheduler work is recorded in `docs/stress_performance_review_20260919.md`; neither classifier variant is retained and the production shader is restored byte for byte.
- `nwb_reflection_temporal_omission_smoke` with `nwb_reflection_temporal_omission_analysis_unit` proves the cap-one frame issues zero temporal ranges while reusable history keeps normal temporal coverage; it checks every finalized timing report and freezes sources, executable dependencies, and authored resources for both launches.
- `tests/smoke/raytrace/optical_scene_upload_reuse_tests.cpp` (`nwb_raytrace_tests`) proves unchanged accepted scenes remove the persistent payload allocation, graph payload copy, and physical upload with native scene-owner submission, exact-byte readback after rejection, and reversion/replacement/invalidation cases.
- `tests/smoke/renderer_ab_benchmark.py` with `tests/integration/renderer_ab_benchmark_tests.py` is the reusable frozen baseline/candidate benchmark (explicit executables, separate runtime trees, SHA256 source manifests, shared logserver, balanced AB/BA blocks, completed-sample normalization, publication-skew bound, and control-equivalence gates).

## Files

- `impl/ecs_render/reflection/`: settings, system (including `ReflectionFrameSnapshot::hasHardwareWork()`), task-graph declaration, postprocess (including the temporal-omission early return), feedback, history, sampling sequence, and statistics readback.
- `impl/ecs_render/raytrace/optical_scene_upload.*` and `task_graph_optical_scene_upload.*`: exact-byte immutable payload preflight, buffer-bound accepted-upload residency (`RayTracingOpticalUploadState`), and the zero-upload reuse import used by the shared scene-import boundary.
- `impl/assets/graphics/reflection/`: Slang compute shaders and shared constants for classify, build args, depth reduce, hardware resolve, temporal, and spatial passes.
- Frame wiring: `impl/ecs_render/renderer_frame_pipeline_graph.cpp` (with the deferred/lighting stage builders under `impl/ecs_render/deferred/`) declares the reflection domain between lighting work and composite, and the refraction resolve depends on its completion.
