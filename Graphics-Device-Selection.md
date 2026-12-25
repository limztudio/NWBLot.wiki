# How NWBLot picks a graphics device

A computer can have more than one Vulkan device. For example, it may have a built-in GPU, a separate graphics card, and a driver that runs Vulkan on the CPU.

## Automatic selection

The default value of `DeviceCreationParameters::adapterIndex` is `-1`. The engine checks each device against the [renderer requirements](Platform-and-GPU-Support). For a window, the device must also be able to show images on that display.

With hardware ray tracing set to automatic, the engine prefers a compatible GPU that supports inline ray queries and acceleration structures. It prefers a separate graphics card within each group of GPUs. If hardware ray tracing is off, ray support does not affect the choice.

A compatible CPU device is the last choice. It needs an installed Vulkan driver and must pass the same required feature checks. The startup log says when rendering runs on the CPU.

### Work through a two-GPU example

Suppose both GPUs can present to the window. The integrated GPU supports inline queries and the discrete GPU lacks them. In automatic mode the integrated GPU wins the ray query check. With hardware RT disabled the discrete GPU wins the device type check. Record the selected device for **both** runs before drawing a conclusion about [ray tracing cost](Rendering-Stress-Test).

A successful headless test can still leave a window problem. A window also needs presentation support, a usable surface and compatible swapchain settings. Check [display output](HDR10-Presentation) if the device initializes but the requested format is missing.

## Choose one device

Set `adapterIndex` to a specific device index before creating the device. The engine checks just that device. If it fails a required check, startup stops and the log explains why.

## Test software ray tracing

Run from the repository root. On Linux, use `python3`.

```sh
python -m launcher testbed --config dbg -- --disable-hardware-ray-tracing
```

The `--` passes the next option to the application. Check the startup log for `hardware ray tracing disabled before device creation`. Then check which graphics device the engine selected.

**Software ray tracing can still run on a GPU.** It uses shader code to search a tree of boxes and triangles. Selecting a CPU Vulkan device runs the graphics workload on the CPU. These settings answer different questions.

## Mesh and task shaders

The [optional feature policy](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/optional_device_feature_policy.cpp) requests mesh shader support independently of task shaders. A device can use the native mesh-plus-pixel path without task shaders. Vulkan enables the task stage when available and disables native mesh shaders on CPU adapters.

## Check hardware ray queries

Start Testbed without the disable option. Check the selected device and ray query support in the log. Then look for the effect you want to test. A device can support a feature even when a scene has no work for it.

Hardware queries use an address table to find the structure that holds the scene. Each slot stores one address in two 32-bit words. Build the graphics volume with the matching asset tools so the loader and shaders agree on this layout.

See [device selection and verification](https://github.com/limztudio/NWBLot/blob/main/docs/graphics_device_selection.md), [software ray tracing tests](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/software_raytracing.md), and [bindless descriptors](Bindless-Descriptor-Heap).

## Check a CPU Vulkan driver on Linux

Use an installed Vulkan driver that supports the [required features](Platform-and-GPU-Support). Set `VK_DRIVER_FILES` to its driver manifest in the test environment. A window test also needs a display, such as X11 or Xvfb. From the repository root run the following commands.

```sh
python3 -m launcher build nwb_ui_layer_smoke nwb_avboit_depth_warp_probe_smoke --arch x64 --config dbg
ctest --preset linux-clang-dbg -R '^nwb_(ui_layer_(framebuffer|window)|avboit_depth_warp_probe)_smoke$' --output-on-failure
```

Check that the log names the CPU device. The UI cases check drawing and window behavior. The depth probe runs a compute shader and reads the result back. A skipped case leaves a gap. Remove the driver override from the test environment before checking automatic GPU preference.

See the [adapter selection code](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_adapter.cpp) and [device capability checks](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_capabilities.cpp).
