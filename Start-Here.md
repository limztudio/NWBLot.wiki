# Start Here

This page is the easiest starting point for understanding NWBLot. You do not need to know the codebase beforehand.

## The Big Picture in One Sentence

NWBLot compiles `.adhd` code into C++ and cooks `.nwb` assets into binary data. It then runs an ECS world and a Vulkan 1.3 renderer using those built artifacts.

## The Five Main Parts of the Engine

### 1. `.adhd` Schemas and Data Classes

Most code across `impl/`, `pipeline/` cook tools, `utilities/`, `CoolStuff/Testbed/`, and `tests/` (data schemas, ECS components and systems, 3D physics, asset cookers/codecs, UI widgets, renderer passes, and CLI/test modules, with `utilities/cli/` providing shared CLI helpers) is written in `.adhd` rather than handwritten C++, and `loader/` and `logger/` pair C++ boundary files with `.adhd` modules.

During the build, `adhd_compiler` (`pipeline/adhd_compiler/` and `core/metascript/adhd/`) turns each `foo.adhd` file into `foo.adhd.h` and `foo.adhd.cpp`. It automatically manages mother/root/scratch arenas without explicit `*Arena` parameters in `.adhd`, reorders class fields to save memory, decides which functions to inline, and generates binary serializers and `.nwb` asset parsers. See [ADHD Language](ADHD-Language).

### 2. Offline Asset Pipeline

Artists and developers author human-readable `.nwb` files, code-owned `.adhd` shaders (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`), `.adhd` material interfaces and providers (`[material_interface]`, `INwbMaterialSurfaceProvider`, `INwbDeferredBxdf`), and UASTC textures (`.tex`).

The asset pipeline (`dependency_computer`, `asset_builder`, and `asset_gatherer`) validates and compiles those files into a single cooked `graphics` volume inside `res/`. Because all heavy parsing and shader compilation happen during the cook step, the running application starts quickly and never compiles shaders at runtime. See [Asset Flow](Asset-Flow) and [Asset Pipeline](Asset-Pipeline).

### 3. Loader and Frame Runtime

`loader` (`loader/main.cpp`, paired with `loader/project_entry.{h,adhd}`) is the startup shell for NWBLot applications. When you launch an app:

1. It installs crash capture and starts logging.
2. It creates `Core::Frame`, which owns the OS window, input (keyboard, mouse, and gamepads), OS cursor/text-input/accessibility/clipboard services, the Vulkan device (`GraphicsRuntime`), the shared CPU task scheduler (`CpuTaskScheduler`), and the GPU task scheduler (`GpuTaskScheduler`).
3. It mounts the cooked `graphics` volume from `res/` and creates the `AssetManager`.
4. It hands `ProjectRuntimeContext` to the application and enters the main frame loop.

See [Runtime Boot](Runtime-Boot) and [Frame Life Cycle](Frame-Life-Cycle).

### 4. Application and ECS World

An application such as `CoolStuff/Testbed` supplies four loader entry functions. One creates a callback object with startup, update, and shutdown methods.

During startup, the project creates an ECS `World` (`core/ecs/world.h`), registers systems (`PhysicsSystem`, `MeshSystem`, `ModelSystem`, `MeshSkinningSystem`, `SoftBodyMeshSystem`, `RendererSystem`, `UiLayerSystem`), and spawns scene entities (cameras, lights, rigid/soft bodies, 3D models, CSG shapes, and UI panels). Every frame, the project ticks its ECS world to update the scene. See [Project API](Project-API), [Runtime and ECS](Runtime-and-ECS), and [Physics and Simulation](Physics-and-Simulation).

### 5. Task-Graph Renderer

After the ECS world updates, registered render passes prepare their GPU data and build a `GpuTaskGraph` (`core/task/gpu/`).

You can think of `GpuTaskGraph` as an automatic planner for GPU work: renderer systems tell the graph what buffers and images they read or write, and the graph compiler figures out the queue assignments, memory barriers, and submission order. All GPU resources are accessed through one global bindless table (`VK_EXT_descriptor_buffer`). See [Renderer](Renderer) and [GPU Task Graph](GPU-Task-Graph).

```mermaid
flowchart TD
    ADHD["1. .adhd files<br/>Compile into C++ classes, reflection, and serializers"]
    Cook["2. Asset pipeline<br/>Cook .nwb, .adhd shaders/materials, and .tex into res/graphics"]
    Boot["3. Loader + Core::Frame<br/>Create window, Vulkan device, task schedulers, and AssetManager"]
    ECS["4. Project + ECS World<br/>Spawn entities and tick systems each frame"]
    Render["5. Renderer + GpuTaskGraph<br/>Schedule passes, record Vulkan commands, and present"]

    ADHD --> Cook --> Boot --> ECS --> Render
```

## How the Repository Folders Are Organized

| Folder | What Lives Here |
| --- | --- |
| `global/` | Basic building blocks used everywhere: fixed-size numbers (`u32`, `f32`), math/SIMD, strings, containers, `Expected<T, E>`, and OS helpers. |
| `core/` | Engine services that do not depend on a specific game: memory arenas (`alloc`), `.nwb`/`.adhd` compiler (`metascript`), virtual filesystem (`filesystem`), asset manager (`assets`), ECS (`ecs`), CPU/GPU task schedulers (`task`), window/frame (`frame`), and graphics/Vulkan (`graphics`). |
| `impl/` | Concrete asset types (`impl/assets_*`), concrete ECS systems and components (`impl/ecs_*`, including 3D CPU/GPU physics under `impl/ecs_physics/simulation/`), shared module GPU shaders (`impl/ecs_render/*/`, `impl/ecs_physics/simulation/gpu/`, `impl/ecs_mesh/{runtime,skinning}/`, `impl/ecs_ui/toolkit/gpu/`), and shared engine assets (`impl/assets/`). |
| `loader/` | Common startup executable shell that boots `Core::Frame` and calls into a project. |
| `pipeline/` | Build-time tools: `adhd_compiler`, `dependency_computer`, `asset_builder`, and `asset_gatherer`. |
| `utilities/` | Authoring tools: `fbx_to_nwb`, `tex_conv`, `font_builder`, and `ui_skin`. |
| `CoolStuff/Testbed/` | The sample project that brings all systems together in an interactive scene. |
| `tests/` | Unit (`tests/unit`), integration (`tests/integration`), smoke (`tests/smoke`), and A/B (`tests/ab`) tests. |

## Recommended Reading Order

1. **[Engine Concepts](Engine-Concepts)** — Understand each major engine piece in plain words.
2. **[ADHD Language](ADHD-Language)** — Learn how `.adhd` files work and how they generate C++ code.
3. **[Frame Life Cycle](Frame-Life-Cycle)** — Follow one frame from input to screen presentation.
4. **[Asset Flow](Asset-Flow)** — Follow a model, material, or texture from source file to GPU draw call.
5. **[Code Reading Guide](Code-Reading-Guide)** — Open the key files in your editor with a clear map in hand.
