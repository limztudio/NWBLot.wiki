# Renderer Feature Paths

NWBLot renderer paths are selected from device features and material/shader capabilities. Optional rendering features can select an implemented fallback path; descriptor transport is not optional.

The software/BVH ray tracing, shadow, caustic, and surfel-GI traversal paths share one per-mesh geometry source: the buffers are registered in the global descriptor heap and fetched through it rather than per-pass bounded arrays. The same contract now also carries raster mesh/frame data, shared scene/light buffers, deferred and AVBOIT inputs, CSG interval targets, and UI bindings. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap) for the ABI and migration details.

`VK_EXT_descriptor_buffer` is required. The global heap and every pipeline layout use descriptor-buffer layouts, including per-generation TLAS blocks for hardware paths. Descriptor indexing remains required for non-uniform shader heap indexing, but there is no descriptor-indexing or classic descriptor-set transport to fall back to. AVBOIT, CSG, caustic, surfel, BVH, and shadow paths select their resources through the same heap contract.

## Async Compute Lane

AsyncCompute is a logical renderer lane requested by default through `DeviceCreationParameters::enableAsyncComputeLane`. It becomes a dedicated Compute queue only when Vulkan exposes a separate compute-only family; otherwise the shared packet graph is routed through Graphics: `GraphicsPrefix` → `AsyncRayEffects` → `GraphicsEffects` → `DeferredLighting` → `DeferredComposite` → `GraphicsPresent`. Every packet uses the Graphics queue in that route, including the logically named `AsyncRayEffects` packet; accepted Graphics submissions and queue order preserve the dependencies. No alias queue, cross-queue wait, or cross-family ownership transfer is introduced. Callers can explicitly disable the request.

When the dedicated lane is effective, the Async producer packet contains shadow visibility, software-BVH caustics, and surfel GI on either trace backend. Hardware `dispatchRays` caustics instead run in the independent Graphics support packet, allowing them to overlap the Compute shadow/surfel work instead of extending its critical path. AVBOIT keeps its required Graphics raster phases but moves depth warp and integration to the Compute lane in a strict Graphics → Compute → Graphics → Compute → Graphics chain. Deferred lighting and composite then run on Compute; Graphics presents only the concurrent `compositeColor` result. Shadow, software-caustic, and surfel outputs remain Compute-local through lighting; the hardware caustic result uses its explicit Graphics-to-Compute state handoff. Target-hardware M4 validation still measures parity and critical-path behavior, and must revalidate the corrected hardware-caustic topology. See [Renderer Frame Flow](Renderer-Frame-Flow) and [Build and Verification](Build-and-Verification).

### Frame-lagged async lighting

`RendererSystem::setFrameLaggedAsyncLightingEnabled` enables an opt-in mode that is off by default. It requires the dedicated lane plus validated history targets and trades one frame of ray-effect latency for Graphics/AsyncCompute overlap. The renderer first uses the established current-frame schedule and captures an accepted Async history snapshot of shadow visibility, caustic irradiance, and surfel irradiance. Only that accepted snapshot token enables the active mode.

In an active frame, Graphics deferred lighting and composite consume the prior snapshot while AsyncCompute produces the current ray effects. Graphics presentation waits for both the Graphics composite and the current producer before an Async stash captures the next snapshot. The active mode keeps AVBOIT on Graphics rather than selecting the split async AVBOIT chain. A toggle, target recreation, missing history, or rejected history capture returns the next frame to the current-frame bootstrap path. See [Renderer Frame Flow](Renderer-Frame-Flow) and [Frame-lagged async-lighting target-hardware smoke](Build-and-Verification#frame-lagged-async-lighting-target-hardware-smoke).


## HDR10 Presentation

HDR10 is a project opt-in rather than a required device feature. A compatible surface selects the 10-bit Rec.2020/PQ swapchain; unavailable HDR10 colorspace or surface support retains SDR rather than disabling the renderer. The loader can force SDR with `--sdr`. See [HDR10 Presentation](HDR10-Presentation).
## Mesh Shader Path

Materials expose mesh and pixel stages for the ECS renderer.

When native mesh shaders are supported:

```text
MeshShader + PS
```

The renderer uses the material mesh stage directly.

Mesh resource creation establishes all persistent geometry descriptor-heap entries before the mesh can be cached or drawn. On a compute-emulation path it also establishes the emulation output buffer and its storage-buffer heap entry at that time. Material preparation and drawing only validate and consume those ready bindings; neither path may allocate descriptor handles mid-frame.

## Compute-Emulated Mesh Path

When native mesh shaders are unavailable:

```text
CS + PS
```

The renderer derives compute-emulation resources from the authored mesh shader. The material and shader asset remain the source of truth; authors do not need to maintain a separate compute material.

Smoke tests verify this path by checking logs for the selected `CS + PS` path and by rendering CSG/meshlet scenes on devices without native mesh shader support.

Compute emulation is not strictly tied to missing hardware: the renderer can also select `CS + PS` on a device that does support mesh shaders. The logs distinguish the two cases — one message says the mesh shader was compiled for compute emulation "because this device does not support mesh shaders", the other simply says `CS + PS through compute emulation`.

## Ray Tracing Capability

The ray tracing system queries:

- acceleration structures
- ray tracing pipeline
- ray query

When hardware support is present, it can build BLAS/TLAS resources. Shadow visibility currently uses inline RayQuery compute; other ray tracing work can still depend on the reported pipeline capability.

Runtime logs report capability once. The log line is:

```text
RendererSystem: ray tracing capability - accel struct {}, pipeline {}, ray query {}
```

where the three `{}` are filled with the boolean results of the accel-struct, pipeline, and ray-query feature queries.

## Hardware RayQuery Shadow Path

When acceleration structures and ray query support are active, the renderer can:

- build per-mesh BLAS resources
- build scene TLAS resources
- build shared per-instance shadow material records for the software shadow, GI, and caustic paths
- prepare the inline RayQuery shadow heap-slot context
- create the inline RayQuery opaque shadow compute pipeline
- create the inline RayQuery soft opaque half-resolution trace pipeline
- trace opaque soft visibility into the shared soft-shadow resolve chain when those resources are ready
- fall back to a direct full-resolution opaque trace if the soft chain is unavailable for the frame

Shadow selection uses acceleration structures plus ray query. Ray tracing pipeline support is still reported as a graphics capability, but this shadow path is an inline RayQuery compute path rather than an RT pipeline/shader-table path.

The hardware RayQuery pass is intentionally opaque-only. It treats any opaque hit as fully shadowed and skips transparent hits. That keeps the hardware path binary and order-independent, avoiding colored-transmittance errors from hardware/software triangle-crossing differences at grazing transparent silhouettes.

### Opaque fast path

During TLAS construction, each non-transparent occluder is marked `FORCE_OPAQUE`. The hardware shadow query then uses `RAY_FLAG_ACCEPT_FIRST_HIT_AND_END_SEARCH`: fixed-function traversal commits the first opaque hit and stops, so the common opaque path does not invoke a per-candidate shader callback or load per-instance material data. A committed triangle therefore means fully blocked; no committed hit means lit.

Transparent occluders remain non-opaque. The hardware query drains those candidates without committing them, so traversal can still find an opaque blocker behind glass. Their coloured transmittance continues to come from the existing software shadow traversal, preserving the hybrid opaque-mask × transparent-RGB contract below.

Hardware shadow slot `7` is intentionally unused. It formerly held the per-instance occluder-material table, but the fast path no longer reads it; the shared shader ABI keeps legacy slot values stable rather than renumbering them. The shared instance-material buffer remains required by software shadows, GI, and caustics through their own heap-slot contexts.

The former per-mesh geometry descriptor arrays (index, attribute, position, and SW node buffers) were **removed** from local resource layouts and routed through the global [Bindless Descriptor Heap](Bindless-Descriptor-Heap). The shadow instance record (`NwbRtInstanceMaterialGpu`) carries per-buffer heap slots, while its former GPU `meshSlot` word is ABI-reserved; every trace pass reads geometry through `NwbHeapRawBuffer` / `NwbHeapBvhNodes`. The removed `MESH_*` values remain gaps in the shared shader ABI, never values to renumber. This also retired the fixed 32-mesh (hardware) / 64-mesh (software) scene cap the inline-RayQuery compute descriptor budget had forced; the per-mesh backing arrays are now dynamic.

### Manual A/B workflows

The retired opaque-fast-path scripts are not part of `main`. Reproducible manual workflows now use the discovered root commands `async-shadow-m4`, `bindless-parity <soft-shadows|caustics|surfel-gi>`, and `frame-lagged-async-lighting`. They retain captures, logs, timing tables, diff images, and reports locally under `.cozter/out/ab-results/`; see [Build and Verification](Build-and-Verification).

When soft-shadow resources are ready, the hardware path runs `shadow_rayquery_soft_cs`: one half-resolution thread casts cone-jittered opaque RayQuery samples from the light's physical source and writes the averaged result into the same `shadowSoftHalfA` target used by the software soft trace. The shared geometry downsample, optional temporal reproject-merge, scalar a-trous denoise, and bilateral upsample chain then writes the full-resolution visibility target consumed by deferred lighting. A zero-radius light samples the axis exactly and collapses to the hard-shadow result through the same chain.

If the hardware soft path cannot be prepared, the renderer falls back to the direct full-resolution RayQuery trace for that frame. That fallback writes one opaque visibility sample per output pixel directly into the visibility array.

When the scene also contains transparent occluders, the renderer builds the software shadow BVHs even on RT hardware. If the soft transparent resources are ready, the colored transparent signal is traced with the software transparent path, denoised through the RGB soft-shadow resolve, and fold-multiplied during the shared upsample:

```text
final shadow visibility = soft opaque visibility * soft transparent RGB transmittance
```

If that soft transparent fold is not available, the renderer falls back to the older hybrid multiply: a software traversal pass traces transparent colored transmittance and multiplies it onto the hardware-written opaque mask. Opaque-only hardware scenes skip the software shadow BVH work.

## Software GPU BVH Shadow Path

When the acceleration-structure plus RayQuery shadow path is unavailable, the renderer can fall back to a software/GPU-BVH path.

Software path work includes:

- per-mesh BVH build or refit
- BVH bitonic sort resources
- scene BVH buffers
- per-mesh normal/UV attribute buffers for hit shading
- per-instance shadow material records
- software shadow compute pipelines
- software shadow heap-slot context
- soft-shadow geometry, resolve, and reproject resources when the shared soft path is available
- GPU traversal into the same full-resolution shadow visibility target

In standalone fallback mode, the software path first writes a full-resolution opaque pre-pass so the visibility target always has a hard opaque mask. In hybrid RT mode, software shadow traversal runs only when transparent occluders exist and multiplies transparent transmittance onto the hardware opaque mask.

Transparent hits evaluate the material surface hook through the generated transmittance dispatch and keep tracing; opaque hits terminate standalone software traversal. The integrator pairs transparent intervals with geometric face normals while preserving the material hook's shading normal input, so hard normals stay stable in transparent shadow paths.

The software path has a transparent-shadow coarse/refine economizer. The adaptive path traces a coarse transparent layer, classifies full-resolution pixels from the coarse neighbourhood, and either interpolates flat regions or re-traces edge pixels. The compact mode appends only edge pixels and runs them through an indirect trace pass so edge rays launch coherently. These transparent settings are fixed in renderer state today: adaptive on, compact on, edge threshold `0.1`, and edge-fraction stats off by default.

The software path also supports the full soft-shadow resolve path, using the same denoise and upsample chain that the hardware soft path feeds:

- the opaque soft trace writes a half-resolution cone-jittered visibility sample for every active shadow slot
- a slot-independent geometry downsample packs receiver normal, camera distance, and validity for the resolve
- the temporal reproject-merge can accumulate the noisy half-resolution trace through a previous-frame `worldToClip` matrix
- the scalar `shadow_resolve_cs` path runs prepare, one half-resolution a-trous wavelet pass, and bilateral upsample
- the transparent soft path traces a separate colored half-resolution transmittance signal, denoises it with the RGB `shadow_resolve_rgb_cs` variant, and multiply-folds it onto the opaque result

Debug builds may run BVH self-tests. There are three self-test functions:

- BVH sort
- BVH build (which also validates refit as a second phase)
- scene BVH

The per-mesh and scene traversal nodes use the float `NwbBvhNode` ABI shared by the BVH build shaders and runtime software shadow, caustic, and surfel-GI traversal. The shader node is a 32-byte, two-`float4` std430 record with float AABB bounds and child or leaf indices; the C++ mirror is `NwbBvhNodeGpu`. Node quantization was measured and reverted for the current shadow workload, so `NwbBvhNodeQ` and `NwbBvhRefBounds*` should not return without fresh evidence.

Software shadow traversal is front-to-back at both scene and per-mesh levels. Each internal-node visit ranks children by ray-entry distance, descends the near child inline, and pushes only the far child. Opaque hits and near-zero transparent transmittance therefore terminate earlier, while transparent order remains stable because crossings are integrated per occluder and sorted during finalization. Triangle index fetches use contiguous `Load3` reads.

The shadow traversal tests each scene or mesh root AABB once, then relies on the parent child-ranking slab test for every descended or stacked child. Internal nodes still test both children because their tight boxes can miss a padded parent. The 2026-07-08 A/B for dropping the loop-top per-node slab re-test was correctness-preserving but below the host's GPU timing floor: `render.shadow_visibility` moved from 4.679 ms to 4.603 ms while unrelated control passes drifted by similar amounts.

The shared soft-shadow resolve deliberately uses a single scalar a-trous pass for the opaque signal. That keeps only the dilation-1 half-resolution tap; temporal reproject-merge and bilateral upsample carry the wider reconstruction. The July 2026 same-HEAD software A/B moved `render.shadow_visibility` from 4.549 ms to 4.023 ms with flat controls, accepting more penumbra grain on curved self-shadow and disoccluded regions.

The CPU-built scene/instance BVH now chooses split axis and split position with a fixed-grid binned SAH over all three centroid axes. Production builds weight each instance leaf by primitive count, so a large mesh instance biases the tree like a large primitive. Degenerate centroid ranges fall back to a median split so the builder never produces an empty side.

## Refractive Caustic Path

Refractive materials can participate in caustic rendering when they are marked with the material `refractive` flag and the scene has at least one light with a caustic slot. The flag is separate from `transparent`; material `.surface` code provides the actual IOR, thickness, transmission, and tint values used by the shader paths.

Both ray tracing backends have caustic photon producers:

- hardware ray tracing dispatches a ray-generation shader over the scene TLAS
- software fallback dispatches a compute shader over the software scene BVH and per-mesh BVHs

Both producers use the same photon push-constant layout, target refractive instance bounds, trace iterative refraction through the material surface data, and splat RGB flux into the same integer screen-space accumulator. The shared resolve pass converts that accumulator into the caustic irradiance texture that deferred lighting samples. The per-mesh geometry (node, position, index, attribute buffers) is registered in the global [Bindless Descriptor Heap](Bindless-Descriptor-Heap) at BVH-build and fetched by both producers through the pinned heap set, mirroring the shadow and GI paths.

The photon producers emit a 2x temporal-reuse checkerboard. `gridSide` is the full square emission grid, `photonCount` is the per-frame half budget, and `frameIndex & 1` selects which `(column ^ row)` parity is emitted this frame. Dispatch dimensions are halved instead of launching discarded threads. The complementary phase covers the other half on the next frame; jitter is keyed to the full-grid cell so stratification stays stable, and doubled per-photon flux keeps the steady-state accumulator energy unchanged.

The resolve itself remains spatial: there is no image-space reprojection or motion-vector history. The renderer first runs a geometry downsample pre-pass into a half-resolution receiver cache, prepares accumulator flux into half-resolution irradiance, runs five edge-aware a-trous wavelet passes through two half-resolution ping-pong targets, then edge-aware upsamples into the full-resolution irradiance target.

The accumulator can optionally hold splat-space temporal history. `NWB_CAUSTIC_TEMPORAL_DECAY` is read once, defaults to `0.85`, clamps to `[0, 1)`, and disables temporal behavior at `0` or below. When temporal decay is enabled, the first enabled frame or post-resize frame clears the accumulator; later frames decay the fixed-point accumulator in place before adding this frame's photons. The resolve scales effective intensity by `1 - decay` so static caustic brightness stays unchanged while moving caustics smooth out sparkle. The irradiance target is still cleared to black every frame; black is the additive identity, so a frame with no resolved caustic work is a no-op for lighting.

Skinned refractors use a per-frame normal repack path so ray-traced shadows and caustics read live deformed normals instead of bind-pose attributes.

## Surfel GI Path

Diffuse global illumination is produced by a persistent surfel field rather than a world-grid DDGI volume. The path is enabled once ray-tracing scene data is resident. The software trace reuses the same software scene nodes, instance records, mesh BVHs, material typed buffer, and light list used by software shadow and caustic paths. The hardware trace is an inline RayQuery twin that walks the scene TLAS, reads the same light/material context, and writes the same surfel records.

The surfel field lives in renderer ray tracing state:

- `surfel_pool`: persistent `NwbSurfel` records with position, normal, 2-band SH irradiance, age, and links
- `surfel_cell_head`: a world-hash table of linked-list heads
- `surfel_counter`: bump top and free-list top
- `surfel_free_list`: recycled surfel ids
- previous-frame pool and cell-head snapshots for stable surfel-to-surfel bounce gathering
- `surfel_trace_indirect_args`: `DispatchIndirectArguments` generated from the live surfel count
- `surfelIrradianceHalf`: half-resolution screen-space resolve target
- `surfelIrradiance`: full-resolution screen-space resolve target owned by deferred frame targets

Per frame, the renderer runs age-free, hash-build, spawn, trace-buildargs, trace, half-resolution resolve, and full-resolution upsample passes. Spawn reads the G-buffer world position and normal and claims at most one surfel per empty hash bucket, which keeps cell walks deterministic and avoids the overstuffed-cell flicker that the grid replacement was designed to remove. Trace uses 64 hemisphere rays per live surfel workgroup, traces all surfels on the bootstrap frame, and then uses the update divisor for steady-state round-robin work. The build-args pass makes this an indirect dispatch keyed to the live bump counter instead of fixed pool capacity. Resolve gathers the hash into `surfelIrradianceHalf`, and the upsample pass reconstructs `surfelIrradiance` with surface-gated G-buffer guidance.

### Subgroup Reduction Guardrail

`NWB_SURFEL_USE_WAVE_REDUCE` preserves an A/B-only wave-intrinsic SH reduction beside the portable groupshared reduction. It is disabled on `main`: its 64-thread surfel group is safe only when it exactly matches a 64-lane subgroup, so it is not a valid portable selection for a 32-lane device. The AMD/RADV capture found the alternative performance-neutral for the surfel trace, and the source remains available for a future capability-gated implementation or hotspot investigation.

The deferred lighting path samples the full-resolution resolved texture, not the writable surfel pool. Alpha zero means no surfel contribution and falls back to hemi-ambient, so a disabled or unprepared surfel path is a no-op. Hardware RayQuery and software BVH surfel tracing are parallel producers behind the same consumer contract.

On the software side, surfel GI reuses the same float software scene/per-mesh BVH data as the shadow and caustic paths. The hardware RayQuery twin reads TLAS plus hardware-resident per-mesh position/index buffers, but both producers write the same surfel records and use the same indirect trace argument buffer.

Software and hardware surfel trace contexts are uniform heap entries that carry slots for BVH data, surfel state, G-buffer inputs, the free list, and snapshots. Shared GI trace includes resolve those slots through the global [Bindless Descriptor Heap](Bindless-Descriptor-Heap); there are no pass-local resource bindings or per-mesh descriptor arrays.

## Visibility And Caustic Target Rules

Deferred lighting always samples shadow visibility. Therefore:

- hardware RayQuery writes through the shared half-resolution soft resolve when available, or through a direct full-resolution trace fallback
- hybrid software BVH folds transparent RGB transmittance through the soft transparent resolve when available, or multiplies it onto the opaque mask as a fallback
- standalone software BVH writes a full-resolution hard opaque mask when the hardware RayQuery shadow path is unavailable
- the software soft path may overwrite active slot lights with denoised soft opaque visibility and fold denoised transparent transmittance onto it
- otherwise renderer clears it to all-lit white

This avoids stale occlusion data affecting later frames.

Deferred lighting also samples caustic irradiance. Therefore:

- hardware RT and software BVH caustic producers write the same accumulator and resolve into the same irradiance target
- the irradiance target is cleared to black before caustic work each frame
- the accumulator is cleared each frame only when temporal decay is disabled; with temporal decay enabled it persists and is decayed before the next photon splat

This keeps additive caustic lighting deterministic while allowing temporal smoothing to live only in the fixed-point splat accumulator.

Deferred lighting also samples surfel GI irradiance. Therefore:

- the surfel resolve target is cleared to black before surfel work
- the half-resolution surfel resolve target is an intermediate and the full-resolution target remains the lighting contract
- the surfel pool and hash persist across frames and are not tied to window-size target lifetime
- the lighting path treats alpha zero as a fallback to hemi-ambient
- surfel-to-surfel bounce gathering reads previous-frame snapshots, not the live pool being mutated

## Vulkan Device Policy

Windowed Vulkan initialization rejects CPU/software devices, including lavapipe. Native mesh-shader mode remains disabled unless the selected physical device reports the required support.

### Capability Gates

Feature reporting reflects active device capability, not extension-name presence alone. A reported optional Vulkan path requires its extension to be enabled, its corresponding feature bit to be enabled in the `vkCreateDevice` feature chain, and—where the path uses extension commands—the required Volk entry points to be available. Dependent paths also check their prerequisites: ray-tracing pipeline and RayQuery require active acceleration-structure support, and advanced ray-tracing extensions retain their own feature gates.

Meshlet support specifically requires the `meshShader` feature plus `vkCmdDrawMeshTasksEXT`; `taskShader` is enabled opportunistically and is not required for the `MS + PS` path. Cooperative-vector inference and training remain separate feature queries, each gated by the enabled cooperative-vector bits and the required conversion/property entry points. This prevents an advertised extension with a disabled feature bit or missing command surface from selecting an unusable renderer path.

Important feature queries include:

- meshlets
- ray query
- acceleration structures
- ray tracing pipeline
- sampler feedback
- variable rate shading
- shader specializations
- virtual resources
- cooperative vector support
- advanced ray tracing extensions

Two details are worth noting: "cooperative vector support" is actually two separate queries (inferencing and training), and "sampler feedback" and "virtual resources" exist in the feature enum but the Vulkan backend currently reports them as unsupported.

## Specialization Data

Vulkan specialization setup uses aligned `u32` payloads with byte-counted `VkSpecializationInfo::dataSize`. This is important because specialization constants are part of pipeline creation and must be ABI-stable.

## GPU Crash Diagnostics

GPU fault injection is opt-in via `NWB_ENABLE_GPU_FAULT_INJECTION`. The runtime gate is the numeric `NWB_DEBUG_GPU_FAULT_INJECTION` environment value:

- unset or `0`: disabled
- any nonzero unsigned value: injected fault address

Device-lost handling captures the crash before debug-trapping error logs. AMD `VK_EXT_device_fault` vendor bytes are packaged as `gpu_crash.rgd`, NVIDIA Aftermath dumps as `gpu_crash.nv-gpudmp`, and the crash path should always emit at least a minimal `gpu_crash.txt`. A loss observed during submit, queue/timeline wait, acquire, present, or device-idle becomes a sticky renderer-facing state: the renderer stops issuing dependent recovery work and requests device recreation instead of trying to reuse indeterminate resources.

## Testbed Observed Path

As a concrete example of feature selection, a Linux debug Testbed smoke run on RADV (`AMD BC-250 (RADV GFX1013)`) showed:

- native mesh shaders were not activated on this device
- the renderer selected compute-emulated mesh processing (`CS + PS`)
- ray tracing was active: acceleration structures, ray tracing pipeline, and ray query were all reported as true

The exact device and selection depend on the GPU and driver, so treat this as one illustrative result rather than a fixed expectation. See [Testbed](Testbed) for the smoke context.
