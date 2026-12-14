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

## Replace a resource safely

When a buffer grows, prepare its replacement and publish the new handle. A command that already refers to the old slot may still run. The heap tracks each use through the [GPU task graph](GPU-Task-Graph) and command recording. It can reuse the old slot once every relevant submission has finished or the recording has been discarded.

If a texture goes missing after a resize, check both the new descriptor and the handles stored in the prepared draw data.
