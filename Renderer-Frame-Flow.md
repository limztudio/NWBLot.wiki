# Renderer Frame Flow

`RendererSystem` has three main runtime phases:

- `validateResources`
- `prepareResources`
- `render`

It also performs small ECS update work each tick, currently including material instance cache pruning.

## Resource Validation

`validateResources(width, height, sampleCount)` is called before rendering. It ensures frame-size dependent resources exist and match the active dimensions.

Validation work includes:

1. log ray tracing capability once
2. ignore zero-size frames
3. create or reuse the main render command list and shadow preparation command list
4. create or reuse deferred frame targets
5. create deferred composite pipeline for the current presentation framebuffer
6. create AVBOIT pipelines
7. create mesh view buffer
8. create CSG interval peel resources

If any required resource cannot be created, validation fails and the frame should not proceed through the normal renderer path.

## Invalidation

`invalidateResources` clears prepared state and invalidates all renderer state groups:

- mesh state
- material state
- draw state
- CSG state
- deferred state
- AVBOIT state
- ray tracing state

It also clears the validated render command list, shadow preparation command list, prepared CSG frame state, and shadow visibility readiness flag.

## Prepare Resources

`prepareResources(framebuffer)` creates per-frame renderer state before command list rendering.

Main steps:

1. clear prepared shadow visibility readiness
2. reject null framebuffer
3. prune unused runtime mesh resources
4. reset prepared CSG frame state
5. skip most work if deferred targets are not valid
6. build CSG frame state when CSG candidates exist
7. prepare opaque material pass resources
8. prepare AVBOIT resources if transparent renderers exist
9. verify the render command list was validated
10. verify the shadow preparation command list was validated
11. prepare shadow visibility resources
12. execute the shadow preparation command list

Shadow resources are prepared before the main render command list so BLAS/TLAS or software BVH work is ready for the render phase.

## Render Command List

`render(framebuffer)` consumes prepared state and records scene work into the validated render command list.

The high-level command flow is:

1. reject null framebuffer or invalid deferred targets
2. reject missing prepared CSG frame state
3. open the validated render command list
4. start frame GPU timing scope
5. update mesh view buffer
6. update scene shading buffer
7. gather opaque material pass draw items
8. clear deferred targets and CSG interval targets as needed
9. upload material pass draw buffers
10. upload CSG frame buffers when needed
11. upload CSG interval sample state when needed
12. dispatch CSG interval peels
13. render regular opaque draw items
14. render CSG receiver surface draw items
15. dispatch CSG receiver span build
16. dispatch CSG interval combine
17. render CSG draw items
18. render CSG interval caps
19. end the current render pass
20. render or clear shadow visibility
21. render deferred lighting
22. clear AVBOIT targets when needed
23. render AVBOIT passes when transparent renderers exist
24. transition composite bindings
25. render deferred composite into the presentation framebuffer
26. close and execute the command list

That command flow fits together like this:

```mermaid
flowchart TD
    Validate["validateResources"]
    Prepare["prepareResources"]
    ShadowPrep["Prepare shadow visibility resources"]
    Render["render"]
    Scene["Upload scene and mesh buffers"]
    Gather["Gather material draw items"]
    Csg{"CSG frame work?"}
    Opaque["Render opaque material draws"]
    CsgWork["Receiver surfaces<br/>intervals<br/>CSG draws and caps"]
    Shadows["Render or clear shadow visibility"]
    Lighting["Deferred lighting"]
    Transparent{"Transparent renderers?"}
    Avboit["AVBOIT passes"]
    Composite["Composite to presentation framebuffer"]
    Execute["Execute command list"]

    Validate --> Prepare --> ShadowPrep --> Render --> Scene --> Gather --> Csg
    Csg -->|no| Opaque
    Csg -->|yes| CsgWork --> Opaque
    Opaque --> Shadows --> Lighting --> Transparent
    Transparent -->|yes| Avboit --> Composite
    Transparent -->|no| Composite
    Composite --> Execute
```

## Draw Item Partitions

Opaque draw items are partitioned into:

- regular draws
- CSG draws
- CSG receiver surface draws

This lets the renderer run interval work only for receivers and cutters that participate in the CSG frame state.

## Scene Buffers

The renderer updates:

- mesh view buffer
- scene shading buffer
- instance GPU data
- material typed bytes
- CSG frame data
- shadow visibility resources

Camera data comes from `ActiveCameraComponent`, `CameraComponent`, and `TransformComponent`. Light data comes from `LightComponent` plus scene transform data.

## Shadow Visibility

The renderer has one shadow visibility target consumed by deferred lighting.

During render:

- hardware ray tracing writes RGB visibility when acceleration structure support is active and prepared resources are ready
- software GPU BVH traversal writes RGB visibility when hardware ray tracing is unavailable but software resources are ready
- otherwise the visibility image is cleared to all-lit white

Deferred lighting always samples the visibility image, so it must never contain stale data.

## Deferred Lighting and Composite

After material and CSG work, deferred lighting reads scene buffers, G-buffer/deferred targets, and shadow visibility.

The composite pass then writes to the presentation framebuffer. Transparent AVBOIT output is integrated before or during final composition depending on the target path.

## GPU Timing and Telemetry

Renderer command recording includes GPU timing scopes such as frame, opaque regular, opaque CSG receiver surface, and opaque CSG. `RendererSystem` also implements `IFrameGraphContributor`, so frame graph capture can include renderer pass information when telemetry capture is enabled.
