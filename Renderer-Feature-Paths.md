# Renderer feature paths

NWBLot can draw the same scene in different ways. The renderer checks the features the device enabled, the resources ready for the frame and the settings the project chose.

## Hardware and software ray tracing

Hardware ray tracing needs acceleration structures and inline ray queries. An acceleration structure lets the GPU skip objects a ray cannot hit. An inline query lets a shader ask the GPU to find a hit. Support for a separate ray-tracing pipeline is a different device feature.

The software path also runs on the GPU. Compute shaders search trees of boxes around objects and triangles. These trees are called bounding volume hierarchies (BVHs).

| Effect | Hardware path | Software path |
| --- | --- | --- |
| Shadows | Ray queries test which objects block a light. | Eligible lights can use depth images from the light's point of view. BVH tracing handles other cases. |
| Caustics | Rays follow light through a refractive object. | Compute shaders trace light through the BVHs. |
| Diffuse global illumination (GI) | Ray queries sample light near a surface. | BVH traces update the same surface samples. |
| [Reflections](Reflections) | Hardware rays can reach objects outside the camera view. | Screen traces use the visible image and depth. |
| [Camera refraction](CSG-and-Transparency#camera-refraction) | Rays can find where light exits glass and what lies beyond it. | A screen search estimates the view through glass. |

A mirror can look different on the two paths. If the reflected object lies behind the camera, the screen search has no pixels for it.

## Shadows

Use `angularRadius` on a directional light and `sourceRadius` on a point or spot light. A zero radius gives a hard edge. A wider source can produce softer edges.

[SoftwareShadowSettings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/light_space_settings.adhd) selects `Automatic`, `SoftwareTrace` or `LightSpace`. A directional light needs one depth view. A point light needs six. Reusing a capture saves work but can delay a moving shadow.

[ShadowQualitySettings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/shadow/quality_settings.adhd) defaults to half resolution and three transparent samples. Quarter resolution reduces detail. `TemporalOne` uses one sample when it can reuse valid results from earlier frames. Otherwise it uses three.

## Indirect light

A **surfel** is a small sample on a surface that stores light from nearby objects. The engine updates these samples across frames. A fresh surfel can trace up to 64 rays. After eight samples the budget drops to 12 rays per update. Four explore the area evenly. The rest favor directions that supplied more light.

[GI settings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/quality_settings.adhd) let you gather this light at half or quarter resolution. The renderer uses depth and surface direction to bring the result back to full size.

## Meshes and display

The renderer can use native mesh shaders, cached vertices and indices, or a compute shader that expands the mesh for drawing. Windows ARM64 defaults to the portable paths. See [Mesh, Model, and Skinning](Mesh-Model-and-Skinning).

The display can use [HDR10 or SDR](HDR10-Presentation) on either ray path. See [Platform and GPU Support](Platform-and-GPU-Support) for required device features.
