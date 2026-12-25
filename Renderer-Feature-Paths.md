# Renderer feature paths

NWBLot can draw the same scene in different ways. The renderer checks the features the device enabled, the resources ready for the frame and the settings the project chose.

## Hardware and software ray tracing

[Ray tracing (RT)](Ray-Tracing) starts with a device choice. A second choice happens inside each effect. A hardware-capable machine can use a screen trace for one pixel and a hardware query for another.

| Effect | With inline hardware queries available | With hardware tracing disabled |
| --- | --- | --- |
| [Shadows](Shadows) | Rays test which surfaces block or color the light. | Eligible lights can use depth images drawn from the light. GPU [BVH](BVH) traversal handles receivers that still need a ray. |
| [Caustics](Caustics) | Hardware queries follow photons from a light through glass. | A GPU shader walks the trees. Both paths filter photon landings. |
| [Global illumination](Global-Illumination) | Ray queries sample light around a surface patch. | GPU tree searches update the same kind of surface samples. |
| [Reflections](Reflections) | Hybrid mode tries the screen first. Eligible misses can use a hardware ray. | Hybrid and ScreenSpace use visible depth and color. Hardware-only mode keeps the environment fallback. |
| [Camera refraction](Refraction) | A ray can find where the view leaves glass and what lies beyond it. | A screen search estimates the view through glass. |
| [Transparent layers](CSG-and-Transparency) | The renderer collects the layers and their effect on light. | The same layer system remains available. |

A mirror can look different on the two paths. If the reflected object lies behind the camera, the screen search has no pixels for it. That same object can still block a light because a software shadow ray can search the scene.

## Find the control

The public methods live on [`RendererSystem`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/module.adhd). Check the return value of each settings call that returns `b8`. The renderer can reject a setting before it reaches a shader.

| What you want to change | Where to set it |
| --- | --- |
| Device policy for all effects | Start another process with or without `--disable-hardware-ray-tracing`. |
| Shadow edge width | Set the angular or source radius on the [light component](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_scene/component_types.adhd#L154-L180). |
| Shadow samples and receiver size | `setShadowQualitySettings` |
| Software light captures and ray fallback | `setSoftwareShadowSettings` |
| Number of caustic photons | `setCausticQualitySettings` and the light's `enableCaustics` |
| Resolution used to gather indirect light | `setSurfelGiQualitySettings` |
| Reflection mode, quality and limits | `setReflectionSettings` |
| View through glass | `setRefractionEnabled` and `setRefractionHardwareTracingEnabled` |
| Use prior lighting when a separate compute queue is available | `setFrameLaggedAsyncLightingEnabled` |

Turning off hardware **refraction** leaves the device policy alone. It is useful when isolating a glass problem. To check the entire software route, use the [loader switch and scene tests](Build-and-Verification#test-software-ray-tracing).

## Shadows

Use `angularRadius` on a directional light and `sourceRadius` on a point or spot light. A zero radius gives a hard edge. A wider source can produce softer edges.

[SoftwareShadowSettings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/light_space_settings.adhd) selects `Automatic`, `SoftwareTrace` or `LightSpace`. A directional light needs one depth view. A point light needs six, one for each face of a cube. Reusing a capture saves work but can delay a moving shadow.

[ShadowQualitySettings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/quality_settings.adhd) defaults to half resolution and three transparent samples. Quarter resolution reduces detail. `TemporalOne` uses one sample when it can reuse valid results from earlier frames. Otherwise it uses three.

## Indirect light

A **surfel** is a small sample on a surface that stores light from nearby objects. The engine updates these samples across frames. A fresh surfel can trace up to 64 rays. Once a patch has eight samples, it can use up to 12 rays per update. Four explore the area evenly. The rest favor directions that supplied more light.

[GI settings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/quality_settings.adhd) let you gather this light at half or quarter resolution. The renderer uses depth and surface direction to bring the result back to full size.

## Check what actually ran

Use a scene with a caster, a receiver and closed glass. Wait for a populated frame. A pass can have no work during startup.

- If **there is no reflection**, check the mode, surface roughness, ray budget and whether the reflected object is on screen.
- If **the glass bends the view but the floor has no bright patch**, inspect the light type, volume rules and photon counts. A point light alone cannot emit caustic photons here.
- If **a shadow stays still**, check the update rate for light captures. Then check the transform and mesh bounds used for this frame.
- If **a colored wall has no effect on the floor**, inspect the GI trace and gather separately. A visible patch needs both a light estimate and a valid match to the floor pixel.

[Logs and measurements](Diagnostics-and-Telemetry) shows how to compare the same scene on both paths.

## Meshes and display

A mesh-capable device uses the material’s native mesh path and reports a pipeline creation failure if that path cannot be built. Otherwise the renderer uses a compatible shared indexed vertex stage when available, or compute emulation derived from the mesh source. Windows ARM64 defaults to the portable paths. See [Mesh, Model, and Skinning](Mesh-Model-and-Skinning).

The display can use [HDR10 or SDR](HDR10-Presentation) on either ray path. See [Platform and GPU Support](Platform-and-GPU-Support) for required device features.
