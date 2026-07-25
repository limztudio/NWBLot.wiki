# Bindless Descriptor Heap

NWBLot routes production renderer resources through one **Device-owned global descriptor heap**, addressed by an opaque 32-bit `GpuDescriptorHandle`. Descriptor indexing is the portable implementation; on a device with usable `VK_EXT_descriptor_buffer`, the same heap uses descriptor-buffer storage instead. The old `VK_EXT_descriptor_heap` implementation was retired from `main`.

The heap now supplies more than the original per-mesh traversal geometry: raster mesh streams and frame buffers, deferred and AVBOIT inputs, scene/light buffers, CSG interval targets, ray-tracing/GI/shadow resources, and ImGui texture/sampler bindings all carry heap slots where appropriate. The repository design notes in `docs/design/bindless-phase1-rhi-heap.md` and `docs/design/bindless-phase2-per-mesh-buffers.md` retain the rollout history; this page describes the current contract.

## Goal

Build one global resource-addressing contract. A C++ or shader caller holding a `GpuDescriptorHandle` need not know whether the active device uses descriptor indexing or descriptor-buffer storage.

## Active Heap Backends

The heap has two active Vulkan implementations behind that one handle API:

- **Backend A — descriptor indexing** (`VK_EXT_descriptor_indexing`, core in Vulkan 1.2) is the guaranteed portability floor. It uses persistent bindless descriptor tables.
- **Backend C — descriptor buffer** (`VK_EXT_descriptor_buffer`) is optional. When the device extension and the `DescriptorBufferManager` are usable, the heap stores descriptors in persistent mapped descriptor-buffer blocks and binds their offsets at command recording.

The former **Backend B** (`VK_EXT_descriptor_heap` / `DescriptorHeapManager`) is gone. It was not available on the BC-250/RADV target and was superseded by Backend C, which can also encode acceleration-structure descriptors.

### Why descriptor indexing remains the floor

Device selection rejects a GPU lacking the descriptor-indexing features needed by the engine, including:

- `descriptorIndexing`
- `runtimeDescriptorArray`
- `descriptorBindingPartiallyBound`
- `descriptorBindingVariableCount`
- `shaderSampledImageArrayNonUniformIndexing`
- `shaderStorageBufferArrayNonUniformIndexing`

Thus Backend A is always available on a device that runs NWBLot. Backend C is an acceleration and binding-storage choice, never a renderer capability gate.

## Phase 1 — The RHI Primitive

Phase 1 established the device-owned heap and the stable handle contract. `GpuDescriptorHeap` exposes allocation, descriptor writes, deferred frees, and `advanceFrame()`; the latter runs once per frame beside device garbage collection so slots are not recycled while in-flight work can still reference them.

The original round-trip self-test host and shader were rollout evidence and are no longer part of `main`. The live heap is exercised by the production paths below and by the descriptor-buffer suite.

## Phase 2 — Per-Mesh Traversal Geometry

The first production migration replaced the 20 bounded per-mesh descriptor arrays shared by software/BVH ray tracing, shadows, caustics, and surfel GI. Those arrays were all `STORAGE_BUFFER` views, so the migration could use one common heap registration path.

The sequence remains the model for longer-lived resources:

1. Register the backing buffer in the heap at the ownership/build boundary.
2. Store the resulting slot on the instance or frame record.
3. Fetch through a typed heap accessor in the shader.
4. Remove the matching local array binding only after every consumer uses the slot.

`rt_swbvh.cpp` owns the HW-TLAS and SW-scene-BVH registration/cache paths. Each cache entry keeps a refcounted buffer pin with its handle, is only inserted after allocation and descriptor write succeed, and is freed through the heap's in-flight quarantine after an unseen-buffer sweep. The former fixed 32-mesh (HW) and 64-mesh (SW) caps disappeared because the backing arrays are now dynamic; surviving mesh counts remain runtime data, not descriptor-array limits.

The shader reads raw and structured views from the same `STORAGE_BUFFER` descriptor table. Per-mesh lookups use `NonUniformResourceIndex`; the removed `MESH_*` layout slots remain intentional gaps, never slots to renumber.

## Phase 3 — Descriptor-Buffer Heap and Renderer Migration

### Heap implementation and TLAS binding

When Backend C is selected, `GpuDescriptorHeap` opts both bindless layouts into descriptor-buffer mode. It carves one persistent resource block and one persistent sampler block from the device-owned manager, caches driver-defined binding offsets, and writes heap slots through `vkGetDescriptorEXT`. Command recording binds the two global segments and selects those blocks with `vkCmdSetDescriptorBufferOffsetsEXT`.

The heap remains at high fixed sets: resource descriptors at set **8** and samplers at set **9**. Backend C also adds a fixed, one-descriptor acceleration-structure layout at set **10**. Each TLAS generation receives its own immutable descriptor-buffer block, so replacing a TLAS never overwrites a descriptor still visible to in-flight command buffers. `AccelStruct` remains an unsupported heap-write class on Backend A rather than a simulated fallback.

A heap-coupled pipeline must be converted wholesale: Vulkan cannot mix descriptor-buffer and classic descriptor-set layouts in one pipeline layout. Backend C gap-fills the low sets with descriptor-buffer-compatible empty layouts, and `bindCompute()` / `bindRayTracing()` bind the heap after the pipeline state is set and before dispatch. A path with no usable descriptor-buffer backend builds and binds the same heap through Backend A's classic bindless tables.

### Compatible local layouts

`BindingLayoutDesc::setUseDescriptorBuffer(true)` remains the opt-in for a non-heap local layout. The backend asks the driver for the total set size and binding offsets, then allocates and writes one contiguous descriptor-buffer block. A layout is eligible only when every descriptor belongs to one segment (resource or sampler); mixed sampler/resource layouts, unsupported types, or an unavailable manager retain the classic binding-set path.

### Current renderer scope

The migration is now broader than the initial 15-layout pilot:

| Area | Current heap-backed resources |
|---|---|
| Mesh/material raster paths | mesh source streams; instance, typed-material, and mesh-view frame buffers, with typed shader aliases over the shared tables |
| Deferred and AVBOIT | G-buffer/fullscreen inputs, presentation and transparency targets, shared scene-shading and light-list buffers |
| CSG | eleven typed interval/peel/surface/cap intermediates through storage-image heap slots; local layouts retain only the small target-generation slot data |
| Shadows, caustics, and surfel GI | traversal geometry plus the migrated scene, G-buffer, photon, resolve, temporal, and output resources |
| ImGui | heap-resident sampled image and sampler bindings |

Compatible local descriptor-buffer layouts also cover AVBOIT material/compute work, CSG material tails, caustic, surfel, BVH, and shadow shapes. The heap-coupled software/hardware surfel, caustic, and shadow paths now join Backend C through their descriptor-buffer-compatible heap layouts instead of being excluded from the conversion.

### Verification scope

`nwb_descriptor_buffer_tests` is a headless Vulkan GTest suite. On a descriptor-buffer-capable device, its current 33 cases cover manager segments, descriptor bytes, resource/sampler writes, free-list reuse, alignment, migrated layout shapes, the global heap's persistent blocks, immutable TLAS blocks, ImGui bindings, and the heap-coupled wholesale-compatibility gate. It skips rather than fails when no usable `VK_EXT_descriptor_buffer` device is available.

The suite validates descriptor and layout contracts, not render or pixel parity. Production smoke paths remain the end-to-end confirmation that command recording and shader execution agree with those contracts.

## Shader / Host Binding Contract

The following macros in `impl/assets/graphics/bindless/binding_slots.h` are a shared host/shader ABI and must match exactly:

| Symbol | Value | Meaning |
|---|---:|---|
| `NWB_BINDLESS_HEAP_RESOURCE_SET` | 8 | resource descriptor table |
| `NWB_BINDLESS_HEAP_SAMPLER_SET` | 9 | sampler descriptor table |
| `NWB_BINDLESS_HEAP_ACCEL_STRUCT_SET` | 10 | Backend-C fixed TLAS descriptor table |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE` | 0 | `Texture2D` / `SampledImage` |
| `NWB_BINDLESS_HEAP_BINDING_STORAGE_IMAGE` | 1 | `RWTexture2D` / `StorageImage` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_BUFFER` | 2 | `Buffer` / `SampledBuffer` |
| `NWB_BINDLESS_HEAP_BINDING_STORAGE_BUFFER` | 3 | raw, structured, and RW storage-buffer views |
| `NWB_BINDLESS_HEAP_BINDING_UNIFORM_BUFFER` | 4 | `ConstantBuffer` / `UniformBuffer` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE_2D_ARRAY` | 5 | `Texture2DArray` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE_3D` | 6 | `Texture3D` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE_2D_ARRAY_UINT` | 7 | `Texture2DArray<uint>` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLER` | 0 | `SamplerState` in set 9 |
| `NWB_BINDLESS_HEAP_BINDING_ACCEL_STRUCT` | 0 | `RaytracingAccelerationStructure` in set 10, Backend C only |

`createBindlessLayout()` uses `item.slot` directly as the Vulkan binding number, with no classic 128/256/384 offsets. The resource table therefore carries eight flat bindings, the sampler table a separate flat binding, and the acceleration-structure set stays deliberately separate from Backend A's update-after-bind table.

The shader accessors live under `impl/assets/graphics/bindless/`:

- `bindless_heap.slangi` provides image, sampler, raw/storage-buffer, uniform-buffer, and optional TLAS accessors.
- `bindless_heap_bvh.slangi` provides the structured BVH-node alias over the storage-buffer table.
- `bindless_heap_mesh.slangi` provides typed raster mesh-stream and frame-buffer views over the same heap tables.

## File Map

- `core/graphics/rhi/gpu_descriptor_heap.h` — stable handle classes and capacity contract.
- `core/graphics/vulkan/gpu_descriptor_heap.cpp` — dual Backend-A/Backend-C heap implementation and TLAS block lifetime.
- `core/graphics/rhi/binding.h` and `core/graphics/vulkan/resource_bindings.cpp` — descriptor-buffer opt-in, compatibility, allocation, writes, and command binding.
- `core/graphics/module.cpp` — per-frame `advanceFrame()` driver.
- `impl/assets/graphics/bindless/binding_slots.h` and `impl/assets/graphics/bindless/*.slangi` — shared shader ABI and typed accessors.
- `impl/ecs_render/shared/renderer_frame_types.h` — per-generation target slot records.
- `impl/ecs_render/raytrace/rt_swbvh.cpp` — per-mesh geometry registration and cache sweeps.
- `tests/descriptor_buffer/descriptor_buffer_round_trip_tests.cpp` — Backend-C contract coverage.

## Runtime Invariants

- A device that runs the engine has the descriptor-indexing floor; Backend C is optional.
- Heap slots are not reused until the deferred-free quarantine has passed; an invalid or failed handle is never published to shader-visible data.
- Resource and sampler tables stay pinned at sets 8 and 9. Backend-C TLAS blocks stay at set 10 and are generation-specific.
- A descriptor-buffer pipeline is wholesale: every embedded local and heap layout must be compatible. Push constants remain valid because they live on the pipeline layout.
- Per-mesh traversal geometry is always fetched through the heap; the classic bounded descriptor arrays and their scene caps are gone.
- Typed shader aliases may share one compatible Vulkan descriptor table, but every alias must preserve the declared class, format, and non-uniform-indexing requirements.

For runtime ordering and feature selection, see [Renderer Feature Paths](Renderer-Feature-Paths) and [Renderer Frame Flow](Renderer-Frame-Flow).
