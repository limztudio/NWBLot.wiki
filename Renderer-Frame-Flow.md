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

### What a pixel carries between passes

Take a pixel on an opaque floor behind a glass object. The opaque pass can keep the floor's surface data while other passes describe the glass.

| Data | Why a later pass needs it |
| --- | --- |
| Albedo | The base color of the floor before lighting. |
| Normal and world position | Which way the floor faces and where to start a shadow or bounce ray. |
| Depth | Which surface is closer and whether a sample belongs to this part of the image. |
| Specular and roughness values | How strongly and how sharply the surface reflects its surroundings. |
| Opaque color | The lit floor that may be visible through the glass. |

### Where passes meet

- [Ray tracing](Ray-Tracing) needs the right pose for every instance. The [mesh and scene trees](BVH) can be ready at different times. The graph links their writes to the passes that search them.
- [Shadows](Shadows), [caustics](Caustics) and [GI](Global-Illumination) answer separate lighting questions. A light can cast a shadow without emitting caustic photons. Live lighting can sample the reduced-resolution surfel resolve and upsample it during shading. Lagged lighting reads a separate prepared history target.
- When transparent renderers are present and reflection or refraction is on, the [graph builder](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/renderer_frame_graph_builder.adhd) requests optical capture. This lets a glass [reflection](Reflections) use surface data even when the [refracted view](Refraction) is off.
- Composition waits for lighting, [transparent layers](CSG-and-Transparency), refraction and reflection. It reads separate opaque and glass reflection images. It also receives the refracted color and depth, plus the color and light loss of layers in front of the glass.
- Debug lines and `AfterComposite` features can work on the combined image. The final pass handles the output layer and display format.

## 4. Submit and reuse results

The scheduler chooses queues, records commands and submits them. The renderer tracks which submissions the device accepted. If a later submission fails, recovery waits for work already in flight. An incomplete frame cannot become a valid source for later lighting.

`setFrameLaggedAsyncLightingEnabled(true)` lets the renderer use lighting from a prior frame on a compatible device. That can overlap work across frames, but moving lights can appear a frame late. At startup or after a resize, the renderer uses current lighting until it has valid saved results.

## Trace a frame in code

Start with [resource checks and preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/renderer_frame_prepare_and_state.adhd). Follow [the final passes](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/deferred_suffix_stages.adhd) to the window. Use [Diagnostics and Telemetry](Diagnostics-and-Telemetry) to compare GPU work with the time between frames.

## When a problem appears after a resize

1. Check that the new framebuffer and the prepared view have the same size. Check reduced shadow and GI sizes against their own settings.
2. Follow the first bad image back through the graph. For glass, compare opaque color, the optical capture and the final composite. This separates a missing receiver from a bad glass layer.
3. Check the [bindless slots](Bindless-Descriptor-Heap) that changed when targets grew. An old slot can still point to a valid image from another frame.
4. For lagged lighting, check the queue families and both readiness checks. The compute family must differ from the graphics family. The saved data and its read dependency must both be ready.
