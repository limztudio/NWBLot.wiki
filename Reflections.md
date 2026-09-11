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
7. Temporal accumulation and spatial filtering as configured.
8. Publication: opaque and glass radiance targets plus feedback state are committed only by accepted packets; feedback imports, frozen selectors, and accepted/discarded publication stay inside the reflection graph domain.

Material surface hooks supply RGB specular F0 and perceptual roughness. These values are packed into a dedicated G-buffer target and captured for primary glass, so reflection quality is material-driven like every other shading input.

## Screen-Miss Feedback

`screenFeedbackEnabled` lets stable, smooth Hybrid tiles bypass proven screen misses, with periodic probes re-testing the miss so a changed scene recovers. It is disabled by default: paired frame comparisons in the published benchmark did not establish a reduction beyond the predeclared practical threshold.

## Statistics

With `diagnosticsEnabled`, `RendererSystem::tryGetLatestReflectionStatistics` returns the latest completed-frame counters without waiting:

- eligible opaque/glass pixels, hardware candidates/rays/hits, screen attempts/accepted hits, and fallback pixels
- source frame, requested mode, dimensions, requested and effective budgets, queue capacity, resource generation, and the accepted submission token including physical queue/device generation

Counters describe completed traversal work; they do not establish GPU speedup. Accepted outcomes satisfy `opaquePixels + glassPixels = screenHits + hardwareHits + fallbackPixels`, and hardware rays never exceed either the effective budget or the candidate count.

## Measured Costs

The published benchmark (see `tests/smoke/REFLECTION_PERFORMANCE.md`) measured 120,748 completed GPU frame samples on a Qualcomm Adreno X2-90:

- Fewer hardware rays or screen-depth loads do not necessarily reduce total frame time; Hardware was faster than Hybrid in the qualified long-miss and productive-floor comparisons.
- Spatial filtering is a substantial quality cost in the roughness fixture (about 0.8 ms dispatch and frame difference relative to raw Hardware). Temporal-only accumulation measured near 0.06 ms dispatch; its total-frame difference is unresolved.
- Bounded secondary optical transport is the significant limitation: in the clear-volume stress scene, the hardware-reflection resolve alone averaged about 37 ms of a roughly 52 ms frame. That scene is not performance-qualified for a typical real-time budget on that adapter.

Route and filter controls stay explicit; single-adapter measurements do not change the defaults.

## Tests

- `nwb_reflection_smoke` renders the reflection fixture; `reflection_smoke.py` drives capture suites (`baseline`, `screen`, `budget`, `rough`, `temporal`, `optical`, `feedback`, `feedback-diagnostics-off`, and `all`) as CTest tests such as `nwb_reflection_capture_smoke`, with a `--require-hardware` mode for qualified adapters.
- `reflection_benchmark.py` produces the GPU-timing report used for the measured-cost evidence.
- Unit suites under `tests/unit/ecs_graphics/` cover settings validation, sampling sequences, history, statistics, feedback, the ray surface lighting contract, and the optical scene.

## Files

- `impl/ecs_render/reflection/`: settings, system, task-graph declaration, postprocess, feedback, history, sampling sequence, and statistics readback.
- `impl/assets/graphics/reflection/`: Slang compute shaders and shared constants for classify, build args, depth reduce, hardware resolve, temporal, and spatial passes.
- Frame wiring: `impl/ecs_render/renderer_frame_pipeline_graph.cpp` (with the deferred/lighting stage builders under `impl/ecs_render/deferred/`) declares the reflection domain between lighting work and composite, and the refraction resolve depends on its completion.
