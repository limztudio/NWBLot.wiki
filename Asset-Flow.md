# Asset Flow

This page shows the full journey of an asset in NWBLot—from a source file on disk to an object rendered on the screen.

## The Four Stages of an Asset

Every asset follows a strict one-way path:

```text
1. Authored Source Files (.nwb, .tex) + code-owned .adhd shaders & material modules
    -> 2. Offline Asset Pipeline (dependency_computer -> asset_builder -> asset_gatherer)
    -> 3. Cooked Volume (res/graphics)
    -> 4. Runtime Typed Asset (AssetManager -> ECS / Renderer)
```

Runtime code never reads authored `.nwb` files or compiles shader source. All heavy parsing, validation, and compilation happen offline during the cook step.

```mermaid
flowchart TD
    subgraph Authoring["1. Authored Files"]
        ADHD[".adhd schemas<br/>[asset], [serialize], [subsystem]"]
        NWB[".nwb metadata + .tex + material/shader .adhd"]
    end

    subgraph Cook["2. Offline Pipeline"]
        Dep["dependency_computer<br/>resolves input list"]
        Build["asset_builder<br/>validates, compiles SPIR-V & meshlets, writes .nwba"]
        Gather["asset_gatherer<br/>packs staged volume"]
    end

    subgraph Storage["3. Cooked Volume"]
        Vol["res/graphics<br/>mounted via IFilesystem"]
    end

    subgraph Runtime["4. Runtime Loading & Use"]
        Mgr["AssetManager + AssetRegistry"]
        Sys["ECS Systems & RendererSystem<br/>ModelSystem, MeshSkinningSystem, Global Descriptor Heap"]
    end

    ADHD --> Build
    ADHD --> Mgr
    NWB --> Dep --> Build --> Gather --> Vol --> Mgr --> Sys
```

---

## Stage 1: Authored Files and `.adhd` Schemas

You create or import source assets under an asset root:

- `impl/assets` — shared engine CSG shapes, samplers, built-in meshes, subsystem descriptors, and default UI skins/fonts (`engine/...` virtual paths), while code-owned engine GPU shaders live alongside their owning `.adhd` modules (`impl/ecs_render/*/`, `impl/ecs_physics/simulation/gpu/`, `impl/ecs_mesh/{runtime,skinning}/`, `impl/ecs_ui/toolkit/gpu/`), and are passed to `asset_builder` via `adhd_shaders.list`.
- `CoolStuff/Testbed/assets` (or `tests/smoke/assets`) — project models, materials, textures, shaders, and UI assets (`project/...` virtual paths).

Each asset type's data layout is defined in `.adhd` (such as `impl/assets_material/types.adhd`, `impl/assets_mesh/payload_types.adhd`, `impl/assets_model/types.adhd`, `impl/assets_scene/component_binary.adhd`, `impl/assets_graphics/components.adhd`, `impl/assets_physics/`, and `impl/assets_subsystem/types.adhd`). A `[serialize]` class can generate binary serialization, `.nwb` parsing, and `AssetRef<T>` dependency collection. Asset and subsystem classes use their own `[asset("...")]` and `[subsystem("...")]` contracts. See [ADHD Language](ADHD-Language).

---

## Stage 2: Offline Cooking

When you run `python -m launcher pipeline` (or build `testbed`), the pipeline runs three tools in order:

1. **`dependency_computer`**: Collects the `.nwb` files to build and their transitive dependencies, including referenced UI skin textures.
2. **`asset_builder`**: Parses and validates each `.nwb` file plus code-owned `.adhd` shaders from `--shader-list`, lowers and compiles Slang shaders into SPIR-V in-process via `nwb::slang`, builds meshlets, packs `[material_interface]` parameters, writes standalone `.nwb` cooked assets directly under `__asset_cache/<sha1(lower(absolute path))>.nwba` (notifying via `info(...)` on cache hits) plus project-scoped `.nwba` files in the output directory, and records all entries in `assets.list`.
3. **`asset_gatherer`**: Reads the `.nwba` files, writes them into a temporary staged volume, and publishes the finished `graphics` volume into `res/`, with rollback attempted if promotion fails.

---

## Stage 3: Mounting the Cooked Volume at Startup

When the application starts, `loader` finds the `res/` folder and mounts the `graphics` volume through a read-only `IFilesystem`. The default factory uses `VolumeFileSystem`; projects may supply another factory.

From this point on, the engine accesses assets by **virtual path**, such as:

- `project/characters/female/model`
- `project/materials/mat_skinned_uv`
- `impl/ecs_render/mesh/shared_ms.adhd` (`SharedMeshPipeline`)

---

## Stage 4: Runtime Loading into ECS and the GPU

When an ECS system or the renderer needs an asset:

1. It holds a typed `AssetRef<T>` (for example, `AssetRef<Model>` or `AssetRef<Material>`).
2. It asks `AssetManager` to load that virtual path.
3. `AssetManager` reads the cooked bytes from the mounted `IFilesystem` and uses the registered codec in `AssetRegistry` to deserialize the typed C++/`.adhd` asset object.
4. Subsystems turn those loaded assets into runtime state:
   - **`ModelSystem`** expands a `Model` asset into child entities with mesh, skinning, and skeleton components.
   - **`MeshSystem`, `MeshSkinningSystem`, & `SoftBodyMeshSystem`** upload meshlet buffers, run GPU compute skinning, and generate deformed soft-body meshes.
   - **`PhysicsSystem`** loads `PhysicsSubsystem`, physics materials, collision layer matrices, convex/compound hulls, collision meshes, and heightfields into `PhysicsWorld`.
   - **`RendererSystem`** uploads textures, samplers, and typed material bytes into the global [Bindless Descriptor Heap](Bindless-Descriptor-Heap) and draws the scene.

## Where to Go Next

- [Asset Pipeline](Asset-Pipeline) — Details on how each pipeline stage and asset cooker works.
- [Asset Types](Asset-Types) — Exact authoring fields for every `.nwb` asset type.
- [Cooked Volumes](Cooked-Volumes) — How `.nwba` files, the `.nwbobj` cache, and segmented volumes work.
