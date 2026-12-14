# Renderer frame flow

Each frame starts with a camera and a set of objects. It ends with a picture in the window. The [renderer](Renderer) checks its resources, prepares a snapshot of the scene and submits work to the GPU.

## 1. Check the targets

`validateResources` checks whether the engine has the images and buffers it needs. The engine calls these images **render targets**.

- A window with zero width or height needs no image.
- The active scene must include `renderer_subsystem`.
- A resize or a change to shadow or global illumination resolution can require new targets.
- The final graphics pipeline must match the display framebuffer.

If a required target fails to load or build, check that failure first. Later passes depend on it.

## 2. Prepare a snapshot

`prepareResources` reads the current camera, transforms, lights, materials and meshes. In Testbed, mesh skinning and soft bodies run before scene rendering. Physics can also supply GPU updates to the object transforms.

The renderer finds the [CSG](CSG-and-Transparency) cutters that affect the scene. It groups the draws for regular meshes, cut meshes and the surfaces used to calculate cuts.

It prepares opaque materials and then transparent ones. Both can use the same instance and material buffers. A large transparent draw can make these buffers grow. The renderer takes the final buffer handles after this step so every pass sees the same data.

## 3. Describe the GPU work

`render` builds a [GPU task graph](GPU-Task-Graph). The table shows the main data flow. Independent tasks can run at the same time.

| Stage | What it produces |
| --- | --- |
| Uploads and mesh preparation | Camera and light data, vertices, transforms and material values |
| Opaque draws and cuts | Depth and visible surface data in the G-buffer |
| Ray tracing setup | A way to search scene geometry for ray hits |
| Shadows, caustics and global illumination | How much light reaches each surface |
| Deferred lighting | The lit opaque scene |
| Glass and reflections | Transparent layers, reflected light and the view through glass |
| Composition | A single scene image with linear color values |
| Presentation | The scene and UI in the [display color format](HDR10-Presentation) |

## 4. Submit and reuse results

The scheduler chooses queues, records commands and submits them. The renderer tracks which submissions the device accepted. If a later submission fails, recovery waits for work already in flight. An incomplete frame cannot become a valid source for later lighting.

`setFrameLaggedAsyncLightingEnabled(true)` lets the renderer use lighting from a prior frame on a compatible device. That can overlap work across frames, but moving lights can appear a frame late. At startup or after a resize, the renderer uses current lighting until it has valid saved results.

## Trace a frame in code

Start with [resource checks and preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/renderer_frame_prepare_and_state.adhd). Follow [the final passes](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/deferred_suffix_stages.adhd) to the window. Use [Diagnostics and Telemetry](Diagnostics-and-Telemetry) to compare GPU work with the time between frames.
