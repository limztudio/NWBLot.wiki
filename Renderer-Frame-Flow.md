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

### Declarative frame execution plan

`FrameExecutionPlan` is the single, bounded declaration of the renderer's frame packet graph. It is not a general-purpose frame graph: it resolves the renderer's constrained Graphics-queue and dedicated-AsyncCompute schedules from the effective Compute lane, transparent-renderer presence, and the optional lagged-lighting history state.

For each resolved frame, the plan owns:

- packet lane selection and packet-to-packet predecessor edges
- external accepted-token dependencies, including prior lagged-lighting history
- work-to-packet and command-list routing
- ordered submission batches
- packet timing participation

`RendererSystem` still records the work and owns resource-state handoffs, temporal commits, history lifetime, and recovery. This split keeps packet topology, command-list routing, submission ordering, and timing boundaries from becoming parallel sets of renderer conditionals.

The normal dedicated schedule records these logical stages:

1. **Graphics prefix:** mesh-view setup, scene-shading setup, deferred/CSG clears, opaque material and CSG G-buffer work, then one normalization pass for the G-buffer and trace inputs.
2. **Async producer packet:** hardware RayQuery or software-BVH shadow visibility, software-BVH caustics when hardware caustics are not selected, and surfel GI on either trace backend.
3. **Graphics support/effects:** hardware `dispatchRays` caustics when selected, plus either one Graphics effects packet or—when normal dedicated scheduling has transparent renderers—the hybrid AVBOIT chain: Graphics pre-raster, AsyncCompute depth warp, Graphics extinction raster, AsyncCompute integration, and Graphics accumulation raster.
4. **Deferred finish:** deferred lighting followed by deferred composite. Normal dedicated scheduling runs these on AsyncCompute; active lagged-lighting scheduling runs them on Graphics.
5. **Graphics present:** samples `compositeColor` into the presentation framebuffer.

The G-buffer packet includes draw gathering, material/CSG uploads, interval peel and combine work, regular and CSG draws, and interval caps. After normalization, the producer and Graphics support/effects branches start from known compatible state. Hardware caustics use the latter branch so they can overlap Compute shadow/surfel work. The AVBOIT cross-lane edges are intentionally serialized at each raster/dispatch boundary, while the initial Graphics pre-raster packet can overlap the ray-effect producer. Every fan-in rejects a conflicting resource state, sharing contract, or exclusive owner instead of inferring one.

A `CommandListResourceStateHandoff` is a state-tracker seed, not synchronization or a resource-lifetime guarantee. It captures final texture/buffer state together with queue-sharing and exclusive-owner metadata. A separate accepted `QueueSubmissionToken` establishes execution completion: ordered submission is sufficient on one queue, while distinct queues wait on the producer timeline. `open()` and `close()` without a handoff retain their single-command-list behavior; `reset()` invalidates and clears a reusable handoff.

### Graphics queue route (no dedicated AsyncCompute)

When the async-compute lane is explicitly disabled or no dedicated compute-only family is available, the plan retains the standard ordered packet chain:

```text
GraphicsPrefix → AsyncRayEffects → GraphicsEffects → DeferredLighting → DeferredComposite → GraphicsPresent
```

Every packet is routed through Graphics in this mode. `AsyncRayEffects` is a logical packet name, not evidence that a Compute queue exists. Accepted Graphics submissions and queue order preserve the plan dependencies, so the renderer has one packet topology rather than a separately maintained fallback path. No alias queue, cross-queue wait, or cross-family ownership transfer is introduced.

### Normal dedicated async compute

`DeviceCreationParameters::enableAsyncComputeLane` requests AsyncCompute by default. When that request resolves to a dedicated Compute family, the renderer submits an accepted Graphics/Compute topology:

1. **Graphics prefix** records setup, G-buffer, and normalization.
2. **Async producer** waits for the prefix and records shadow visibility, software-BVH caustics when selected, and surfel GI. Hardware `dispatchRays` caustics instead use the independent Graphics support branch.
3. **Graphics support/effects** starts without waiting for the producer. It records hardware caustics when selected and follows the Graphics → Compute → Graphics → Compute → Graphics AVBOIT dependency chain when transparent renderers require it.
4. **Async lighting and composite** wait for both producer branches, then run in Compute queue order. Shadow, software-caustic, and surfel outputs remain Compute-local; the hardware caustic result arrives through its Graphics-to-Compute state handoff. Lighting writes concurrent `opaqueColor` and composite writes concurrent `compositeColor`.
5. **Graphics present** waits only for the composite token and samples `compositeColor` into the presentation framebuffer.

The shared G-buffer, scene, tracing, descriptor-buffer, AVBOIT work buffers, and geometry inputs use Graphics/AsyncCompute concurrent sharing only when the effective families differ. `shadowVisibility`, software-caustic resources, `surfelIrradiance`, and their private scratch/history remain exclusive to Compute because deferred lighting consumes them there. A selected hardware caustic result is produced on Graphics and handed off explicitly to Compute lighting. `opaqueColor` and `compositeColor` are concurrent cross-lane resources; Graphics imports only the latter for presentation. If a dependent packet is rejected after prior work has been accepted, a Graphics frame-recovery submission waits on the latest accepted Compute token when one exists before reuse. If that recovery cannot be accepted, rendering is suspended and device recreation is requested rather than guessing resource state or execution completion.

That scheduling contract is:

~~~mermaid
flowchart TD
    Validate["validateResources"]
    Prepare["prepareResources"]
    ShadowPrep["Shadow preparation<br/>Graphics submission"]
    Dedicated{"Dedicated AsyncCompute<br/>effective?"}
    GraphicsRoute["Graphics queue route<br/>six ordered Graphics packet submissions"]
    GraphicsPrefixRoute["GraphicsPrefix"]
    GraphicsRayRoute["AsyncRayEffects"]
    GraphicsEffectsRoute["GraphicsEffects"]
    GraphicsLightingRoute["DeferredLighting"]
    GraphicsCompositeRoute["DeferredComposite"]
    GraphicsPresentRoute["GraphicsPresent"]
    Prefix["Graphics prefix submission<br/>setup, G-buffer, normalize"]
    Compute["Async producer<br/>shadow, software caustics, surfel GI"]
    Effects["Graphics support/effects<br/>hardware dispatchRays caustics; one packet, or hybrid AVBOIT:<br/>Gfx pre → Compute warp → Gfx extinction<br/>→ Compute integration → Gfx accumulation"]
    Finish["Async lighting + composite<br/>writes compositeColor"]
    Present["Graphics present<br/>samples compositeColor"]

    Validate --> Prepare --> ShadowPrep --> Dedicated
    Dedicated -->|no| GraphicsRoute
    GraphicsRoute --> GraphicsPrefixRoute --> GraphicsRayRoute --> GraphicsEffectsRoute --> GraphicsLightingRoute --> GraphicsCompositeRoute --> GraphicsPresentRoute
    Dedicated -->|yes| Prefix
    Prefix --> Compute
    Prefix --> Effects
    Compute --> Finish
    Effects --> Finish
    Finish --> Present
~~~

### Frame-lagged async lighting

`RendererSystem::setFrameLaggedAsyncLightingEnabled(true)` is opt-in and off by default. It requires a dedicated Compute lane and valid lagged-history targets. The mode intentionally trades one frame of shadow, caustic, and surfel-GI latency for overlap: Graphics lights the current G-buffer from an accepted prior snapshot while the current Graphics/AsyncCompute producer branches prepare the replacement snapshot.

After each enable or target recreation, the renderer bootstraps through the normal dedicated schedule. After the final Graphics presentation packet accepts, an execution-only AsyncCompute stash packet copies the three ray-effect outputs into history. Only an accepted stash token can activate lagged lighting on a later frame.

On an active-history frame:

1. Graphics prefix and the Async ray-effect producer start from the current frame's normalized inputs.
2. Graphics effects remain on Graphics; the split Async AVBOIT chain is deliberately not selected in this mode.
3. Graphics deferred lighting waits for the Graphics effects packet and the accepted **prior** history token, rather than the current producer. Graphics composite follows it.
4. Graphics presentation waits for both the composite and the current Async producer, preserving the cross-frame resource lifetime boundary.
5. The Async stash runs after accepted presentation and becomes the next frame's external history dependency.

If no dedicated lane exists, the renderer uses the Graphics queue route and creates no lagged-history stash. If the history is absent, invalidated, or its capture is rejected, the plan remains on the established current-frame path until a new bootstrap stash is accepted. A dependent active-history lighting packet never substitutes a missing external token.

~~~mermaid
flowchart TD
    Prefix["Graphics prefix"]
    Producer["Async ray effects<br/>current shadow, caustics, surfel GI"]
    Effects["Graphics effects<br/>including AVBOIT when needed"]
    History["Accepted prior history<br/>shadow, caustic, surfel"]
    Lighting["Graphics deferred lighting"]
    Composite["Graphics deferred composite"]
    Present["Graphics present"]
    Stash["Async history stash<br/>for next frame"]

    Prefix --> Producer
    Prefix --> Effects
    Effects --> Lighting
    History --> Lighting
    Lighting --> Composite --> Present --> Stash
    Producer --> Present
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

On the Graphics queue route, shadow work runs in the logically named `AsyncRayEffects` packet after the Graphics prefix. With an effective dedicated AsyncCompute lane, that producer packet writes the same target and Compute deferred lighting consumes it later on that lane. Common inputs are concurrently shared, while `shadowVisibility` and soft-shadow scratch/history stay Compute-local across the frame and next-frame reuse.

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

On the Graphics queue route, caustic work runs in the `GraphicsEffects` packet after `AsyncRayEffects`. With a dedicated AsyncCompute lane, software-BVH caustics run in the Compute producer, while hardware `dispatchRays` caustics run in the independent Graphics support/effects packet and overlap Compute shadow/surfel work. The hardware result is handed off to Compute deferred lighting; software caustic resources, including their accumulator, resolve/history, geometry cache, and resolved full-resolution `causticIrradiance`, stay Compute-local through lighting.

During render:

- hardware ray tracing writes caustic photons when acceleration structure support is active and caustic resources are ready
- software GPU BVH traversal writes caustic photons when hardware ray tracing is unavailable but software resources are ready
- both caustic producers emit only one checkerboard half of the full photon grid per frame and alternate `frameIndex` phases
- otherwise the irradiance image remains black after the per-frame clear

Both producers write a shared RGB integer accumulator. With `NWB_CAUSTIC_TEMPORAL_DECAY` enabled, that accumulator persists as splat-space temporal history: it is cleared on the first enabled frame or after resize, then decayed in place before each new photon splat. With temporal decay disabled, it is cleared each frame. The producers halve the per-frame photon work by selecting alternating checkerboard parities of the full grid; per-photon flux is normalized so the two-frame union preserves steady-state brightness. The common resolve path first downsamples receiver world/depth state into a half-resolution geometry cache, then converts accumulator flux into half-resolution irradiance, runs five spatial a-trous wavelet passes through half-resolution ping-pong targets, and edge-aware upsamples into the full-resolution irradiance target. Deferred lighting samples the result before tone mapping and multiplies it by receiver albedo.

## Surfel GI

On the Graphics queue route, surfel GI runs in the `AsyncRayEffects` packet on Graphics before `GraphicsEffects` and deferred lighting. With a dedicated AsyncCompute lane, the whole surfel chain joins the Compute packet on both trace backends: its hardware path is an inline RayQuery compute shader, not `dispatchRays`. The resolved indirect irradiance remains on Compute for deferred lighting.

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

The composite pass combines opaque and AVBOIT output into linear `compositeColor`. On the normal dedicated schedule, deferred lighting and composite are Compute dispatches; the final Graphics pass applies the effective presentation encoding. SDR uses the presentation attachment's sRGB conversion, while HDR10 converts Rec.709 scene color to Rec.2020/PQ before writing the 10-bit surface. The normal dedicated schedule has lighting wait for AVBOIT while Compute queue order already follows the ray-effect producer. The active lagged-lighting schedule instead runs lighting and composite on Graphics against the prior accepted ray-effect history; see [Frame-lagged async lighting](#frame-lagged-async-lighting) and [HDR10 Presentation](HDR10-Presentation).

Once the frame's GPU work is recorded and submitted, the graphics module advances the global bindless descriptor heap's deferred-free clock next to the device garbage collection (`device->getDescriptorHeap().advanceFrame()`). This recycles heap slots freed during scene mutation after `s_MaxFramesInFlight` frames so they return to the free list instead of leaking; it is harmless when nothing was freed. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

## GPU Timing and Telemetry

Renderer command recording includes GPU timing scopes such as frame, opaque regular, opaque CSG receiver surface, opaque CSG, shadow visibility, caustic photons, caustic resolve, surfel spawn, surfel age-free, surfel hash-build, surfel trace, surfel resolve, surfel upsample, deferred lighting, and AVBOIT passes. `RendererSystem` reserves query storage for the common scope set during resource validation so first-use timing does not depend on render-pass allocation. Shadow visibility timing covers the selected hardware/software shadow work, including the hybrid transparent software multiply pass when it runs.

Both routes use a timing ticket for every timed packet. The Graphics queue route serializes timed prefix, ray-effect, effects, lighting, composite, and present packets on Graphics; a dedicated async frame routes the same packet graph across Graphics and Compute and can split the effects batch into AVBOIT slices. Packet identity is the timing key, so a normal plan change cannot leave a second timing-routing table behind; the optional history stash is execution-only and has no timing ticket. The `render.frame` transaction begins in the prefix and is published only when the final Graphics present packet is accepted, so it measures the Graphics critical path rather than summing concurrent queue durations. On a dedicated route with both queue timestamp domains, `render.async_shadow_effects_overlap` reports the measured ray-effect/initial-AVBOIT intersection; that async-only scope is absent when work is serialized on Graphics.

If a later frame packet is rejected after the prefix was accepted, a non-publishing frame-recovery submission retires the begun frame query instead of leaking it or publishing a partial frame. If recovery cannot be accepted, the renderer requests device recreation. `RendererSystem` also implements `IFrameGraphContributor`, so frame graph capture can include renderer pass information when telemetry capture is enabled.
