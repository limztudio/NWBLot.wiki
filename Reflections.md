# Reflections

A mirror can show an object behind the camera. A screen search can only find surfaces in the camera image. A hardware ray can find other surfaces in the ray scene. The default mode uses both sources.

The renderer produces two colors for a camera pixel. One belongs to the opaque surface. The other belongs to the main glass surface, if present. [Refraction](Refraction) can use the first color as part of the background. The [final composite](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/composite_cs.adhd) adds the second to the light coming through the glass.

[Trace modes](#choose-a-mode) · [Pixel example](#follow-one-pixel) · [Quality and cost](#tune-the-cost) · [Missing reflections](#check-a-missing-reflection)

## Choose a mode

Set `ReflectionSettings.traceMode` and call [`RendererSystem::setReflectionSettings`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/module.adhd). Check the return value. The [validator](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/settings.adhd) rejects bad values before the renderer uses them.

| `ReflectionTraceMode` | Search | When hardware work cannot run |
| --- | --- | --- |
| `Disabled` | Skip reflection tasks and statistics. | No added reflection. |
| `ScreenSpace` | Search visible depth and sample the lit image. | The screen result still works. |
| `Hardware` | Send eligible samples to the ray queue. | The surface keeps its environment fallback. This mode does no screen search. |
| `Hybrid` (default) | Search the screen first. Queue misses and weak matches. | The surface keeps its screen estimate or environment color. |

On a software [ray tracing](Ray-Tracing) device, use `ScreenSpace` or `Hybrid` for visible reflections. The software [BVH](BVH) used for lighting does not trace off-screen reflection rays. Check [feature selection](Renderer-Feature-Paths) separately from the requested mode.

This ADHD example allows up to 65,536 hardware paths per frame. All other controls keep their defaults.

```text
b8 ConfigureMirror(mut RendererSystem renderer){
    ReflectionSettings settings = ReflectionSettings();
    settings.traceMode = ReflectionTraceMode::Hybrid;
    settings.maxHardwareRaysPerFrame = 65536u;
    return renderer.setReflectionSettings(settings);
}
```

## Set up the surface

A material supplies **F0**, the fraction of red, green and blue light it reflects when viewed straight on. Perceptual roughness controls how widely it spreads the reflection. A low value makes a sharp image. A nonzero value can give a grainy result from a single sample.

In an opaque [material hook](Shader-and-Material-System), this call gives a surface a bright, smooth reflection.

```text
NwbSetMeshSurfaceReflection(surface, VectorHalf(0.95h, 0.95h, 0.95h, 0.0h), 0.0h);
```

The [surface helper](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/mesh/surface.adhd) clamps F0 and roughness to 0 through 1. Invalid F0 becomes zero. Invalid roughness becomes one. Opaque draws store RGB F0 and roughness together in the G-buffer.

[Surface loading](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/common.adhd) handles glass separately. It reads the primary glass normal, depth and index of refraction (IOR). It requires a finite IOR above 1.0001, clamps it to 4 and derives F0 from `((IOR - 1) / (IOR + 1))²`. The trace uses a smooth glass surface. At IOR 1.5 the straight-on reflection is about 4%. Look at a shallow angle to see a stronger reflection. When reflections stay on, [the glass capture](Refraction#choose-the-camera-path) can still supply the normal and depth with camera refraction off.

## Follow one pixel

The [reflection tasks](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/reflection_graph_tasks.adhd) run after lighting. Classification performs the screen search. Hardware work reads the queue that classification writes. The postprocess runs before the final optical composite.

1. Load the surface position, normal and material. Ignore invalid samples and surfaces with no positive F0. Move the ray origin slightly off the surface to avoid hitting it again.
2. Reflect the view ray around the normal. For rough opaque surfaces, sample a distribution of tiny surface slopes called GGX. The sample depends on the pixel, sample index and seed. Use the viewing angle to weight the reflected light.
3. Start with the environment color for that direction. Trace only if roughness is at or below the cutoff and the origin offset is less than the maximum ray distance.
4. In a screen mode, search the depth image. Blend a returned color with the environment using its confidence. A confident hit finishes the sample.
5. In a hardware mode, queue eligible samples that still need a result. Each admitted ray can replace the initial estimate. A sample beyond the budget keeps its estimate.
6. Filter eligible rough opaque samples. Keep the glass output separate. Store RGB light and a source code in alpha so the debug view can show which result was used.

### How a screen hit is checked

The [depth pass](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/depth_reduce_cs.adhd) builds a chain of smaller images. Each cell stores the bounds of `1 - depth` in its area. The first level covers a 3 × 3 neighborhood. Later levels include the edge row or column even when the size is odd. The [target builder](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/reflection_resources_and_pipelines.adhd) tries `RG16_FLOAT`, `RG32_FLOAT`, and then `RGBA32_FLOAT`. Preparation fails if none supports texture reads and shader stores.

The [screen search](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/screen_trace.adhd) clips the ray to the view. It skips a whole cell if the ray's depth range misses that cell's range. This works for rays that travel toward the camera too. Where the ranges overlap, it can inspect a finer level.

At a possible hit the shader checks exact camera depth. It intersects the ray with the plane through the surface point along the local normal. The remaining error must be smaller than `screenThickness` in world units. The edge of the image, a grazing angle, poor alignment and distance can reduce confidence. A back face has confidence at most 0.5.

For example, at confidence 0.6 the estimate mixes 60% screen color with 40% environment color before applying the surface weight. This counts as a screen return. With the default threshold of 0.8 it does **not** count as a screen hit. Hybrid can still send it to hardware.

### How the hardware queue works

The [classifier](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/classify_cs.adhd) works on 8 × 8 tiles. The usual route classifies opaque and glass surfaces into separate queues. The glass resolve can run on async compute. When diagnostics or feedback writes are active, both surfaces share one queue. Each entry uses 32 bits. Glass entries add the full image pixel count to the pixel index.

The [queue size calculation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/push_constants.adhd) asks for the smaller of the configured ray limit and twice the pixel count. It reserves at least one slot even for a zero budget. An existing larger allocation can be reused. The effective ray limit stays at or below the requested budget and the available capacity.

[Indirect arguments](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/build_args_cs.adhd) come from GPU counters. For one queue on a ready hardware path, 100,000 candidates and a budget of 65,536 admit at most 65,536 rays. The remaining 34,464 keep the classified result. A zero budget lets a hardware-capable classifier count candidates while sending zero rays. [Frame preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/frame_snapshot.adhd) skips the reflection hardware scene import when no rays can run.

- Opaque-only work can use a simple closest-hit shader.
- For optical work without CSG, a fast shader can handle simple rays and collect the rest for the full optical shader. This split requires both pipelines and the second argument builder to be ready.
- With admitted [CSG](CSG-and-Transparency) on the split path, one ordered compute chain runs fast trace, optical certification, streaming trace, deferred trace and shading. The graph regenerates the indirect arguments between stages from the admitted queue and its continuation counters.
- When hardware preparation fails late, the graph skips the hardware dispatch. Classification has already produced a usable image. A mode request alone does not prove that a ray ran.

## When a reflected ray crosses glass

An object can appear **through glass inside a mirror**. This is a separate problem from the glass directly in front of the camera. The [hardware resolver](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/resolve_hw_cs.adhd) can follow a ray through several declared media. Each medium describes what the light travels through.

| `OpticalBoundaryMode` | Meaning for the [optical walker](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/optical_transport.adhd) |
| --- | --- |
| `Unspecified` | No promise of a closed interior. Ordinary transparent surfaces can use coverage. A path that needs an unsupported volume ends. |
| `ClosedNested` | A sealed solid with outward faces and uniform optical properties. Boundaries enter and leave in nested order. |
| `ClosedPriority` | Closed volumes may overlap. The highest `opticalMediumPriority` wins. The smallest full entity ID breaks ties. |

`opticalVolumePriority` has a different job. It chooses the representative of an [exact duplicate](Refraction#exact-duplicates). Set the boundary mode only when the mesh and material meet its requirements. A sheet with IOR 1 uses flat coverage.

1. Bounds can prove that the ray starts in air. Otherwise the [initial medium search](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/optical_bootstrap.adhd) can spend queries to find what contains the origin.
2. At transparent boundaries the shader checks for nearby coincident events and updates the [active media](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/optical_media.adhd). Entry and exit change the direction. The shader applies absorption over the distance traveled and Fresnel transmission at the boundary.
3. Total internal reflection keeps the path inside. At ordinary crossings the walker follows transmission. It does not spawn an extra reflected branch at each boundary.
4. An opaque hit supplies surface light. An ordinary miss outside the volumes can return the environment. Unsupported geometry, conflicting boundaries or exhausted limits keep only the light collected so far. A dark area can indicate an unresolved path.

The [reflection limits](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/optical_transport_constants.adhd) allow four active media, 32 candidate events and a winding count of 32. The query setting caps work on each admitted path. A boundary and its coincidence check can cost more than one query. The camera's [refraction limits](Refraction#hardware-entry-and-exit) and the [photon path](Caustics) have their own rules.

## Tune the cost

These are the [settings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/settings.adhd), [CPU defaults](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/types.adhd) and [shader constants](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/frame_constants.adhd). Floating-point inputs must be finite.

| Setting | Default | Range and effect |
| --- | ---: | --- |
| `screenMaxSteps` | 96 | 8 to 256 steps per screen search. |
| `screenThickness` | 0.03 | Positive world-space tolerance. A large value can accept a nearby wrong surface. |
| `screenConfidenceThreshold` | 0.8 | Above 0 and at most 1. Higher values can send more Hybrid work to hardware. |
| `screenEdgeFade` | 0.05 | 0 to 0.25 of the view extent. Reduces confidence near an edge. |
| `screenFeedbackEnabled` | `false` | Allow stable Hybrid tiles to skip repeated misses. |
| `maxRayDistance` | 100 | Positive world-space range. |
| `distanceFadeStart` | 80 | At least 0 and below the range. Distant ordinary hits fade toward the environment. |
| `roughnessCutoff` | 0.8 | 0 to 1. Rougher surfaces keep the environment estimate. |
| `maxHardwareRaysPerFrame` | 262,144 | Unsigned limit per queue. Opaque and glass share it on the unified route. |
| `minHybridHardwareWeight` | 0 | 0 to 1. Hybrid samples below this reflection weight keep the screen or environment result. |
| `maxOpticalQueries` | 16 | 1 to 16 per path, including initial medium discovery. |
| `environmentTop` | `(0.15, 0.2, 0.3)` | Nonnegative linear HDR color above the scene. |
| `environmentBottom` | `(0.04, 0.04, 0.04)` | Nonnegative linear HDR color below the scene. |
| `samplingSeed` | 0 | Unsigned seed for repeatable samples. |
| `temporalEnabled` | `true` | Combine rough opaque samples across stable frames. |
| `temporalMaxSamples` | 16 | 1 to 256. A value of 1 skips the blend. |
| `spatialFilterEnabled` | `true` | Smooth compatible nearby rough samples. |
| `spatialRadius` | 2 | 0 to 3 pixels. Zero keeps the source pixel. |

### Filtering and reuse

[Temporal reuse](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/history_planning.adhd) needs a trusted scene and a matching view. Changes to geometry, materials, lighting, trace settings, temporal settings, resources or hardware readiness can reset it. There is no motion reprojection. When the camera moves, expect a fresh sample.

The [temporal shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/temporal_cs.adhd) gives the current sample a weight of `1 / sampleCount`. Once the count reaches 16 with the defaults, each new sample gets 1/16. If reuse is unsafe or the cap is one, the graph keeps the current result and omits the temporal dispatch.

The [spatial shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/spatial_cs.adhd) compares nearby positions, normals, roughness and F0 to avoid mixing across edges. Tiles with no eligible samples copy the source. The filters operate on opaque radiance. Smooth glass keeps its own result.

### Screen-miss feedback

With `screenFeedbackEnabled`, a stable Hybrid view can skip some searches. The renderer tracks smooth opaque and glass tiles separately. Two complete rounds with potential receivers, no rough samples and no screen returns can mark a tile dormant. Bypass requires a valid previous record and enough budget for the previous potential receivers. A staggered probe tests each dormant tile once per 16 probe steps.

A return makes the tile active again. A changed view, scene, setting, hardware state or invalid submission can reset [feedback](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/feedback_planning.adhd). Only accepted submissions advance reusable results. This keeps a discarded frame from becoming the next frame's source.

## Check a missing reflection

Use the same camera and object in both modes. These commands use a Windows x64 debug build. See [Build and verification](Build-and-Verification) for other presets.

```powershell
python -m launcher build nwb_reflection_smoke --arch x64 --config dbg
python -m launcher smoke reflection --config dbg --reflection-case offscreen --reflection-mode screen
python -m launcher smoke reflection --config dbg --reflection-case offscreen --reflection-mode hybrid --reflection-debug source
ctest --preset windows-clang-dbg -R "^nwb_reflection_capture_smoke$" --output-on-failure
```

Compare both modes with `--reflection-debug none` for the actual image. With `source`, blue means a hardware hit, green means a screen return, orange means fallback and black means no source. With `confidence`, hardware hits are white. Brighter screen results have higher confidence. A green return can still be below the acceptance threshold.

In a debug runtime, set `ReflectionDebugOptions.debugView` to `None`, `TraceSource` or `Confidence`. Set `diagnosticsEnabled = true` and check `setReflectionDebugOptions`. Both options default to off. Check the result of `tryGetLatestReflectionStatistics()` and match its completed `graphicsFrameIndex`, generation and submission token to the capture.

| Symptom | Read these [counters](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/statistics_types.adhd) |
| --- | --- |
| No mirror image | Start with `opaquePixels` and `glassPixels`. Check F0, roughness, the glass capture and surface normals. |
| Object vanishes off screen | Compare `hardwareRequested`, `hardwareAvailable` and `hardwareReady`. Compare `candidates` and `hardwareRays` with `effectiveHardwareBudget` and `queueCapacity`. |
| Many green pixels but few confirmed hits | Compare `screenAttempts`, `screenReturns`, `screenHits` and `screenLimitMisses`. Check thickness and the edge fade. |
| Rough surfaces stay noisy | Check `historySampleCount`, `historyReused` and `historyResetReason`. Freeze the view and lights. |
| No repeated misses are skipped | Check `feedbackEnabled`, `feedbackBypassedPixels`, `feedbackProbeTiles` and `feedbackResetReason`. |
| Glass inside a mirror looks dark | Compare `unsupportedPaths`, `ambiguousPaths`, `limitedPaths`, `mediumOverflowPaths` and `tirEvents`. Compare `queryBudgetUnits` with `physicalQueries`. |

The [reflection suite](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/REFLECTION.md) saves images, logs and a report. Run `nwb_reflection_optical_capture_smoke` for volume boundaries, `nwb_reflection_queue_boundary_capture_smoke` for budgets and `nwb_csg_reflection_capture_smoke` for cut surfaces. The [registered tests](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/reflection_smoke.cmake) also cover filtering, temporal omission and feedback with diagnostics off. Use completed GPU timings for performance comparisons. A lower ray count alone cannot tell you the frame time.
