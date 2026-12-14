# HDR10 presentation

HDR10 lets a display show bright highlights while keeping detail in darker areas. A project can request it at startup. The actual output depends on the window's display surface.

## Request HDR10

Set the option in `ConfigureProjectRuntime` before the engine creates the graphics device. Here is the [Testbed startup code](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_entry.adhd).

```text
b8 ConfigureProjectRuntime(mut ProjectStartupContext context){
    const b8 configured = context.graphics.setBindlessHeapAbi(s_DefaultBindlessHeapAbi)
        && context.graphics.setHDR10OutputEnabled(true);
    return configured;
}
```

The setter returns `false` after device creation. To compare the same project in standard dynamic range (SDR), start Testbed from the repository root with this option.

```sh
python -m launcher testbed --config opt -- --sdr
```

## Check the active output

Look for `output mode` in the Vulkan startup log.

| Message | Meaning |
| --- | --- |
| `HDR10/PQ` | The window uses 10-bit output. PQ is the curve that maps brightness to the values sent to the display. |
| `SDR/sRGB` | The window uses SDR. If you requested HDR10, look for the fallback reason in the same log. |

For HDR10, Vulkan must enable `VK_EXT_swapchain_colorspace`. The surface must offer `VK_FORMAT_A2B10G10R10_UNORM_PACK32` with `VK_COLOR_SPACE_HDR10_ST2084_EXT`. If either condition fails, the engine looks for a compatible SDR format. The optional `VK_EXT_hdr_metadata` extension lets the engine send brightness and color details to the display.

## Adjust brightness

Pass [PresentationSettings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/presentation_settings.adhd) to `RendererSystem::setPresentationSettings`.

- `exposure` scales scene brightness in both modes. It defaults to `1` and must be finite and at least zero.
- `toneMap` selects `Reinhard` or `LinearClamp` for SDR. The default is `Reinhard`.
- `shoulder` controls the SDR curve for highlights. It defaults to `0.65` and must be finite and positive.

## Keep the color conversion in one place

The renderer keeps light values linear while combining surfaces, glass and reflections. Values above one carry bright detail. Avoid clamping those values in a material shader.

The final pass maps the scene to the display and blends the UI. In HDR10 it uses Rec.2020 colors, 203 nits for reference white and a 1,000-nit target peak. It applies PQ once, after blending. In SDR the output image performs sRGB conversion.

See [HDR10 color math](https://github.com/limztudio/NWBLot/blob/main/impl/assets_graphics/common/hdr10.adhd) and [Vulkan surface selection](https://github.com/limztudio/NWBLot/blob/main/core/graphics/vulkan/swap_chain_surface_policy.cpp).
