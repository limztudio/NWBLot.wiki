# HDR10 presentation

A scene can contain a dim room and a bright reflection of the sun. The renderer keeps both light levels until the last pass. The last pass maps that light to the display. HDR10 can preserve more contrast in the highlights. Standard dynamic range (SDR) uses a different display curve.

**Check the active output in the Vulkan log.** A successful request means the project set a preference. The window's surface determines which format the engine can use.

## Request HDR10

The [device settings](https://github.com/limztudio/NWBLot/blob/main/core/graphics/rhi/device.h) default to SDR. Request HDR10 in [`ConfigureProjectRuntime`](Project-API) before device creation. [Testbed](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd) sets both the descriptor heap layout and the output preference.

```text
b8 ConfigureProjectRuntime(mut ProjectStartupContext context){
    const b8 configured = context.graphics.setBindlessHeapAbi(s_DefaultBindlessHeapAbi)
        && context.graphics.setHDR10OutputEnabled(true);
    return configured;
}
```

The [setter](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/runtime_feature_options.cpp) returns `false` after device creation. To compare both paths, start Testbed twice from the repository root. Close the first run before starting the second. Keep the same display, scene, camera and exposure.

```sh
python -m launcher testbed --config opt
python -m launcher testbed --config opt -- --sdr
```

The [loader](https://github.com/limztudio/NWBLot/blob/main/loader/main.cpp) applies `--sdr` after project setup and before device creation. The second run forces SDR. Both runs can use SDR if the active surface lacks HDR10.

## Check the active output

The **swapchain** is the set of images that the window presents. Look for `output mode`, format and color space in the [Vulkan swapchain log](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_surface.cpp).

| Log or result | Meaning |
| --- | --- |
| `HDR10/PQ` | The surface accepts 10-bit color with the ST.2084 transfer curve. PQ stands for perceptual quantizer. It turns display brightness into encoded values. |
| `SDR/sRGB` | The surface uses the SDR path. Check the startup request, `--sdr` and any HDR fallback message. |
| `VK_EXT_swapchain_colorspace is unavailable` | The Vulkan instance cannot select the HDR color space. |
| `the active surface does not advertise a HDR10/PQ format` | The extension is present. The window does not offer the required format and color space together. |
| No compatible HDR10 or SDR format | Swapchain creation fails. Check the chosen adapter, window surface and available formats. |

The [format selector](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/swap_chain_surface_policy.cpp) tries HDR10 when requested and allowed. It needs `VK_FORMAT_A2B10G10R10_UNORM_PACK32` with `VK_COLOR_SPACE_HDR10_ST2084_EXT`. The engine names this back buffer `R10G10B10A2_UNORM`. A 10-bit format alone does not prove HDR output.

For SDR, the engine tries the requested format first. With the normal sRGB request, it can use either RGBA8 or BGRA8 in `VK_COLOR_SPACE_SRGB_NONLINEAR_KHR`. Both paths require the surface to accept a color attachment.

When `VK_EXT_hdr_metadata` and its entry point are available, the backend sends [display metadata](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context.cpp) for Rec.2020 primaries and a D65 white point. The [target values](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/backend_context_detail.h) are 0.005 to 1,000 nits, a maximum content light level of 1,000 nits and a maximum frame average of 400 nits. These are fixed mastering values. They do not measure the monitor or the current frame. HDR10 output can work without this optional extension.

## Adjust brightness

Use [`PresentationSettings`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/presentation_settings.adhd) for the scene. Check the return value from `RendererSystem::setPresentationSettings`. The renderer validates every field, including SDR settings while HDR10 is active.

| Field | Default | Effect |
| --- | --- | --- |
| `exposure` | `1.0` | Multiplies the scene in both modes. Must be finite and at least zero. |
| `toneMap` | `PresentationToneMap::Reinhard` | Selects `Reinhard` or `LinearClamp` for SDR. |
| `shoulder` | `0.65` | Positive finite value in the SDR Reinhard curve. Increasing it makes a given scene value darker. |

To test the scene at half exposure, pass a fresh settings object with one change. This also selects the default SDR curve.

```text
b8 SetHalfExposure(mut RendererSystem renderer){
    PresentationSettings settings = PresentationSettings();
    settings.exposure = 0.5f;
    return renderer.setPresentationSettings(settings);
}
```

For an exposed linear channel value `x`, SDR Reinhard outputs `x / (x + shoulder)`. At the default shoulder, `x = 1` gives about 0.606 and `x = 4` gives about 0.860. Linear clamp gives 1 in both cases. These numbers are before UI blending and sRGB encoding.

## Keep the color conversion in one place

[Lighting](Renderer-Frame-Flow), [transparency](CSG-and-Transparency), [refraction](Refraction) and [reflections](Reflections) exchange linear light values. A value above 1 carries highlight detail. Clamping it to 1 in the material loses that detail before the display pass can use it. Coverage stays in the range 0 to 1.

The [presentation shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/composite_pipeline.adhd) reads the scene and applies exposure. UI arrives as a separate linear Rec.709 layer. Its RGB already includes its alpha. The blend is `uiRGB + sceneRGB × (1 - uiAlpha)`.

| Step | SDR | HDR10 |
| --- | --- | --- |
| Scene | Apply the selected SDR curve. | Convert linear Rec.709 to Rec.2020. Map the scene to brightness in nits. |
| UI | Use the display-linear UI color. | Convert the UI to Rec.2020 and scale white to 203 nits. |
| Blend | Combine the layers in linear display color. | Combine the layers in linear nits. |
| Encode | The sRGB attachment converts the result. | Encode PQ once, then write the 10-bit image. |

A nit is a unit of display brightness. In [HDR10 color math](https://github.com/limztudio/NWBLot/blob/main/impl/assets_graphics/common/hdr10.adhd), a scene channel `x` in Rec.2020 first becomes `v = 203 × x`. The shader maps it to `1000 × v / (v + 797)` nits. A value of 1 maps to 203 nits. A value of 4 maps to about 505 nits. Brighter values approach 1,000 nits. The PQ encoding uses an absolute scale of 10,000 nits.

The [standalone UI shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_ui/toolkit/gpu/output_pipeline.adhd) uses the same UI white point over black. Scene exposure should leave an opaque UI panel unchanged.

## Verify the result

- If changing `shoulder` has no visible effect, check the output mode and SDR curve. Only SDR Reinhard uses this setting.
- If the scene looks washed out, check for early color encoding or a second display transform. Test a neutral white surface and a bright reflection.
- If UI edges turn dark, check that the UI color includes alpha exactly once. If changing scene exposure changes an opaque UI panel, check where the panel enters the frame.
- If a capture fails while presentation works, check [framebuffer readback](Platform-and-GPU-Support#framebuffer-capture). Surface support for drawing and copying are separate checks.

For a repeatable check, use the [graphics tests](https://github.com/limztudio/NWBLot/blob/main/tests/unit/ecs_graphics/ecs_graphics_mesh_and_optics_cases.adhd). These cover invalid settings, zero exposure and HDR scene/UI blending. The following example uses Windows x64. See [Build and verification](Build-and-Verification) for other presets.

```powershell
python -m launcher build nwb_ecs_graphics_tests --arch x64 --config dbg
ctest --preset windows-clang-dbg -R "^nwb_ecs_graphics_tests$" --output-on-failure
```

The tests check the math and settings. Use the startup log on the target display to verify the active swapchain.
