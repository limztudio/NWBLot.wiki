# Platform and GPU support

NWBLot builds native 64-bit applications for Windows x64, Windows ARM64 and Linux x64. The [build](https://github.com/limztudio/NWBLot/blob/main/core/CMakeLists.txt) selects a graphics backend at compile time. `NWB_GRAPHICS_BACKEND=Vulkan` selects the implemented provider. Choosing Metal fails configuration. The build target tells you which executable to run. The Vulkan driver, selected device and display surface determine which rendering paths work.

| Target | Debug test preset | Notes |
| --- | --- | --- |
| Windows x64 | `windows-clang-dbg` | Windows 10 version 1709 or later. |
| Windows ARM64 | `windows-clang-arm64-dbg` | Native ARM64 build. Uses portable mesh drawing by default. |
| Linux x64 | `linux-clang-dbg` | Window tests need a display. An X11 session or Xvfb can host the UI tests. |

See [Build and verification](Build-and-Verification) for tools and SDKs. A successful build alone cannot verify a driver.

## What the renderer needs

The [Vulkan minimum](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/global.h) is 1.3 for the loader and device. The [adapter check](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_adapter.cpp) also tests extensions, queues and feature bits. Start with the first missing requirement in the log.

| Required group | Checks and purpose |
| --- | --- |
| Resource lookup | `VK_EXT_descriptor_buffer` and `descriptorBuffer` provide the [bindless heap](Bindless-Descriptor-Heap). Buffer device addresses, descriptor indexing, runtime descriptor arrays and nonuniform sampled-image and storage-buffer indexing let shaders find the right data. |
| Data layout and math | Scalar block layout, 16-bit storage buffer access, shader float16, shader int16 and int64, and subgroup extended types support the shared CPU and GPU layouts. |
| Queues and timing | Graphics and compute support, timeline semaphores, dynamic rendering and synchronization2 let the graph submit and order work. |
| Draws | Shader draw parameters, full 32-bit draw indices, multiple indirect draws and indirect first-instance support are required. |
| Raster and sampling | Geometry and tessellation shaders, depth clamp, non-solid fill, sampler anisotropy, cube arrays and extended image gather are required. |
| Writes and blending | Vertex and fragment stores and atomics, dual-source and independent blending, and storage-image reads and writes without a format are required. |
| Windowed output | The selected device must present to the window. It needs `VK_KHR_swapchain`, a compatible format and color-attachment usage. A headless device can omit the window. |

The [capability code](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_capabilities.cpp) lists the exact field names. It prefers a family that supports both graphics and compute. Separate graphics and compute families can also satisfy the requirement. Dedicated async compute and transfer queues are optional. The [GPU task graph](GPU-Task-Graph) can share compatible queues.

## Which features are optional?

| Capability | When unavailable |
| --- | --- |
| Inline hardware ray queries and acceleration structures | Several effects trace a software tree in GPU compute. Camera effects use screen data as described below. |
| Native mesh shaders | Suitable meshes use indexed draws. Other supported draws expand vertices in compute. |
| BC or ASTC compression | The texture loader tries another supported format. |
| HDR10 surface | The engine tries a compatible [SDR output](HDR10-Presentation). |
| Transfer-source usage on the window image | Presentation can continue. Tests that need an image copy may skip. |

A device missing a required feature still fails the initial check. For example, turning off hardware ray tracing does not remove the descriptor buffer requirement.

## Ray effects and software BVHs

The graphics runtime uses automatic hardware selection by default. With several compatible adapters it prefers a GPU with inline ray queries and acceleration structures. A compatible CPU Vulkan driver is a last choice for both windowed and headless workloads. Windowed selection still requires a usable presentation surface. An explicit adapter index restricts selection to that device. See [Graphics device selection](Graphics-Device-Selection).

**Software ray tracing can run on a GPU.** The engine builds a [bounding volume hierarchy](BVH) over triangles and scene instances. Compute shaders traverse the tree. Selecting a CPU Vulkan driver runs the graphics workload on the CPU.

| Effect | With hardware scene queries | Without hardware scene queries |
| --- | --- | --- |
| [Shadows](Shadows) | Inline visibility queries. Transparent surfaces can use staged collection and evaluation. | The renderer can draw depth images from the light. A GPU tree search handles receivers that still need a ray. |
| [Global illumination](Global-Illumination) | Rays update samples of indirect light stored on surfaces. | The same lighting field uses software scene traversal. |
| [Caustics](Caustics) | Trace light through supported glass to nearby receivers. | Trace photons through the software tree. Both routes share the light accumulation and resolve. |
| [Reflections](Reflections) | Hardware can find off-screen objects. Hybrid tries a screen search first. | ScreenSpace and Hybrid keep screen results. Hardware-only mode can fall back to the environment. |
| [Refraction](Refraction) | A query can measure the distance through a volume and find the exit. | Search visible depth. If the search fails, sample straight through. |

Inline ray queries work independently of a full ray tracing pipeline. Actual dispatch also needs a prepared scene, valid resources and eligible surfaces or lights. See [Ray tracing](Ray-Tracing) and [Renderer feature paths](Renderer-Feature-Paths).

## Windows ARM64 mesh policy

The [device defaults](https://github.com/limztudio/NWBLot/blob/main/core/graphics/rhi/device.h) turn off native mesh shaders on Windows ARM64. The [runtime](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/runtime.cpp) also turns them off for an x64 process running on Windows ARM64. The [Vulkan device setup](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_device.cpp) disables the native mesh extension on CPU devices.

The two portable paths share the material's surface logic.

1. Eligible engine mesh draws can reuse object-space vertices and indices. A vertex shader reads them for an indexed draw.
2. Other supported mesh programs use a derived compute stage to expand the geometry. A [vertex shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/mesh/emulation_vs.adhd) reads the output for rasterization.

The native mesh path requires the enabled `meshShader` feature and its draw entry point. `taskShader` is enabled independently when supported. See [Mesh model and skinning](Mesh-Model-and-Skinning) for the data each path needs.

## Texture format portability

A cooked texture stores UASTC data. The [loader](https://github.com/limztudio/NWBLot/blob/main/impl/assets_texture/loader.adhd) tests formats on the selected device and chooses in this order.

| Payload | First choice | Next choice | Uncompressed |
| --- | --- | --- | --- |
| LDR | `ASTC_4x4_UNORM` | `BC7_UNORM` | `RGBA8_UNORM` |
| Opaque HDR | `ASTC_4x4_FLOAT` | `BC6H_UFLOAT` | `RGBA16_FLOAT` |
| HDR with alpha | `RGBA16_FLOAT` | — | The same image contains RGB and alpha. |

The [decoder](https://github.com/limztudio/NWBLot/blob/main/impl/assets_texture/texture_mip_decoder.adhd) combines HDR color and alpha for one sampled image. If a compressed upload fails, the loader can try the remaining formats. If none has the required support the texture cannot load. Keep image bit depth separate from the display mode. An HDR texture can light an SDR scene. See [Texture conversion](Texture-Conversion).

## Framebuffer capture

Windowed drawing requires color-attachment usage. A test that copies the final image also needs transfer-source usage. There are three checks.

1. Enable `setSwapChainReadbackEnabled(true)` [before device creation](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/runtime_feature_options.cpp). The default is off. The setter returns `false` after device creation.
2. Check `isSwapChainReadbackAvailable()`. [Swapchain creation](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_surface.cpp) requests `VK_IMAGE_USAGE_TRANSFER_SRC_BIT` only when enabled and supported by the surface.
3. Check the format. The [smoke capture helper](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/framebuffer_capture.adhd) accepts SDR RGBA8 or BGRA8 in UNORM or sRGB. It needs a nonempty 2D image with one sample, one layer and one mip level. Use `--sdr` for this helper if the project normally requests HDR10.

The helper waits for the requested presentation frame. It copies the application image to a staging texture and checks the accepted submission's queue and device generation before reading the completed copy. It saves a BMP. This tests the engine image. It cannot verify display HDR brightness or desktop composition.

## Check a machine

Run from the repository root. On Linux use `python3`. Close Testbed between runs.

```sh
python -m launcher testbed --config dbg -- --gpudbg
python -m launcher testbed --config dbg -- --gpudbg --disable-hardware-ray-tracing
```

1. Read the [device diagnostics](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_device_diagnostics.cpp). Record the device name, type, API version, driver, queue families and enabled features. Compare the selected adapter in both runs. Changing the ray policy can change the preferred device.
2. For the second run, look for `hardware ray tracing disabled before device creation`. Check that the affected pass used software traversal or its screen path. A driver that supports ray queries can still run this test.
3. If the window opens but a capture skips, check readback support and the format. If both launches fail before the first frame, check the Vulkan loader, required features and the window surface first.
4. Use `dbg` or `opt` for GPU validation. A `fin` launch rejects `--gpudbg`. For performance tests use the same scene, device, resolution and output mode with validation off.

For automated checks, run these commands after a full Windows x64 debug build. The first pair of tests checks the UI and window. The [software ray tracing suite](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/software_raytracing.md) checks that the effects take their software paths. Check the totals for skipped tests.

```powershell
ctest --preset windows-clang-dbg -R "^nwb_ui_layer_(framebuffer|window)_smoke$" --output-on-failure
ctest --preset windows-clang-dbg -L software_raytracing --output-on-failure
```

For a CPU-only Linux check, set `VK_DRIVER_FILES` to an installed compatible software driver's manifest and run the UI tests with a display. Confirm the log identifies a CPU device. The [device test guide](https://github.com/limztudio/NWBLot/blob/main/docs/graphics_device_selection.md) also covers checking hardware preference when both drivers are visible.
