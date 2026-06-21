# NWBLot Engine Wiki

NWBLot is a C++ x64 game/rendering engine built around a cooked asset pipeline, a typed asset runtime, an ECS content model, and a Vulkan-oriented renderer. The repository is split into low-level utilities, reusable engine infrastructure, concrete engine/content implementations, a resource cooker, a runtime loader, and project code.

The engine direction is material-driven rendering over meshlet-style content. Hardware mesh shaders are used when the selected Vulkan device supports them; otherwise the renderer derives an internal compute-emulation path from the same authored mesh shader. Ray tracing is feature-gated independently and can use hardware acceleration when acceleration structures, ray tracing pipelines, and ray query support are present.

The central idea is strict separation between source content and runtime content:

1. Authored `.nwb`, `.slang`, `.slangi`, and `.bind` files describe assets.
2. `nwb_resource_cooker` parses, validates, compiles, and packs those assets.
3. Runtime mounts cooked volume segments from `res`.
4. The asset manager loads typed runtime assets from cooked binary payloads.
5. Project code creates an ECS world and registers render/update systems.
6. Renderer systems consume ECS state, material assets, meshlet payloads, and cooked shaders.

## Pages

- [Architecture](Architecture): repository layout, layers, core modules, and ownership model.
- [Runtime Boot](Runtime-Boot): loader startup, cooked volume mounting, shader archive lookup, and frame loop handoff.
- [Project API](Project-API): project callbacks, `ProjectRuntimeContext`, Testbed world wiring, and shutdown rules.
- [Runtime and ECS](Runtime-and-ECS): world, entity, component, system, message, scene, model, skinning, and UI runtime behavior.
- [Build and Verification](Build-and-Verification): CMake presets, Linux verification commands, tests, smoke runs, and deterministic cook checks.
- [Asset Pipeline](Asset-Pipeline): end-to-end asset cooking and runtime loading overview.
- [Asset Types](Asset-Types): shader, material, mesh, skin, skeleton, model, and CSG shape asset contracts.
- [Cooked Volumes](Cooked-Volumes): volume segment publishing, loader mounting, and typed binary loading.
- [Shader and Material System](Shader-and-Material-System): Slang cooking, shader archive records, `.bind` files, typed material layouts, and binding `6`.
- [Mesh Model and Skinning](Mesh-Model-and-Skinning): meshlet payloads, model expansion, skeleton pose data, and GPU skinning.
- [Renderer](Renderer): renderer subsystem overview.
- [Renderer Frame Flow](Renderer-Frame-Flow): per-frame prepare/render sequence from ECS state to presentation.
- [Renderer Feature Paths](Renderer-Feature-Paths): mesh shader fallback, ray tracing, software BVH shadows, Vulkan feature gating, and device policy.
- [CSG and Transparency](CSG-and-Transparency): receiver/cutter model, interval passes, cap rendering, and AVBOIT transparency.
- [Diagnostics and Invariants](Diagnostics-and-Invariants): high-level rules that should not be broken.
- [Diagnostics and Telemetry](Diagnostics-and-Telemetry): logging, crash packaging, GPU crash reports, telemetry, and frame graph capture.
- [Testbed](Testbed): the current executable project, startup scene, controls, and latest Linux smoke result.

## Mental Model

Read the engine as a pipeline rather than a single runtime that interprets everything directly:

```text
source assets -> cook -> volume -> typed assets -> ECS world -> renderer frame -> graphics backend
```

That separation is the core of NWBLot. Authored content is validated ahead of runtime, runtime data is loaded through typed codecs, scene behavior is ECS-driven, and renderer work is organized around material/meshlet content with explicit feature-gated Vulkan paths.
