# NWBLot Engine Wiki

NWBLot is a C++ x64 game/rendering engine built around a cooked asset pipeline, a typed asset runtime, an ECS content model, and a Vulkan-oriented renderer. The repository is split into reusable core systems, concrete engine/content implementations, a resource cooker, a runtime loader, and the Testbed project that exercises the engine.

The engine direction is material-driven rendering over meshlet-style content. Hardware mesh shaders are used when the selected Vulkan device supports them; otherwise the renderer derives an internal compute-emulation path from the same authored mesh shader. Ray tracing is feature-gated independently and can use hardware acceleration when acceleration structures, ray tracing pipelines, and ray query support are present.

## Pages

- [Architecture](Architecture): repository layout, core modules, ownership model, and runtime boot flow.
- [Build and Verification](Build-and-Verification): CMake presets, Linux verification commands, tests, and deterministic cook checks.
- [Asset Pipeline](Asset-Pipeline): authored asset formats, resource cooking, shader/material/mesh/model assets, and cooked runtime payloads.
- [Runtime and ECS](Runtime-and-ECS): loader responsibilities, project callbacks, frame ownership, ECS infrastructure, and content components.
- [Renderer](Renderer): renderer systems, material pass, deferred rendering, CSG, transparency, ray tracing, and UI integration.
- [Testbed](Testbed): the current executable project, startup scene, controls, and latest Linux smoke result.
- [Diagnostics and Invariants](Diagnostics-and-Invariants): logging, crash capture, GPU diagnostics, telemetry, and important design rules.

## Mental Model

The engine can be read as a pipeline:

1. Authored `.nwb`, `.slang`, `.slangi`, and `.bind` files describe content.
2. `nwb_resource_cooker` validates and compiles those sources into deterministic cooked volume payloads.
3. The loader mounts the cooked `graphics` volume from `res`.
4. The asset manager loads typed runtime assets from the mounted volume.
5. Project callbacks create an ECS world and project entities.
6. ECS systems expand models, update skinning, process UI, and collect renderable state.
7. `RendererSystem` prepares frame targets and submits material, CSG, deferred, transparency, shadow, and composite work.
8. The graphics backend executes Vulkan command work, presents the frame, and reports timing, telemetry, and diagnostics.

That separation is the core of NWBLot: authored assets are cooked ahead of runtime, runtime data is strongly typed, scene behavior is ECS-driven, and rendering is organized around material/meshlet content with explicit feature-gated Vulkan paths.
