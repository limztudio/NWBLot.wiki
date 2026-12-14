# Reflections

A mirror can show something outside the camera view. A screen trace only sees the depth and color already in the frame. A hardware ray can search the scene beyond the screen.

## Choose a mode

Set `traceMode` in [ReflectionSettings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/reflection/settings.adhd), then pass the settings to `RendererSystem::setReflectionSettings`. Check the return value.

| Mode | How it finds a reflection |
| --- | --- |
| `Disabled` | Skips reflection work. |
| `ScreenSpace` | Searches the image the camera can see. |
| `Hardware` | Uses the hardware ray queue when available. |
| `Hybrid` | Tries the screen first. Sends eligible misses and low-confidence results to the hardware queue. This is the default. |

For example, this ADHD helper keeps the default filters and limits hardware rays to 65,536 per frame.

```text
b8 ConfigureMirror(mut RendererSystem renderer){
    ReflectionSettings settings = ReflectionSettings();
    settings.traceMode = ReflectionTraceMode::Hybrid;
    settings.maxHardwareRaysPerFrame = 65536u;
    return renderer.setReflectionSettings(settings);
}
```

## Follow one pixel

1. The material gives the renderer the surface roughness and the amount of light it reflects when viewed straight on. The renderer checks opaque pixels and the main glass surface separately.
2. A screen trace searches depth at several levels of detail. It checks a possible hit against the surface depth. A weak match can still add some color without counting as a confirmed hit.
3. If the mode allows a hardware ray, the renderer checks the scene, the queue capacity and the remaining budget. When tracing is unavailable, the pixel keeps its screen result or the environment color.
4. When a ray crosses glass, the shader follows the light through the material. It accounts for bending, internal reflection and absorption. A separate query limit bounds this work.
5. Filters can combine samples across frames and smooth nearby pixels. The renderer keeps separate results for glass and opaque surfaces.

## Tune the cost

| Setting | Default | What it controls |
| --- | ---: | --- |
| `screenMaxSteps` | 96 | Steps per screen search |
| `screenConfidenceThreshold` | 0.8 | Minimum confidence for an accepted screen hit |
| `maxHardwareRaysPerFrame` | 262,144 | Total hardware rays admitted per frame |
| `maxOpticalQueries` | 16 | Query budget within one optical path |
| `temporalMaxSamples` | 16 | Samples combined across frames |
| `spatialRadius` | 2 | Filter reach around a pixel |

A zero hardware budget still lets the renderer count candidates. It sends no hardware rays. For [CSG](CSG-and-Transparency), the renderer splits the queue into batches of up to 8,192 rays. That number limits one dispatch.

## Check a missing reflection

Try the same view in `ScreenSpace` and `Hybrid`. Put the reflected object just outside the view. Check [hardware support](Renderer-Feature-Paths) and the ray budget before changing the material.

In a diagnostic build, enable `ReflectionDebugOptions::diagnosticsEnabled` with `setReflectionDebugOptions`. Use `tryGetLatestReflectionStatistics` to read a completed frame. Compare candidates, rays sent, hits and fallback pixels. The [reflection test guide](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/REFLECTION.md) covers glass, off-screen objects and budget limits.
