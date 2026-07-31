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
3. create or reuse frame-setup, G-buffer, normalization, ray-effect, AVBOIT, deferred-lighting, deferred-composite, deferred-present, shadow-preparation, and async recovery command lists; create the dedicated-lane variants and timing lists when a compute-only family is effective
4. create or reuse deferred frame targets
5. create deferred composite and presentation pipelines for the current presentation framebuffer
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

It also clears the validated frame and shadow-preparation command lists; all resource-state handoffs, including the selective async-compute and ownership-recovery snapshots; prepared CSG frame state; and shadow visibility readiness flag.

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
10. verify the frame command lists were validated
11. verify the shadow preparation command list was validated
12. prepare shadow visibility and caustic resources
13. close the shadow preparation list into a resource-state handoff and execute it

Shadow and caustic trace resources are prepared before the G-buffer list so BLAS/TLAS or software BVH work is ready for the render phase. The preparation list exports its final tracked states only after close-time `keepInitialState` restores have been recorded. Its successful Graphics submission precedes `render`, and the G-buffer list imports that handoff rather than treating preparation outputs as `Unknown`/`UNDEFINED`.

Material preparation also creates or reuses material pipelines, push-constant layouts, typed material storage, and mesh heap handles before draw recording starts. The render phase expects those resources to be prepared already, then uploads per-frame data and records draws against the prepared heap-slot contexts.

### Prepared binding lifetime

AVBOIT preparation can grow the shared instance and typed-material buffers used by both transparency classes. A replacement buffer requires a fresh heap handle so an in-flight command list never observes a rewritten descriptor. Therefore, a frame with transparent renderers prepares the opaque pass once, prepares AVBOIT, then refreshes opaque heap-slot resources before any `PreparedOnly` opaque draw gathering occurs. New preparation work that can grow either shared buffer must preserve this ordering or refresh every affected heap-slot context before recording draws.

## Frame Command Lists and Render Lanes

`render(framebuffer)` records the frame into distinct primary command lists. This keeps recording work independent while retaining an explicit, deterministic resource-state contract. The shadow-preparation list remains a prior Graphics submission; it exports final state after close-time `keepInitialState` restores so frame setup can import it instead of treating prepared trace resources as `Unknown`/undefined.

The recorded frame is partitioned into:

1. **Graphics prefix:** mesh-view setup, scene-shading setup, deferred/CSG clears, opaque material and CSG G-buffer work, then one normalization pass for the G-buffer and trace inputs.
2. **Async producer packet:** hardware RayQuery or software-BVH shadow visibility, hardware or software caustics, and surfel GI on either trace backend.
3. **Hybrid AVBOIT chain:** Graphics pre-raster, AsyncCompute depth warp, Graphics extinction raster, AsyncCompute integration, and Graphics accumulation raster.
4. **Async finish:** deferred lighting followed by deferred composite. These dispatches consume the current ray-effect results and AVBOIT result, write `opaqueColor`, then write concurrent `compositeColor`.
5. **Graphics present:** samples `compositeColor` into the presentation framebuffer.

The G-buffer packet includes draw gathering, material/CSG uploads, interval peel and combine work, regular and CSG draws, and interval caps. After normalization, the producer packet and AVBOIT pre-raster work start from known compatible state. The AVBOIT cross-lane edges are intentionally serialized at each raster/dispatch boundary, while the initial Graphics pre-raster packet can overlap the ray-effect producer. Every fan-in rejects a conflicting resource state, sharing contract, or exclusive owner instead of inferring one.

A `CommandListResourceStateHandoff` is a state-tracker seed, not synchronization or a resource-lifetime guarantee. It captures final texture/buffer state together with queue-sharing and exclusive-owner metadata. A separate accepted `QueueSubmissionToken` establishes execution completion: ordered submission is sufficient on one queue, while distinct queues wait on the producer timeline. `open()` and `close()` without a handoff retain their single-command-list behavior; `reset()` invalidates and clears a reusable handoff.

### Graphics fallback

When the async-compute lane is explicitly disabled or no dedicated compute-only family is available, the renderer retains a single ordered Graphics submission. It contains all twelve frame command lists — mesh-view setup, scene-shading setup, deferred clear, G-buffer, normalization, shadow, caustics, surfel GI, AVBOIT, lighting, composite, and present — in dependency order. No alias queue, cross-queue wait, or ownership transfer is introduced by this fallback.

### Dedicated async compute

`DeviceCreationParameters::enableAsyncComputeLane` requests AsyncCompute by default. When that request resolves to a dedicated Compute family, the renderer submits an accepted Graphics/Compute topology:

1. **Graphics prefix** records setup, G-buffer, and normalization.
2. **Async producer** waits for the prefix and records shadow visibility, either caustic producer, and surfel GI. The selected Compute family supports `VK_QUEUE_COMPUTE_BIT`, so hardware `dispatchRays` caustics join this packet as well as the software path.
3. **Hybrid AVBOIT** starts its initial Graphics raster packet without waiting for the producer, then follows the Graphics → Compute → Graphics → Compute → Graphics dependency chain for depth warp, extinction, integration, and accumulation.
4. **Async lighting and composite** follow the producer in Compute queue order and wait for final AVBOIT accumulation. Ray-effect outputs remain Compute-local; lighting writes concurrent `opaqueColor` and composite writes concurrent `compositeColor`.
5. **Graphics present** waits only for the composite token and samples `compositeColor` into the presentation framebuffer.

The shared G-buffer, scene, tracing, descriptor-buffer, AVBOIT work buffers, and geometry inputs use Graphics/AsyncCompute concurrent sharing only when the effective families differ. `shadowVisibility`, `causticIrradiance`, `surfelIrradiance`, and their scratch/history remain exclusive to Compute because deferred lighting now consumes them there. `opaqueColor` and `compositeColor` are concurrent cross-lane resources; Graphics imports only the latter for presentation. If a dependent packet is rejected after Compute work has been accepted, a small Graphics recovery join waits on the latest accepted Compute token before reuse. If that join cannot be accepted, rendering is suspended and device recreation is requested rather than guessing resource state or execution completion.

That scheduling contract is:

~~~mermaid
flowchart TD
    Validate["validateResources"]
    Prepare["prepareResources"]
    ShadowPrep["Shadow preparation<br/>Graphics submission"]
    Dedicated{"Dedicated AsyncCompute<br/>effective?"}
    Fallback["One ordered Graphics submission<br/>prefix + all remaining frame lists"]
    Prefix["Graphics prefix submission<br/>setup, G-buffer, normalize"]
    Compute["Async producer<br/>shadow, either caustic producer, surfel GI"]
    Avboit["Hybrid AVBOIT<br/>Gfx pre → Compute warp → Gfx extinction<br/>→ Compute integration → Gfx accumulation"]
    Finish["Async lighting + composite<br/>writes compositeColor"]
    Present["Graphics present<br/>samples compositeColor"]

    Validate --> Prepare --> ShadowPrep --> Dedicated
    Dedicated -->|no| Fallback
    Dedicated -->|yes| Prefix
    Prefix --> Compute
    Prefix --> Avboit
    Compute --> Finish
    Avboit --> Finish
    Finish --> Present
~~~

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

On the Graphics fallback, shadow work remains in the ordered Graphics submission. With an effective dedicated AsyncCompute lane, the producer packet writes the same target and Compute deferred lighting consumes it later on that lane. Common inputs are concurrently shared, while `shadowVisibility` and soft-shadow scratch/history stay Compute-local across the frame and next-frame reuse.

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

On the Graphics fallback, both caustic producers remain in the normal ordered submission. With a dedicated AsyncCompute lane, both the software-BVH producer and the hardware `dispatchRays` producer join the Compute packet: `vkCmdTraceRaysKHR` is valid from the selected `VK_QUEUE_COMPUTE_BIT` family. The accumulator, half-resolution resolve/history, geometry cache, and resolved full-resolution `causticIrradiance` stay Compute-local through deferred lighting.

During render:

- hardware ray tracing writes caustic photons when acceleration structure support is active and caustic resources are ready
- software GPU BVH traversal writes caustic photons when hardware ray tracing is unavailable but software resources are ready
- both caustic producers emit only one checkerboard half of the full photon grid per frame and alternate `frameIndex` phases
- otherwise the irradiance image remains black after the per-frame clear

Both producers write a shared RGB integer accumulator. With `NWB_CAUSTIC_TEMPORAL_DECAY` enabled, that accumulator persists as splat-space temporal history: it is cleared on the first enabled frame or after resize, then decayed in place before each new photon splat. With temporal decay disabled, it is cleared each frame. The producers halve the per-frame photon work by selecting alternating checkerboard parities of the full grid; per-photon flux is normalized so the two-frame union preserves steady-state brightness. The common resolve path first downsamples receiver world/depth state into a half-resolution geometry cache, then converts accumulator flux into half-resolution irradiance, runs five spatial a-trous wavelet passes through half-resolution ping-pong targets, and edge-aware upsamples into the full-resolution irradiance target. Deferred lighting samples the result before tone mapping and multiplies it by receiver albedo.

## Surfel GI

On the Graphics fallback, surfel GI runs after caustic production and before deferred lighting. With a dedicated AsyncCompute lane, the whole surfel chain joins the Compute packet on both trace backends: its hardware path is an inline RayQuery compute shader, not `dispatchRays`. The resolved indirect irradiance remains on Compute for deferred lighting.

During render:

- live surfels unseen for the configured age are recycled into a persistent free list
- the world-hash cell-head table is cleared and rebuilt from live surfels
- screen tiles sample the G-buffer and spawn surfels into empty hash buckets
- a one-thread build-args pass writes indirect trace dispatch dimensions from the live bump counter and update divisor
- the trace pass runs 64 rays per live surfel workgroup through the selected backend: software scene BVH or hardware inline RayQuery over the TLAS
- the resolve pass gathers the surfel hash into a half-resolution irradiance target
- the upsample pass reconstructs full-resolution `surfelIrradiance` with G-buffer normal and world-position guidance

The persistent surfel field, snapshots, indirect arguments, first-use clear, count-readback staging, and full-resolution `surfelIrradiance` are Compute-private on the dedicated lane. Deferred lighting samples that resolved texture there; alpha zero falls back to hemi-ambient, so disabled or unprepared surfel GI does not inject stale light.

## Deferred Lighting and Composite

After material, CSG, shadow, caustic, and surfel GI work, deferred lighting reads scene buffers, G-buffer/deferred targets, shadow visibility, caustic irradiance, and surfel indirect irradiance.

The composite pass combines opaque and AVBOIT output into linear `compositeColor`. On the dedicated async schedule, deferred lighting and composite are Compute dispatches; the final Graphics pass samples `compositeColor` into the presentation framebuffer so presentation format and sRGB conversion stay on the raster path. The normal dedicated schedule has lighting wait for AVBOIT while Compute queue order already follows the ray-effect producer.

An optional frame-lagged async-lighting mode can use an accepted prior snapshot of shadow, caustic, and surfel outputs to light the current G-buffer on Graphics while Compute produces the next snapshot. It bootstraps through the normal current-frame path after a toggle or target recreation and falls back to that path if history capture is not accepted.

Once the frame's GPU work is recorded and submitted, the graphics module advances the global bindless descriptor heap's deferred-free clock next to the device garbage collection (`device->getDescriptorHeap().advanceFrame()`). This recycles heap slots freed during scene mutation after `s_MaxFramesInFlight` frames so they return to the free list instead of leaking; it is harmless when nothing was freed. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

## GPU Timing and Telemetry

Renderer command recording includes GPU timing scopes such as frame, opaque regular, opaque CSG receiver surface, opaque CSG, shadow visibility, caustic photons, caustic resolve, surfel spawn, surfel age-free, surfel hash-build, surfel trace, surfel resolve, surfel upsample, deferred lighting, and AVBOIT passes. `RendererSystem` reserves query storage for the common scope set during resource validation so first-use timing does not depend on render-pass allocation. Shadow visibility timing covers the selected hardware/software shadow work, including the hybrid transparent software multiply pass when it runs.

The Graphics fallback retains one submission ticket for the complete frame. A dedicated async frame instead has one ticket per accepted prefix, ray-effect producer, AVBOIT slice, lighting/composite, and present packet. Its `render.frame` transaction begins in the prefix and is published only when the final Graphics present packet is accepted, so it measures the Graphics critical path rather than summing concurrent queue durations. When both queue timestamp domains are supported, `render.async_shadow_effects_overlap` reports the measured ray-effect/initial-AVBOIT intersection.

If a later async packet is rejected after the prefix was accepted, a non-publishing recovery endpoint retires the begun frame query instead of leaking it or publishing a partial frame. `RendererSystem` also implements `IFrameGraphContributor`, so frame graph capture can include renderer pass information when telemetry capture is enabled.
