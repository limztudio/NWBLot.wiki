# Bindless descriptor heap

A **descriptor** tells a shader where to find a GPU resource and how to read or write it. The device keeps these descriptors in a shared table called the **heap**. A draw can pass small handles to the shader, so many materials can share the same table.

For example, two boxes can use the same shader but different textures. Each material carries a handle to its own texture. The shader uses that handle to pick the right slot.

## Follow a texture from disk to a draw

1. A [material](Shader-and-Material-System) names a texture and a sampler. The texture stores the pixels. The sampler tells the GPU how to filter them.
2. The asset cooker records the asset names, field types and byte offsets. GPU handles only have meaning on a live device.
3. The runtime loads the assets. The renderer reserves matching heap slots and writes the descriptors.
4. The renderer puts the handles in a working copy of the material data.
5. The shader reads the fields through typed views such as `GpuTexture2D<f32x4>` and `GpuSampler`.

Use the view that matches the resource. When lanes in a shader can select different slots, use an access path that allows different indices.

## Tell a handle from a slot

On the host, `GpuDescriptorHandle` is a 32-bit value. The top four bits select a descriptor class. The lower 28 bits select a slot in that class. `0xFFFFFFFF` is the invalid value. Use `valid()`, `descriptorClass()` and `slot()` when inspecting a handle.

Imagine a texture and a sampler that both use slot 6. They live in different bindings. The shader reads pixels from the texture and uses the sampler to decide how to filter them. Passing a packed host handle where the shader expects the slot can put the lookup far outside the table.

When a group of shader lanes works on different materials, two lanes can choose different textures. Use the regular typed accessors for that case. Use the `Uniform` accessors only when the resource choice is the same across the wave. Pixel coordinates can still differ.

## Find a binding

The engine requires `VK_EXT_descriptor_buffer`. [Graphics Device Selection](Graphics-Device-Selection) explains the required device features. The [default layout](https://github.com/limztudio/NWBLot/blob/main/core/graphics/rhi/gpu_descriptor_heap.h) assigns these slots.

| Set | Binding | Contents |
| --- | --- | --- |
| 0 | 0–1 | Sampled and writable images |
| 0 | 2–4 | Sampled, storage and uniform buffers |
| 0 | 5–8 | 2D arrays, 3D images, unsigned 2D arrays and cube maps |
| 0 | 9–11 | 1D images, multisample 2D images and cube arrays |
| 1 | 0 | Samplers |
| 2 | 0 | Address table for hardware ray queries |

A top-level acceleration structure (TLAS) helps the GPU find objects along a ray. The [Vulkan writer](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/descriptor_buffer_writer.cpp) stores one 64-bit device address per TLAS slot. The [ADHD compiler](https://github.com/limztudio/NWBLot/blob/main/core/metascript/adhd/codegen/slang/slang_decl_emitter.cpp) reads the address as two 32-bit words and converts it to a ray-tracing object. Pass a `GpuAccelStruct` to the shader so the compiler handles this lookup.

### Follow a hardware ray query

Set 2 contains one read-only storage buffer. Consider a scene in TLAS slot 3. The writer stores its address at byte offset 24 because each entry uses eight bytes. The generated shader reads element 3 as a pair of unsigned words. `OpConvertUToAccelerationStructureKHR` turns the pair into the value used by a [ray query](Ray-Tracing).

Several scene handles can share this table. The shader selects a table entry for each handle. The slot, its address and the acceleration structure must all remain valid while a query can use them.

If a hardware ray shader fails at startup, check the [graphics volume and device](Graphics-Device-Selection). The [loader](https://github.com/limztudio/NWBLot/blob/main/core/graphics/shader_archive.cpp) checks the shader archive identifier `NWBSDX2` before pipeline creation. A mismatch calls for building the graphics volume with the matching compiler and asset tools.

## Replace a resource safely

When a buffer grows, prepare its replacement and publish the new handle. A command that already refers to the old slot may still run. The heap tracks each use through the [GPU task graph](GPU-Task-Graph) and command recording. It can reuse the old slot once every relevant submission has finished or the recording has been discarded.

If a texture goes missing after a resize, check both the new descriptor and the handles stored in the prepared draw data.

## Read the heap counters

Inspect `GpuDescriptorHeapLifecycleStatistics` for the same workload across several frames.

| Field | What to look for |
| --- | --- |
| `resourceLiveSlotCount` and `samplerLiveSlotCount` | Compare each with its own capacity. A full sampler pool can stop a material even with space for more textures. |
| `accelStructLiveSlotCount` | Check this against `accelStructCapacity` when creating a new scene for hardware queries. |
| `pendingRetiredSlotCount` | See whether slots become available after the GPU finishes earlier frames. |
| `acceptedHeapUseCount` and `unsubmittedHeapUseCount` | Distinguish work the device accepted from commands still awaiting submission. |
| `abandonedHeapUseCount` | Inspect discarded work when a frame failed during recording or submission. |

The driver determines the byte size and alignment of each binding. The backend checks those sizes before publishing its first allocation. Later allocations must keep existing buffer addresses stable.
