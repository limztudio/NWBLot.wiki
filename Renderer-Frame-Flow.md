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
3. create or reuse the G-buffer, post-G-buffer, and shadow preparation command lists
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

It also clears the validated G-buffer, post-G-buffer, and shadow preparation command lists; both resource-state handoffs; prepared CSG frame state; and shadow visibility readiness flag.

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
9. refresh opaque material pass resources after transparent preparation when transparent renderers exist
10. verify the G-buffer and post-G-buffer command lists were validated
11. verify the shadow preparation command list was validated
12. prepare shadow visibility and caustic resources
13. close the shadow preparation list into a resource-state handoff and execute it

Shadow and caustic trace resources are prepared before the G-buffer list so BLAS/TLAS or software BVH work is ready for the render phase. The preparation list exports its final tracked states only after close-time `keepInitialState` restores have been recorded. Its successful Graphics submission precedes `render`, and the G-buffer list imports that handoff rather than treating preparation outputs as `Unknown`/`UNDEFINED`.

Material preparation also creates or reuses material pipelines, push-constant layouts, typed material storage, and mesh heap handles before draw recording starts. The render phase expects those resources to be prepared already, then uploads per-frame data and records draws against the prepared heap-slot contexts.

### Prepared binding lifetime

AVBOIT preparation can grow the shared instance and typed-material buffers used by both transparency classes. A replacement buffer requires a fresh heap handle so an in-flight command list never observes a rewritten descriptor. Therefore, a frame with transparent renderers prepares the opaque pass once, prepares AVBOIT, then refreshes opaque heap-slot resources before any `PreparedOnly` opaque draw gathering occurs. New preparation work that can grow either shared buffer must preserve this ordering or refresh every affected heap-slot context before recording draws.

## Ordered Render Command Lists

`render(framebuffer)` consumes prepared state through an ordered primary-command-list chain:

1. the already-submitted shadow preparation list exports its final state to the G-buffer list
2. the G-buffer list records opaque material and CSG work, then exports its final state to the post-G-buffer list
3. the post-G-buffer list records shadows, caustics, surfel GI, lighting, AVBOIT, and composite work

The G-buffer and post-G-buffer lists are submitted together on Graphics in that order. A `CommandListResourceStateHandoff` is a state-tracker seed, not synchronization: the producer must execute before the consumer, either by ordered queue submission or explicit queue synchronization, and every referenced texture or buffer must remain alive until the consumer has opened. It carries transient texture (per mip/slice) and buffer states plus permanent resource state. UAV-barrier policy remains local to each list.

Closing a producer list captures the actual final state, including `keepInitialState` restore barriers. Opening a consumer with a valid handoff imports that snapshot before recording barriers. An invalid handoff is a recording error; renderer preparation abandons the frame if shadow preparation cannot produce and submit its handoff.

The API stays optional for single-list work:

```cpp
CommandListResourceStateHandoff handoff(graphicsArena);
producer.open();
// Record producer work.
producer.close(&handoff);
if (!handoff.valid())
    return false;

consumer.open(&handoff);
// Record consumer work.
consumer.close();
```

`open()` and `close()` without a handoff retain their single-command-list behavior. `reset()` invalidates and clears a reusable handoff.

The high-level command flow is:

1. reject null framebuffer or invalid deferred targets
2. reject missing prepared CSG frame state
3. open the G-buffer list from the successful shadow-preparation handoff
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
20. close the G-buffer list into a resource-state handoff
21. open the post-G-buffer list from that handoff
22. render or clear shadow visibility
23. clear caustic irradiance and, when temporal caustics are disabled, clear the caustic accumulator
24. render hardware or software caustic photons, optionally decay the temporal accumulator, downsample caustic geometry, and resolve/upsample when caustic work exists
25. render surfel GI age-free, hash-build, spawn, trace-buildargs, selected trace backend, half-resolution resolve, and upsample work when enabled
26. render deferred lighting
27. clear AVBOIT targets when needed
28. render AVBOIT passes when transparent renderers exist
29. transition composite bindings
30. render deferred composite into the presentation framebuffer
31. close and execute the ordered G-buffer and post-G-buffer lists

That command flow fits together like this:

```mermaid
flowchart TD
    Validate["validateResources"]
    Prepare["prepareResources"]
    ShadowPrep["Prepare shadow visibility resources"]
    Gbuffer["G-buffer list<br/>imports shadow-preparation state"]
    Scene["Upload scene and mesh buffers"]
    Gather["Gather material draw items"]
    Csg{"CSG frame work?"}
    Opaque["Render opaque material draws"]
    CsgWork["Receiver surfaces<br/>intervals<br/>CSG draws and caps"]
    Shadows["Render or clear shadow visibility<br/>HW RayQuery or SW BVH<br/>hard/soft plus transparent fold"]
    Caustics["Clear caustic irradiance<br/>produce photons, optional accumulator decay<br/>downsample geometry, resolve/upsample when active"]
    SurfelGi["Surfel GI<br/>age-free, hash-build, spawn<br/>build indirect args, trace<br/>half-res resolve, upsample"]
    Lighting["Deferred lighting"]
    Transparent{"Transparent renderers?"}
    Avboit["AVBOIT passes"]
    Composite["Composite to presentation framebuffer"]
    Handoff["Close G-buffer<br/>export final state"]
    PostGbuffer["Post-G-buffer list<br/>imports G-buffer state"]
    Execute["Execute ordered G-buffer<br/>and post-G-buffer lists"]

    Validate --> Prepare --> ShadowPrep --> Gbuffer --> Scene --> Gather --> Csg
    Csg -->|no| Opaque
    Csg -->|yes| CsgWork --> Opaque
    Opaque --> Handoff --> PostGbuffer --> Shadows --> Caustics --> SurfelGi --> Lighting --> Transparent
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
- caustic accumulator, scratch, and irradiance resources
- surfel pool, world-hash, counters, snapshots, indirect trace arguments, half-resolution irradiance, and resolved full-resolution irradiance

Camera data comes from `ActiveCameraComponent`, `CameraComponent`, and `TransformComponent`. Light data comes from `LightComponent` plus scene transform data.

## Shadow Visibility

The renderer has a full-resolution shadow visibility target consumed by deferred lighting.

During render:

- hardware RayQuery writes opaque visibility through the shared half-resolution soft resolve when soft resources are ready; if not, it falls back to one direct full-resolution opaque visibility sample per shadow-slot light
- when RT hardware is active and transparent occluders exist, the software transparent path can trace a colored half-resolution signal and fold its RGB resolve onto the soft opaque visibility; if that fold is unavailable, software GPU BVH traversal multiplies colored transparent transmittance onto the hardware opaque mask
- when the hardware RayQuery shadow path is unavailable, software GPU BVH traversal writes a full-resolution hard opaque pre-pass when software resources are ready
- when software soft-shadow resources are ready, the software path overwrites active shadow slots through the same half-resolution cone-jittered trace, optional temporal reproject-merge, one-pass scalar a-trous denoise, and bilateral upsample chain
- when the soft transparent path is ready, a separate colored half-resolution transparent signal is RGB-denoised and multiplied onto the soft opaque visibility; otherwise transparent shadows use the coarse/adaptive/compact or uniform multiply fallback
- otherwise the visibility image is cleared to all-lit white

Deferred lighting always samples the visibility image, so it must never contain stale data.

## Caustic Irradiance

The renderer has one caustic irradiance target consumed by deferred lighting as additive, scene-referred light.

During render:

- hardware ray tracing writes caustic photons when acceleration structure support is active and caustic resources are ready
- software GPU BVH traversal writes caustic photons when hardware ray tracing is unavailable but software resources are ready
- both caustic producers emit only one checkerboard half of the full photon grid per frame and alternate `frameIndex` phases
- otherwise the irradiance image remains black after the per-frame clear

Both producers write a shared RGB integer accumulator. With `NWB_CAUSTIC_TEMPORAL_DECAY` enabled, that accumulator persists as splat-space temporal history: it is cleared on the first enabled frame or after resize, then decayed in place before each new photon splat. With temporal decay disabled, it is cleared each frame. The producers halve the per-frame photon work by selecting alternating checkerboard parities of the full grid; per-photon flux is normalized so the two-frame union preserves steady-state brightness. The common resolve path first downsamples receiver world/depth state into a half-resolution geometry cache, then converts accumulator flux into half-resolution irradiance, runs five spatial a-trous wavelet passes through half-resolution ping-pong targets, and edge-aware upsamples into the full-resolution irradiance target. Deferred lighting samples the result before tone mapping and multiplies it by receiver albedo.

## Surfel GI

Surfel GI runs after caustic production and before deferred lighting so lighting sees this frame's resolved indirect irradiance.

During render:

- live surfels unseen for the configured age are recycled into a persistent free list
- the world-hash cell-head table is cleared and rebuilt from live surfels
- screen tiles sample the G-buffer and spawn surfels into empty hash buckets
- a one-thread build-args pass writes indirect trace dispatch dimensions from the live bump counter and update divisor
- the trace pass runs 64 rays per live surfel workgroup through the selected backend: software scene BVH or hardware inline RayQuery over the TLAS
- the resolve pass gathers the surfel hash into a half-resolution irradiance target
- the upsample pass reconstructs full-resolution `surfelIrradiance` with G-buffer normal and world-position guidance

The writable surfel pool is compute-only. Deferred lighting samples the resolved texture; alpha zero falls back to hemi-ambient, so disabled or unprepared surfel GI does not inject stale light.

## Deferred Lighting and Composite

After material, CSG, shadow, caustic, and surfel GI work, deferred lighting reads scene buffers, G-buffer/deferred targets, shadow visibility, caustic irradiance, and surfel indirect irradiance.

The composite pass then writes to the presentation framebuffer. Transparent AVBOIT output is integrated before or during final composition depending on the target path.

Once the frame's GPU work is recorded and submitted, the graphics module advances the global bindless descriptor heap's deferred-free clock next to the device garbage collection (`device->getDescriptorHeap().advanceFrame()`). This recycles heap slots freed during scene mutation after `s_MaxFramesInFlight` frames so they return to the free list instead of leaking; it is harmless when nothing was freed. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

## GPU Timing and Telemetry

Renderer command recording includes GPU timing scopes such as frame, opaque regular, opaque CSG receiver surface, opaque CSG, shadow visibility, caustic photons, caustic resolve, surfel spawn, surfel age-free, surfel hash-build, surfel trace, surfel resolve, surfel upsample, deferred lighting, and AVBOIT passes. `RendererSystem` reserves query storage for the common scope set during resource validation so first-use timing does not depend on render-pass allocation. Shadow visibility timing covers the selected hardware/software shadow work, including the hybrid transparent software multiply pass when it runs.

The frame scope starts on the G-buffer list and ends on the ordered post-G-buffer list, so its timestamps retain the complete frame interval. Its debug marker is closed before the G-buffer list closes because a Vulkan debug marker cannot cross command buffers. If the G-buffer producer cannot be finalized, the in-progress timing scope is discarded rather than emitting an unmatched end timestamp. `RendererSystem` also implements `IFrameGraphContributor`, so frame graph capture can include renderer pass information when telemetry capture is enabled.
