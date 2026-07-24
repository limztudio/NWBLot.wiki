# Bindless Descriptor Heap

NWBLot routes resource access through a single **Device-owned global descriptor heap** addressed by an opaque 32-bit `GpuDescriptorHandle`. The heap is now *live* in the production frame loop and is the first production bindless consumer's backing store: the per-mesh geometry buffers shared by the software/BVH ray tracing, shadow, caustic, and surfel-GI passes. In parallel, selected conventional binding layouts can use the optional Vulkan descriptor-buffer path. It is a separate binding-set mechanism, not a replacement implementation of `GpuDescriptorHeap`.

Design lives in the repository under `docs/design/bindless-phase1-rhi-heap.md` and `docs/design/bindless-phase2-per-mesh-buffers.md`; this page is the wiki-facing summary of the live global heap, its per-mesh migration, and the current Phase 3 descriptor-buffer rollout.

## Goal

Build **one Device-owned global descriptor heap** exposed through a single opaque 32-bit handle, `GpuDescriptorHandle`. Every "index a resource in a shader" path is intended to go through that handle. A caller — C++ or shader — that holds a `GpuDescriptorHandle` never knows or cares which Vulkan backend is live.

## Global Heap Backends

The global heap itself has **two interchangeable Vulkan backends behind one identical API**:

- **Backend A — descriptor indexing** (`VK_EXT_descriptor_indexing`, core in Vulkan 1.2). This is the *primary, guaranteed* backend. It is assembled almost entirely from RHI code that already exists.
- **Backend B — descriptor heap** (`VK_EXT_descriptor_heap`). This is an *optional accelerator* (D3D12-parity), selected only when the extension is present. The `DescriptorHeapManager` machinery exists but stays dormant when the extension is absent.

### Why descriptor indexing is the foundation

Device-selection code **rejects any GPU** lacking:

- `descriptorIndexing`
- `runtimeDescriptorArray`
- `descriptorBindingPartiallyBound`
- `descriptorBindingVariableCount`
- `shaderSampledImageArrayNonUniformIndexing`

So if the device is running the engine at all, the full descriptor-indexing bindless toolkit is present. There is no fallback to worry about.

`VK_EXT_descriptor_heap` is **optional**: it is a plain `bool` capability flag, not a required extension. `DescriptorHeapManager::initialize()` early-outs to *disabled* when the flag is false. Backend B therefore accelerates on supporting hardware but is never a correctness gate.

## Phase 1 — The RHI Primitive

Phase 1 stood up the primitive and initially proved it round-trips, without touching any renderer shader, removing the classic binding-set path, or migrating any draw/dispatch.

- **The deliverable is the handle contract.** `GpuDescriptorHeap` is constructed on the `Device` and exposes `allocate(class)`, `write(handle, BindingSetItem)`, `free(handle)`, and `advanceFrame()`.
- **Historical validation.** The Phase 1 rollout originally used a renderer-internal `gpu_descriptor_heap_selftest.cpp` host and `bindless_roundtrip_cs` kernel to exercise allocation, write, deferred free, and reallocation. That test infrastructure was retired from `main`; it is no longer a current smoke hook or source file. The live heap is instead exercised by the production RT/GI/shadow/caustic consumers described below.

Phase 1 was intentionally scope-narrow: no production consumer yet.

## Phase 2 — First Production Consumer (RT / GI / Shadow / Caustic)

Phase 2 made the heap *live* and migrated a real production consumer: the **20 bounded per-mesh descriptor arrays** (backed by 7 pointer-arrays, all `STORAGE_BUFFER`) shared by the six RT/GI/shadow/caustic passes. The classic per-mesh binding paths were deleted and the bounded arrays replaced by heap fetches. This retired the first slice of the classic per-mesh binding path and removed the **32-mesh (HW) / 64-mesh (SW) scene cap** that the inline-RayQuery compute descriptor budget had forced.

### Why this was the right first target

A full inventory showed the target was homogeneous and bounded: exactly 20 arrays across 6 layouts and 3 source files, all `STORAGE_BUFFER` (17 `ByteAddressBuffer` raw SRVs + 3 `StructuredBuffer<NwbBvhNode>`), with zero images, samplers, or accel-structs. So Phase 2 rode the one descriptor class Phase 1 had proven end-to-end and stayed narrow — the naive worry that per-mesh textures had to be migrated first was false.

### What changed in the primitive (prerequisites)

Four small items landed with the first Phase-2 commit:

- **P1 — Heap went live.** `m_gpuDescriptorHeap.initialize(heapDesc)` is now called in the production device path (`core/graphics/vulkan/device.cpp`). Default `resourceCapacity` is ample (the domain needs ≤ ~350 resource slots). During rollout, the now-retired round-trip test also allocated from that live heap; current production registration is the active consumer.
- **P1 — Frame driver.** A live heap needs `advanceFrame()` once per frame so freed slots recycle through the deferred-free quarantine. `core/graphics/module.cpp` calls `device->getDescriptorHeap().advanceFrame()` next to the device garbage collection each frame.
- **P2 — Pinned reserved fixed sets 8 / 9.** `BindlessLayoutDesc` gained an explicit descriptor-set index, and `createPipelineLayoutForBindingLayouts` places each descriptor set at its explicit index, gap-filling sets `0..7` with a cached empty `VkDescriptorSetLayout`. The resource table is set **8**, the sampler table set **9**. With `maxBoundDescriptorSets = 32` on the BC-250, sets 8/9 clear the 8 classic sets with room to spare. The sampler set (9) is unused this phase but declared/bound so the contract is frozen for later phases.
- **P3 — Read-only raw + structured views over the StorageBuffer class.** Consumers read `ByteAddressBuffer` and `StructuredBuffer<NwbBvhNode>`, so Phase 2 added read-only aliases at the same `STORAGE_BUFFER` binding. All three views alias one descriptor array — legal because they are the identical Vulkan descriptor type; access (read-only vs RW) and element stride are per-view SPIR-V decorations.
- **P4 — Non-uniform storage-buffer indexing formally required.** `shaderStorageBufferArrayNonUniformIndexing` is now **required + enabled** (`backend_context.cpp`), closing a latent portability gap rather than a local bug — Phase 2 was the first path to formally rely on non-uniform SSBO indexing through the heap.

### The migration shape

The migration followed: **backing store → heap registration → per-instance slot → shader fetch → delete bounded path.**

1. **Register at BVH-build (M1).** In `raytrace/rt_swbvh.cpp`, `buildSceneTlas` (HW) and `buildSceneSwBvh` (SW) are the single registration points. Each backing buffer is registered once: `heap.allocate(StorageBuffer)`, `heap.write(handle, BindingSetItem::RawBuffer/StructuredBuffer(...))`, and the returned `GpuDescriptorHandle` stored per mesh.
2. **Carry the slot on the instance record (M2).** The per-instance shadow record `NwbRtInstanceMaterialGpu` now carries `indexSlot`, `attributeSlot`, `positionSlot`, and `nodeSlot` (`GpuDescriptorHandle::slot()`), keyed by `meshSlot`. Default `s_Max` marks "unregistered"; `nodeSlot` is the SW BVH node buffer (stays `s_Max` on hardware-built records).
3. **Rewrite the passes to fetch from the heap (M3).** Every pass reads geometry through the pinned heap via `NwbHeapRawBuffer(<x>Slot)` / `NwbHeapBvhNodes(<x>Slot)`, wrapping `NonUniformResourceIndex`, instead of a bespoke bound array.
4. **Delete the bounded paths and retire the caps (M4).** The per-mesh `addItem({Raw,Structured}Buffer_SRV(..., MAX_MESHES))` layout items, descriptor fill loops, mesh-count guards, and per-mesh layout bindings were removed. The fixed-size backing arrays became dynamic `Vector<…, GlobalArena>` grown on demand, which is what let `NWB_*_MAX_MESHES` (SW 64 / HW 32) and their caustic/GI aliases retire. The surviving `m_*MeshCount` counters are kept because consumers still read them.

### Current registration lifetime and cache

The per-frame HW TLAS gather and SW scene-BVH gather each maintain their own cross-frame `Buffer*`-keyed handle cache. A cache entry owns a refcounted `BufferHandle`, so its raw-pointer key cannot be recycled while the entry exists. A hit only marks the entry as seen and reuses its valid heap handle; it does not allocate, write, or free a descriptor again.

On a miss, the renderer allocates one full-range `STORAGE_BUFFER` descriptor and writes it before inserting the cache entry. Raw and structured reads are shader-side aliases of that same descriptor. If allocation or the descriptor write fails, the newly allocated handle is freed, no failed entry is cached, and the scene gather fails rather than publishing an invalid slot; a later gather can retry.

At the start of each gather, entries are marked unseen. The end-of-gather sweep keeps touched entries, but frees and evicts buffers that disappeared from the visible occluder set. The heap's deferred-free quarantine still protects in-flight frames. The HW and SW caches are deliberately separate because their gathers have independent lifetimes, even when they encounter the same backing buffers. Within either gather, a scratch `HashMap` deduplicates distinct meshes while preserving first-seen order for the parallel buffer and handle tables.

### The host-index / shader-layout split

Two distinct concerns meet at `meshSlot`, and the migration comments name them by side:

- **Host-index side.** The host registers each backing buffer in the global heap at BVH-build time and stores the returned slot in `NwbRtInstanceMaterialGpu`, indexed by `meshSlot`. The per-mesh buffer `Vector`s survive only for host-side barriers.
- **Shader-layout-only side.** Every RT pass reads that geometry through the pinned heap set, never through a bound per-mesh array. The classic per-mesh `MESH_*` slot macros were removed and **left as gaps, not renumbered** — renumbering would shift the descriptor layout of surviving bindings, so the gaps (e.g. the freed HW-shadow slots) are intentional and must not be closed.

### Implementation gotchas

- **Arena `Vector` rebinding is a no-op.** `ArenaAllocator::operator=` is a no-op, so an arena `Vector` cannot be rebound after default construction — the arena must be threaded through the constructor. `RtShadowState(GlobalArena&)` binds all fourteen Vector members at construction, forwarded from `RendererRayTracingState(GlobalArena&)` and the `RendererSystem` ctor.
- **Caps retired via dynamic arrays, not a deleted constant.** There is no single `MAX_MESHES` constant to delete; the cap went away because the backing arrays became dynamic. No distinct mesh is ever dropped.
- **Reused heap-layout pipelines must bind the heap per dispatch.** A dispatch that reuses a pipeline whose layout pins the heap (sets 8/9) must call the heap bind right after `setComputeState` and before `dispatch` — the heap being present in the layout is not enough, the descriptor tables must actually be bound. The soft transparent shadow trace (`m_swShadowTransparentSoftPipeline`, built in Phase 2 step 4a) initially dispatched without that bind, leaving set 8 unbound and triggering `VUID-vkCmdDispatch-None-08600` / device-lost on every transparent/caustic smoke. `bindDescriptorHeap` binds only sets 8/9 (it never disturbs the classic set 0), so bind per pass so set 8 is fresh immediately ahead of the dispatch, gated on a live heap so non-bindless builds skip it.

## Phase 3 — Optional `VK_EXT_descriptor_buffer` Binding Path

Backend C is a separate, optional binding-set path, not a third backend for the global `GpuDescriptorHeap`. When `VK_EXT_descriptor_buffer` and its device entry points are available, the Vulkan device queries descriptor-buffer properties and initializes a Device-owned `DescriptorBufferManager`. The manager owns HOST-mapped resource and sampler segments, sub-allocates aligned byte ranges, and writes descriptors with `vkGetDescriptorEXT` through `VkDescriptorGetInfoEXT`. That write route also supports acceleration-structure handles, enabling the first TLAS-carrying migration.

### Selection, layout, and fallback

`BindingLayoutDesc::setUseDescriptorBuffer(true)` is an opt-in. The backend creates a descriptor-buffer set layout, asks the driver for its total set size and each binding's byte offset, allocates one contiguous set block, and writes descriptors at those driver-defined offsets. Command recording binds the two global segments with `vkCmdBindDescriptorBuffersEXT` and selects each set block with `vkCmdSetDescriptorBufferOffsetsEXT`.

A set is compatible only when all descriptor entries belong to one segment: resource-only or sampler-only. A mixed sampler/resource set, an unsupported resource type, or an unavailable manager makes that layout fall back to the classic descriptor-set path. A pipeline selects Backend C only when **every** one of its layouts is descriptor-buffer-compatible; Vulkan does not permit descriptor-buffer and classic descriptor sets to be mixed in one pipeline layout. Push constants remain in the normal pipeline layout and are valid alongside descriptor-buffer sets.

This keeps `VK_EXT_descriptor_buffer` optional. Devices without it, devices where initialization fails, and non-compatible layouts continue through the portable classic binding-set path without a renderer capability gate.

### Current partial rollout

The rollout is deliberately partial, not a renderer-wide conversion. Current `main` opts in the following 15 pure-resource layouts:

| Family | Opted-in layouts | Notes |
|---|---|---|
| Caustics | resolve; geometry downsample; accumulator decay | post/auxiliary compute layouts |
| Surfel GI | spawn; age-free; hash-build; trace build-args; resolve; upsample | the heap-coupled software/hardware trace layouts remain outside this group |
| Software BVH | bitonic sort; LBVH build | resource-only build leaves |
| Soft shadows | geometry downsample; SVGF resolve; temporal reproject/merge | shared scalar/RGB resolve layouts where applicable |
| Hardware RayQuery shadow | shared hard/soft opaque trace layout | first descriptor-buffer layout carrying a TLAS |

The remaining heap-coupled traversal and photon-producing paths retain their existing global-heap/classic layout composition until they can be converted wholesale. In particular, the descriptor-buffer rollout does not move software traversal's per-mesh geometry out of the pinned global heap.

### Verification scope

`nwb_descriptor_buffer_tests` is a headless Vulkan GTest suite for this optional path. On a descriptor-buffer-capable device it currently has 23 cases covering manager segments, resource/sampler descriptor writes, free-list reuse, alignment, and the exact 15 migrated layout and binding-set shapes. It skips rather than fails when no usable `VK_EXT_descriptor_buffer` device is available.

The suite validates descriptor bytes, layout compatibility, and binding-set creation. It does not submit a production draw or dispatch through the command-list binding path, so it is not render- or pixel-parity coverage.

## Shader / Host Binding Contract

The numbers below are the contract between shader and host and must match exactly. They live in `impl/assets/graphics/bindless/binding_slots.h`:

| Symbol | Value | Meaning |
|---|---|---|
| `NWB_BINDLESS_HEAP_RESOURCE_SET` | 8 | resource descriptor table set |
| `NWB_BINDLESS_HEAP_SAMPLER_SET` | 9 | sampler table set (frozen contract; unused in Phase 2) |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE` | 0 | `Texture2D` (class `SampledImage`) |
| `NWB_BINDLESS_HEAP_BINDING_STORAGE_IMAGE` | 1 | `RWTexture2D` (class `StorageImage`) |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_BUFFER` | 2 | `Buffer` (class `SampledBuffer`) |
| `NWB_BINDLESS_HEAP_BINDING_STORAGE_BUFFER` | 3 | `RWByteAddressBuffer` (class `StorageBuffer`) |
| `NWB_BINDLESS_HEAP_BINDING_UNIFORM_BUFFER` | 4 | `ConstantBuffer` (class `UniformBuffer`) |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLER` | 0 | `SamplerState` (set 9, class `Sampler`) |

`createBindlessLayout()` sets `binding.binding = item.slot` directly (no classic 128/256/384 offset), so the resource table is one set carrying five flat bindings, one per non-sampler class; the sampler table is a second set.

The shader-side heap accessors are in `impl/assets/graphics/bindless/`:

- `bindless_heap.slangi` — declares the RW storage-buffer array plus the read-only raw alias, and the `NwbHeapRawBuffer(slot)` accessor.
- `bindless_heap_bvh.slangi` — declares the `StructuredBuffer<NwbBvhNode>` alias pinned to the same `STORAGE_BUFFER` binding, and the `NwbHeapBvhNodes(slot)` accessor.

## File Map

- `core/graphics/rhi/gpu_descriptor_heap.h` — RHI heap interface and `GpuDescriptorHandle`.
- `core/graphics/rhi/binding.h` — the `useDescriptorBuffer` binding-layout opt-in.
- `core/graphics/vulkan/gpu_descriptor_heap.cpp` — Vulkan implementation (descriptor-indexing primary).
- `core/graphics/vulkan/device.cpp` — production global-heap initialization and optional descriptor-buffer manager setup.
- `core/graphics/vulkan/resource_bindings.cpp` — descriptor-buffer layout compatibility, block allocation/writes, and command binding.
- `core/graphics/module.cpp` — per-frame `advanceFrame()` driver.
- `impl/assets/graphics/bindless/binding_slots.h` — the shader/host set/binding contract.
- `impl/assets/graphics/bindless/*.slangi` — shader heap views and accessors.
- `impl/ecs_render/raytrace/rt_swbvh.cpp` — per-mesh buffer registration, cross-frame handle caches, and gather sweeps.
- `impl/ecs_render/shared/renderer_state.h` — cache ownership and the parallel HW/SW mesh-handle tables.
- `impl/ecs_render/raytrace/rt_private.h` — `NwbRtInstanceMaterialGpu` heap-slot fields.
- `tests/descriptor_buffer/descriptor_buffer_round_trip_tests.cpp` — optional Backend-C manager and layout-shape coverage.

## Runtime Invariants

- A GPU running the engine at all has the full descriptor-indexing toolkit; bindless is never silently absent.
- The heap is advanced exactly once per frame next to the device garbage collection, so freed slots recycle after `s_MaxFramesInFlight` frames instead of leaking.
- Migrated pipelines read geometry only through the pinned heap set; the classic bounded per-mesh descriptor arrays no longer exist.
- Removed `MESH_*` slot macros are intentional gaps, not holes to be renumbered.
- A registered mesh with `s_Max` slots is treated as unregistered; geometry fetches must never read an unregistered slot.
- A live cache entry always owns a valid handle and a refcounted buffer pin. Failed allocation or descriptor writes are never inserted into either cache.
- The retired Phase 1 round-trip harness is historical evidence, not a current runtime dependency or smoke-test contract.
- `VK_EXT_descriptor_buffer` is optional and independent of the global heap; a missing or incompatible descriptor-buffer layout stays on the classic binding-set path.
- A descriptor-buffer pipeline is wholesale: every layout must be compatible, and a mixed sampler/resource set cannot join it. Push constants remain valid because they are carried by the pipeline layout.

For how these paths are selected and ordered at runtime, see [Renderer Feature Paths](Renderer-Feature-Paths) and [Renderer Frame Flow](Renderer-Frame-Flow).
