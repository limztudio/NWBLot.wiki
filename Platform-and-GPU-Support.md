# Platform and GPU support

NWBLot runs on Windows x64, Windows ARM64, and Linux x64. All three use Vulkan. A machine can build the engine even if its graphics driver cannot run the renderer.

## What the renderer needs

The Vulkan loader and the device must support Vulkan 1.3 or later. The engine also checks the features the driver makes available. A version number alone cannot tell you whether a device will work.

| Check | Why it matters |
| --- | --- |
| `VK_EXT_descriptor_buffer` and the descriptor buffer feature | Shaders use [descriptors](Bindless-Descriptor-Heap) to find resources. |
| Buffer device addresses, descriptor indexing, and scalar block layout | The GPU needs to find and read the data the CPU prepares. |
| Graphics and compute queues | The engine needs a place to submit drawing and compute work. |
| Surface support and `VK_KHR_swapchain` for a window | The display must accept the images the engine draws. |

The engine also checks shader, drawing, memory, and synchronization features. See the [Vulkan device checks](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_capabilities.cpp) for the full set. A headless device can run without a window.

## Which features are optional?

| Feature | What happens when it is unavailable |
| --- | --- |
| Hardware ray queries | The renderer can trace rays in a shader. Camera reflections and refraction use the image on screen. |
| Native mesh shaders | The renderer uses indexed drawing for suitable meshes. Other supported meshes use compute work to prepare vertices. |
| Separate compute or copy queues | Work can share the graphics queue. |
| BC or ASTC texture compression | The loader can use an uncompressed texture format. |
| HDR10 output | The display uses standard dynamic range. |
| Copying a swapchain image | Drawing can continue. A test that needs to read that image may be unable to capture it. |

On Windows ARM64, native mesh shaders are off by default. The engine uses the portable drawing paths unless a project opts in for a tested device.

## Check a machine

1. Follow [Build and verification](Build-and-Verification) to start Testbed.
2. Read the startup log to find the selected device. If startup fails, check the first missing feature or extension it names.
3. Use [Graphics device selection](Graphics-Device-Selection) to check ray tracing. Use [Renderer feature paths](Renderer-Feature-Paths) to see which effects can run on that device.
