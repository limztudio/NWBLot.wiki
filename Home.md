# NWBLot Wiki

Welcome to the **NWBLot** wiki. This guide explains how the engine works in simple, direct language based on the current `main` branch.

## What NWBLot Is

NWBLot is a 64-bit C++23 and Vulkan engine built around four core ideas:

1. **`.adhd` Engine Language (`adhd_compiler`)**: Most first-party code outside `global/`, `core/`, and `pipeline/adhd_compiler/`—spanning `impl/` (including CPU/GPU 3D physics and custom UI), `pipeline/` tools, `utilities/`, `CoolStuff/Testbed/`, and `tests/`, alongside `.adhd` modules paired with C++ boundary files in `loader/` and `logger/`—is authored in `.adhd` and compiled into C++ (`.adhd.h` and `.adhd.cpp`) with automatic memory-arena propagation, field layout packing, reflection, and compiler-chosen inlining.
2. **Offline Asset Cooking**: Source files (`.nwb`, `.tex`, plus `.adhd` shaders, `[material_interface]`, `INwbMaterialSurfaceProvider`, and `INwbDeferredBxdf` modules) are compiled offline by the asset pipeline into a cooked `graphics` volume. The runtime loads ready-to-use binary data instead of parsing text or compiling shaders while running.
3. **Entity-Component-System (ECS) Runtime**: Projects own an ECS `World` where entities hold data components and systems update transforms, models, animations, UI, and rendering state each frame.
4. **Task-Driven CPU & GPU Execution**: `Core::Frame` owns one shared `CpuTaskScheduler` and one `GpuTaskScheduler`. The renderer builds a `GpuTaskGraph` every frame to schedule passes, barriers, and Vulkan descriptor-buffer draws automatically.

```mermaid
flowchart LR
    ADHD[".adhd schemas & classes<br/>adhd_compiler"]
    Assets["Authored assets<br/>.nwb / .tex / material & shader .adhd"]
    Pipeline["Asset pipeline<br/>dependency_computer -> asset_builder -> asset_gatherer"]
    Volume["Cooked graphics volume<br/>runtime/res"]
    Loader["Runtime loader<br/>Core::Frame + AssetManager"]
    Project["Project & ECS World<br/>CoolStuff/Testbed"]
    Renderer["RendererSystem + GpuTaskGraph<br/>Vulkan 1.3 + Descriptor Buffer"]

    ADHD --> Pipeline
    ADHD --> Loader
    ADHD --> Project
    Assets --> Pipeline --> Volume --> Loader --> Project --> Renderer
```

## Quick Start Commands

Run all build and tool commands from the repository root with `python -m launcher` (`python3` on Linux):

```powershell
# Build and run the Testbed application
python -m launcher testbed --config dbg

# Build everything in debug mode
python -m launcher build all --arch x64 --config dbg

# Run the unit and integration test suite
ctest --preset windows-clang-dbg
```

On Linux x64:

```bash
python3 -m launcher build all --arch x64 --config dbg
ctest --preset linux-clang-dbg
```

## Where to Start Reading

If you are new to the project, read these pages in order:

1. **[Start Here](Start-Here)** — A friendly tour of how NWBLot is organized and how data moves from source files to the screen.
2. **[Engine Concepts](Engine-Concepts)** — Plain-English explanations of the main building blocks (`.adhd`, Loader, Frame, ECS, Assets, Cooked Volumes, and the Renderer).
3. **[ADHD Language](ADHD-Language)** — How `.adhd` files are written, what `adhd_compiler` generates automatically, and the rules to follow.
4. **[Frame Life Cycle](Frame-Life-Cycle)** — Step-by-step walkthrough of startup, a single frame, and shutdown.
5. **[Asset Flow](Asset-Flow)** — How source files on disk become cooked runtime assets on the GPU.
6. **[Code Reading Guide](Code-Reading-Guide)** — The exact folders and files to open first when exploring the codebase.

## All Wiki Pages by Topic

### Getting Started
* [Start Here](Start-Here) — First-time walkthrough of the engine.
* [Engine Concepts](Engine-Concepts) — Simple explanations of core engine ideas.
* [ADHD Language](ADHD-Language) — Guide to NWBLot's `.adhd` language and compiler.
* [Glossary](Glossary) — Short definitions of NWBLot terms and file extensions.
* [Code Reading Guide](Code-Reading-Guide) — Suggested order for reading the source files.

### Architecture & Runtime
* [Architecture](Architecture) — Repository folder layout and how modules depend on each other.
* [Frame Life Cycle](Frame-Life-Cycle) — Startup, per-frame loop, and ordered shutdown.
* [Runtime Boot](Runtime-Boot) — How `loader` starts, mounts resources, and shuts down.
* [Project API](Project-API) — How an application like Testbed plugs into the engine.
* [Runtime and ECS](Runtime-and-ECS) — Entities, components, systems, scene hierarchy, and the UI toolkit.
* [Physics and Simulation](Physics-and-Simulation) — 3D rigid-body/subsystem CPU and Vulkan GPU physics, soft-body meshes, and ECS integration.
* [CPU Task Scheduler](CPU-Task-Scheduler) — Shared multi-threaded CPU task execution and `parallel_for`.
* [Filesystem](Filesystem) — Virtual `IFilesystem` mounts and segmented volume files.

### Assets & Pipeline
* [Asset Flow](Asset-Flow) — End-to-end journey of an asset from authoring to rendering.
* [Asset Pipeline](Asset-Pipeline) — How `dependency_computer`, `asset_builder`, and `asset_gatherer` cook assets.
* [Asset Types](Asset-Types) — Authoring rules for shaders, materials, textures, meshes, models, scenes, and UI assets.
* [Cooked Volumes](Cooked-Volumes) — How cooked binary assets are packed, cached, and mounted at runtime.
* [FBX to NWB Conversion](FBX-to-NWB-Conversion) — Importing `.fbx` models and refreshing `.nwb` mesh files.
* [Texture Conversion](Texture-Conversion) — Converting images into linear UASTC `.nwb` + `.tex` pairs with `tex_conv`.
* [Shader and Material System](Shader-and-Material-System) — Slang shaders, `[material_interface]` layouts, `INwbMaterialSurfaceProvider`, and `INwbDeferredBxdf` lighting models.
* [Mesh, Model, and Skinning](Mesh-Model-and-Skinning) — Meshlets, skeletons, skin weights, model expansion, and GPU skinning.

### Rendering & GPU
* [Renderer](Renderer) — Overview of `RendererSystem` and its rendering subsystems.
* [Renderer Frame Flow](Renderer-Frame-Flow) — Resource validation, frame preparation, and GPU task-graph execution.
* [Renderer Feature Paths](Renderer-Feature-Paths) — How the renderer adapts to hardware ray tracing, software BVHs, and mesh paths.
* [GPU Task Graph](GPU-Task-Graph) — Automatic barrier planning, queue assignment, and packet submission.
* [Bindless Descriptor Heap](Bindless-Descriptor-Heap) — Global `VK_EXT_descriptor_buffer` resource and sampler tables.
* [CSG and Transparency](CSG-and-Transparency) — Real-time boolean cuts (CSG), AVBOIT transparency, caustics, and refraction.
* [Reflections](Reflections) — Hybrid screen-space and hardware ray-traced reflections.
* [HDR10 Presentation](HDR10-Presentation) — HDR10/PQ and SDR swapchain output and display tone mapping.
* [Platform and GPU Support](Platform-and-GPU-Support) — Supported OS/CPU targets, Vulkan 1.3 baseline, and mobile/tile GPU rules.
* [Graphics Device Selection](Graphics-Device-Selection) — How the engine picks a hardware or CPU fallback Vulkan adapter.

### Build, Tests & Diagnostics
* [Build and Verification](Build-and-Verification) — Building with `python -m launcher`, presets, CTest, and cook determinism checks.
* [Testbed](Testbed) — The reference sample application in `CoolStuff/Testbed`.
* [Third-Party Packages](Third-Party-Packages) — Offline vendored libraries in `3rd_parties/`.
* [Diagnostics and Telemetry](Diagnostics-and-Telemetry) — Logging, `.namesym` symbol decoding, crash dumps, and GPU timing.
* [Diagnostics and Invariants](Diagnostics-and-Invariants) — Key coding and architectural rules that keep the engine reliable.
