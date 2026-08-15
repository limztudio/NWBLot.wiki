# NWBLot Engine Wiki

NWBLot is a C++ game/rendering engine. The short version is:

```text
author assets -> cook assets -> load typed assets -> build an ECS world -> render with Vulkan
```

The engine is easiest to understand in that order. Authored files such as `.nwb`, `.slang`, `.slangi`, `.bind`, `.surface`, and `.bxdf` are not interpreted directly by the runtime. They are cooked first into binary volume data. The loader mounts that cooked data, the asset manager loads typed assets from it, the project creates an ECS world, and renderer systems turn that world into GPU work.

## Read In This Order

Start with the plain-language pages, then move into the implementation pages.

### 1. Simple Overview

- [Start Here](Start-Here): the engine explained without subsystem detail.
- [Glossary](Glossary): common words used across the codebase and wiki.
- [Engine Concepts](Engine-Concepts): the main moving parts and how they relate.

### 2. End-To-End Walkthroughs

- [Asset Flow](Asset-Flow): how source content becomes runtime data.
- [Frame Life Cycle](Frame-Life-Cycle): what happens from startup through one rendered frame.
- [Code Reading Guide](Code-Reading-Guide): where to start when reading the repository.

### 3. Runtime And Project

- [Architecture](Architecture): repository layout, layers, core modules, and ownership model.
- [Runtime Boot](Runtime-Boot): loader startup, resource mounting, shader archive lookup, and frame-loop handoff.
- [Project API](Project-API): project callbacks, `ProjectRuntimeContext`, world creation, and shutdown.
- [Runtime and ECS](Runtime-and-ECS): entity/component/system behavior, scene components, model expansion, skinning, and UI runtime behavior.

### 4. Assets

- [Asset Pipeline](Asset-Pipeline): the full cook/load path.
- [Texture Conversion](Texture-Conversion): the `tex_conv` authoring tool plus the cooked 2D, cube, and volume texture-asset contract.
- [FBX to NWB Conversion](FBX-to-NWB-Conversion): the `nwb_fbx_to_nwb` importer, package layouts, and canonical mesh-refresh workflow.
- [Asset Types](Asset-Types): shader, material, texture, mesh, skin, skeleton, model, and CSG shape contracts.
- [Cooked Volumes](Cooked-Volumes): volume segment publishing, loader mounting, and typed binary loading.
- [Shader and Material System](Shader-and-Material-System): Slang cooking, shader archives, `.bind` files, `.surface` hooks, `.bxdf` lighting models, typed layouts, and material binding.
- [Mesh Model and Skinning](Mesh-Model-and-Skinning): meshlet payloads, model expansion, skeleton pose data, and GPU skinning.

### 5. Rendering

- [Renderer](Renderer): renderer subsystem overview.
- [HDR10 Presentation](HDR10-Presentation): HDR10/PQ opt-in, SDR fallback, and presentation encoding.
- [Renderer Frame Flow](Renderer-Frame-Flow): detailed per-frame renderer sequence.
- [GPU Task Graph](GPU-Task-Graph): declared GPU work, compiler-owned packet/barrier planning, physical queues, and recovery.
- [Renderer Feature Paths](Renderer-Feature-Paths): mesh shader fallback, ray tracing, software BVH shadows, feature gates, and device policy.
- [Bindless Descriptor Heap](Bindless-Descriptor-Heap): the global resource-addressing contract, renderer-wide heap migration, and required descriptor-buffer transport.
- [CSG and Transparency](CSG-and-Transparency): receiver/cutter rendering, interval passes, cap rendering, and AVBOIT transparency.

### 6. Diagnostics

- [Diagnostics and Invariants](Diagnostics-and-Invariants): rules that should stay true as the engine evolves.
- [Diagnostics and Telemetry](Diagnostics-and-Telemetry): logging, crash packages, GPU crash reports, telemetry, and frame graph capture.

### 7. Build And Project

- [Build and Verification](Build-and-Verification): CMake presets, Linux verification, tests, smoke runs, and deterministic cook checks.
- [Third-Party Packages](Third-Party-Packages): vendored package layout, `nwb_update.txt` metadata, and CMake integration rules.
- [Testbed](Testbed): the current executable project, startup scene, controls, and latest Linux smoke result.

## One Mental Model

If you remember only one thing, remember this:

```text
cooker creates stable runtime data; loader mounts it; ECS describes the scene; renderer consumes the scene.
```

Most design choices in NWBLot follow from that separation. The runtime should consume cooked assets and typed engine services. It should not silently fall back to parsing source assets, compiling shader language, or guessing material layouts while the project is running.

The walkthrough and category pages include flow charts inside the relevant sections, so read them next to the prose they explain.
