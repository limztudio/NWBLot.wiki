# Bindless Descriptor Heap

NWBLot routes every production renderer resource through one **Device-owned global descriptor heap**, addressed by an opaque 32-bit `GpuDescriptorHandle`. `VK_EXT_descriptor_buffer` is a required Vulkan device capability and is the only descriptor transport in the current renderer. Descriptor indexing remains a required shader capability for non-uniform heap indexing, but it is not a fallback transport.

The heap supplies traversal geometry, raster mesh streams and frame buffers, deferred and AVBOIT inputs, scene/light buffers, CSG interval targets, ray-tracing/GI/shadow resources, cooked material texture assets and built-in sampler fixtures, and ImGui texture/sampler bindings. The repository design notes in `docs/design/bindless-phase1-rhi-heap.md` and `docs/design/bindless-phase2-per-mesh-buffers.md` retain rollout history; this page describes the current contract.

## Goal

Build one global resource-addressing contract. A C++ or shader caller holding a `GpuDescriptorHandle` selects a typed heap slot; it never selects a descriptor-set implementation.

## Required Descriptor-Buffer Transport

Device selection requires `VK_EXT_descriptor_buffer`, its feature and command entry points, plus the descriptor-indexing features needed by the engine:

- `descriptorIndexing`
- `runtimeDescriptorArray`
- `descriptorBindingPartiallyBound`
- `descriptorBindingVariableCount`
- `shaderSampledImageArrayNonUniformIndexing`
- `shaderStorageBufferArrayNonUniformIndexing`

`DescriptorBufferManager` owns coherent, persistently mapped resource and sampler segments. It obtains driver-sized descriptor bytes through `vkGetDescriptorEXT`, suballocates aligned blocks, and command recording binds those segments and their selected offsets with `vkCmdBindDescriptorBuffersEXT` and `vkCmdSetDescriptorBufferOffsetsEXT`. The segments carry Graphics/AsyncCompute sharing intent and become Vulkan-concurrent only when those effective lanes use distinct queue families; otherwise they retain the normal exclusive contract.

There is no descriptor-indexing implementation, classic descriptor-set path, `VK_EXT_descriptor_heap` backend, descriptor pool, update-after-bind path, or variable-count descriptor fallback in active renderer code. `robustBufferAccess` is deliberately not enabled, so descriptor sizes reported by the driver are authoritative.

## Phase 1 — The RHI Primitive

Phase 1 established the device-owned heap and the stable handle contract. `GpuDescriptorHeap` exposes allocation, descriptor writes, deferred frees, and `collectRetired()`. When a command buffer binds the heap, it registers that use before reading descriptor blocks; an accepted submission associates it with a queue timeline token, while an abandoned command buffer discards it. A freed slot is not reused until every earlier tracked heap use completes or is discarded, and collection runs beside device garbage collection.

The original round-trip self-test host and shader were rollout evidence and are no longer part of `main`. The live heap is exercised by production paths and by the descriptor-buffer suite.

## Phase 2 — Per-Mesh Traversal Geometry

The first production migration replaced the 20 bounded per-mesh descriptor arrays shared by software/BVH ray tracing, shadows, caustics, and surfel GI. Those arrays were all `STORAGE_BUFFER` views, so the migration could use one common heap registration path.

The sequence remains the model for longer-lived resources:

1. Register the backing buffer in the heap at the ownership/build boundary.
2. Store the resulting slot on the instance or frame record.
3. Fetch through a typed heap accessor in the shader.
4. Remove the matching local array binding only after every consumer uses the slot.

`rt_swbvh.cpp` owns the HW-TLAS and SW-scene-BVH registration/cache paths. Each cache entry keeps a refcounted buffer pin with its handle, is inserted only after allocation and descriptor write succeed, and is freed through the heap's in-flight quarantine after an unseen-buffer sweep. The shared trace context also carries slots for instance/material and frame inputs. The former fixed 32-mesh (HW) and 64-mesh (SW) caps disappeared because the backing arrays are dynamic; surviving mesh counts remain runtime data, not descriptor-array limits.

The shader reads raw and structured views from the same `STORAGE_BUFFER` descriptor table. Per-mesh lookups use `NonUniformResourceIndex`; the removed `MESH_*` layout slots remain intentional gaps, never slots to renumber.

## Descriptor-Buffer Heap and Renderer Migration

### Heap implementation and TLAS binding

The heap always creates descriptor-buffer layouts and carves one persistent resource block plus one persistent sampler block from the device-owned manager. Heap writes use `vkGetDescriptorEXT`; command recording binds the two segments and selects their blocks after the pipeline state is set and before dispatch or draw. Renderer graph tasks import the backing segments with the same sharing contract used by other common inputs, so the compiler can safely route compatible work to the selected physical queue.

The heap remains at high fixed sets: resource descriptors at set **8** and samplers at set **9**. A fixed, one-descriptor acceleration-structure layout lives at set **10**. Each TLAS generation receives an immutable descriptor-buffer block, so replacing a TLAS never overwrites a descriptor still visible to in-flight command buffers.

Every pipeline layout is descriptor-buffer compatible. Pipeline-local layouts are empty or carry push constants only; resource-bearing layouts belong exclusively to `GpuDescriptorHeap`. The low sets are descriptor-buffer-compatible empty layouts, and `bindCompute()` / `bindRayTracing()` establish the heap slots for each dispatch.

### Current renderer scope

The renderer-wide migration is complete:

| Area | Current heap-backed resources |
|---|---|
| Mesh/material raster paths | mesh source streams; instance, typed-material, and mesh-view frame buffers, with typed shader aliases over shared tables and material sampled-image/sampler slots resolved from cooked texture assets or built-in fixtures |
| Deferred and AVBOIT | G-buffer/fullscreen inputs, presentation and transparency targets, shared scene-shading and light-list buffers |
| CSG | interval/peel/surface/cap intermediates through storage-image heap slots; one uniform context selects persistent input buffers, deferred target-generation slots, and interval-sample state |
| Shadows, caustics, and surfel GI | traversal geometry plus the migrated scene, G-buffer, photon, resolve, temporal, and output resources |
| ImGui | heap-resident sampled image and sampler bindings |

When a backing resource is replaced for growth or target recreation, the renderer acquires and publishes a new heap handle before retiring the old one. The deferred-free quarantine keeps old descriptor blocks alive for in-flight command lists.

Material-authored resource fields do not add a material descriptor layout. The cooker stores a static resource reference—either a built-in fixture or a `project/` texture-asset path—rather than a `GpuDescriptorHandle`. Once the renderer owns a device, it registers the built-in resource or loads/caches the cooked 2D texture asset in the existing set-8/set-9 heap tables and patches the slot into a working copy of the material constant bytes. Generated material accessors use the normal non-uniform sampled-image and sampler helpers, which lets raster, AVBOIT, CSG, and trace surface hooks share exactly the same resource binding contract.

### Verification scope

`nwb_descriptor_buffer_tests` is a headless Vulkan GTest suite. On a usable descriptor-buffer device, it covers manager segments, descriptor bytes, resource/sampler writes, free-list reuse, alignment, migrated layout shapes, the global heap's persistent blocks, immutable TLAS blocks, ImGui bindings, the heap-wide compatibility gate, ordinary final-state handoff, AsyncCompute fallback, and a dedicated-family Compute → Graphics → Compute ownership round trip with concurrent shared input. The dedicated-family cases skip when that family is unavailable; the suite does not validate an alternative descriptor path.

The suite validates descriptor, layout, and command-list state-handoff contracts, not render or pixel parity. Production smoke paths remain the end-to-end confirmation that command recording and shader execution agree with those contracts; a production-style bind/dispatch/readback regression remains the integration-validation follow-up.

## Shader / Host Binding Contract

The following macros in `impl/assets/graphics/bindless/binding_slots.h` are a shared host/shader ABI and must match exactly:

| Symbol | Value | Meaning |
|---|---:|---|
| `NWB_BINDLESS_HEAP_RESOURCE_SET` | 8 | resource descriptor table |
| `NWB_BINDLESS_HEAP_SAMPLER_SET` | 9 | sampler descriptor table |
| `NWB_BINDLESS_HEAP_ACCEL_STRUCT_SET` | 10 | fixed per-generation TLAS descriptor table |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE` | 0 | `Texture2D` / `SampledImage` |
| `NWB_BINDLESS_HEAP_BINDING_STORAGE_IMAGE` | 1 | `RWTexture2D` / `StorageImage` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_BUFFER` | 2 | `Buffer` / `SampledBuffer` |
| `NWB_BINDLESS_HEAP_BINDING_STORAGE_BUFFER` | 3 | raw, structured, and RW storage-buffer views |
| `NWB_BINDLESS_HEAP_BINDING_UNIFORM_BUFFER` | 4 | `ConstantBuffer` / `UniformBuffer` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE_2D_ARRAY` | 5 | `Texture2DArray` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE_3D` | 6 | `Texture3D` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLED_IMAGE_2D_ARRAY_UINT` | 7 | `Texture2DArray<uint>` |
| `NWB_BINDLESS_HEAP_BINDING_SAMPLER` | 0 | `SamplerState` in set 9 |
| `NWB_BINDLESS_HEAP_BINDING_ACCEL_STRUCT` | 0 | `RaytracingAccelerationStructure` in set 10 |

`createBindlessLayout()` uses `item.slot` directly as the Vulkan binding number, with no legacy 128/256/384 offsets. The resource table therefore carries eight flat bindings, the sampler table a separate flat binding, and the acceleration-structure table stays separate so each live TLAS generation can retain an immutable block.

The shader accessors live under `impl/assets/graphics/bindless/`:

- `bindless_heap.slangi` provides image, sampler, raw/storage-buffer, uniform-buffer, and TLAS accessors.
- `bindless_heap_bvh.slangi` provides the structured BVH-node alias over the storage-buffer table.
- `bindless_heap_mesh.slangi` provides typed raster mesh-stream and frame-buffer views over the same heap tables.

## File Map

- `core/graphics/rhi/gpu_descriptor_heap.h` — stable handle classes and capacity contract.
- `core/graphics/vulkan/gpu_descriptor_heap.cpp` — required descriptor-buffer heap implementation and TLAS block lifetime.
- `core/graphics/rhi/binding.h` and `core/graphics/vulkan/resource_bindings.cpp` — descriptor-buffer layouts, allocation, writes, and command binding.
- `core/graphics/module.cpp` — per-frame `advanceFrame()` driver.
- `impl/assets/graphics/bindless/binding_slots.h` and `impl/assets/graphics/bindless/*.slangi` — shared shader ABI and typed accessors.
- `impl/ecs_render/shared/renderer_frame_types.h` — per-generation target slot records.
- `impl/ecs_render/raytrace/rt_swbvh.cpp` — per-mesh geometry registration and cache sweeps.
- `tests/smoke/descriptor_buffer/descriptor_buffer_round_trip_tests.cpp` — descriptor-buffer contract coverage.

## Runtime Invariants

- A device that runs the engine supports the required descriptor-buffer feature and entry points, as well as the descriptor-indexing feature floor used by shader heap indexing.
- Heap slots are not reused until every earlier tracked command-buffer heap use completes or is discarded; an invalid or failed handle is never published to shader-visible data.
- Resource and sampler tables stay pinned at sets 8 and 9. TLAS blocks stay at set 10 and are generation-specific.
- Every pipeline layout is descriptor-buffer compatible; pipeline-local layouts carry no resources and may carry push constants only.
- Per-mesh traversal geometry is always fetched through the heap; the legacy bounded descriptor arrays and their scene caps are gone.
- Material resource descriptors are resolved at runtime from cooked built-in or texture-asset references; no cooked material payload may contain a device-lifetime heap handle or introduce a pipeline-local material descriptor.
- Active renderer code must not introduce descriptor pools, descriptor-set allocation/update/bind calls, update-after-bind, variable-count descriptors, or another non-heap resource transport.
- Typed shader aliases may share one compatible Vulkan descriptor table, but every alias must preserve the declared class, format, and non-uniform-indexing requirements.

For runtime ordering and feature selection, see [Renderer Feature Paths](Renderer-Feature-Paths) and [Renderer Frame Flow](Renderer-Frame-Flow).
