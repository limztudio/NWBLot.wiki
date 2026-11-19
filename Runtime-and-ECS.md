# Runtime and ECS

NWBLot's scene and application state run on an Entity-Component-System (`Core::ECS::World`). The generic ECS container lives in `core/ecs/`, while concrete scene, model, mesh, skeleton, CSG, 3D physics, UI, and renderer components and systems live under `impl/ecs_*` (with the 3D rigid-body physics solver under `impl/physics/`).

Almost all ECS component structs, systems, and toolkit data types are authored in **`.adhd`** files under `impl/ecs_*/`, which propagate arena-backed fields from their root or mother arena without explicit `*Arena` parameters, arrange ordinary fields to reduce padding, and generate reflection where declared or required. See [ADHD Language](ADHD-Language).

---

## How `Core::ECS::World` Works

An ECS `World` (`core/ecs/world.h`) manages:

- **Entities (`EntityID`)**: Lightweight IDs created and destroyed in the world.
- **Component Pools**: Dense storage for each component type.
- **Systems (`ISystem`)**: Logic passes that declare which components they read (`readAccess`) and write (`writeAccess`).
- **Messages**: Frame-local message queues for communication between systems.
- **CPU Task Scope (`CpuTaskScope`)**: Owned by the world and backed by the frame's shared `CpuTaskScheduler`, so non-conflicting systems and `View::parallelEach` loops can run in parallel.

### Two-Phase Tick (`prepare` then `update`)

When a project ticks its world (`world.tick(delta)`):

1. **`prepare` phase (serial on the caller thread)**: Systems can safely create/destroy entities and add/remove components.
2. **`update` phase (parallel task graph on `CpuTaskScheduler`)**: The world schedules system `update` calls based on their declared component reads and writes. Systems that only read the same component can run in parallel. Systems with a read/write or write/write conflict run in registration order. UI systems explicitly target `MainThread`.

---

## Concrete ECS Modules (`impl/ecs_*`)

### 1. Scene (`impl/ecs_scene`)

Defined in `impl/ecs_scene/components.adhd`, `camera_types.adhd`, `lighting_types.adhd`, and `view_types.adhd`:

- **`TransformComponent`**: Local position, rotation, scale, optional parent entity, and world matrix.
- **`CameraComponent` & `ActiveCameraComponent`**: Projection settings (FOV, near/far planes) and active camera selection. The renderer reads camera state from these components, not from player input state.
- **`LightComponent`**: Directional, point, and spot light properties, shadow/caustic slots, and soft-shadow source radius / angular radius.

### 2. Mesh and Skinning (`impl/ecs_mesh`, `impl/ecs_skeleton`)

Defined in `impl/ecs_mesh/components.adhd`, `impl/ecs_mesh/runtime/types.adhd`, `impl/ecs_mesh/skinning/submission_state.adhd`, and `impl/ecs_skeleton/components.adhd`:

- **`MeshComponent`**: Attaches a `Mesh` asset or runtime mesh handle to an entity.
- **`SkeletonPoseComponent` & `SkeletonJointPaletteComponent`**: Hold local joint poses and skinning matrices (linear blend or dual quaternion).
- **`SkinnedMeshBindingComponent`**: Links a skinned entity to its `Skin` asset and skeleton entity.
- **`MeshSystem`**: Tracks static and skinned runtime mesh handles and GPU buffers.
- **`MeshSkinningSystem`**: Runs as a render pass before `RendererSystem` to deform skinned vertices and update meshlet bounds on the GPU.

### 3. Model Expansion (`impl/ecs_model`)

Defined in `impl/ecs_model/components.adhd` and `impl/ecs_model/types.adhd`:

- **`ModelComponent`**: References a cooked `Model` asset.
- **`ModelSystem`**: During `prepare`, expands each `ModelComponent` into child entities (`ModelRuntimeComponent`, `ModelObjectComponent`, `ModelSkeletonComponent`, `ModelStaticMeshAttachmentComponent`, `MeshComponent`, `SkinnedMeshBindingComponent`, `RendererComponent`). During `update`, it refreshes object and joint-attachment transforms.

### 4. CSG and Deformable Cuts (`impl/ecs_csg`)

Defined in `impl/ecs_csg/components.adhd`, `deform_types.adhd`, `frame_types.adhd`, and `shape_types.adhd`:

- **`CsgReceiverComponent` (`StaticCsgMeshComponent`, `SkinnedCsgMeshComponent`)**: Marks a mesh as cuttable by a receiver group in opaque and/or transparent passes.
- **`CsgCutterComponent`**: Defines an active boolean cutter shape (`plane`, `box`, `sphere`, `capsule`), transform, and receiver group.
- **CPU Deformable CSG (`impl/ecs_csg/deform_*`)**: Validates and applies sequential boolean cuts to mesh geometry on the CPU with matching preview and commit behavior. See [CSG and Transparency](CSG-and-Transparency).

### 5. Renderer (`impl/ecs_render`)

Defined in `impl/ecs_render/components.adhd` and domain `.adhd` files (`impl/ecs_render/shared/frame_types.adhd`, `impl/ecs_render/deferred/presentation_settings.adhd`, `impl/ecs_render/reflection/settings.adhd`, `impl/ecs_render/shadow/quality_settings.adhd`, `impl/ecs_render/caustic/settings.adhd`, `impl/ecs_render/gi/quality_settings.adhd`, etc.):

- **`RendererComponent`**: Marks an entity visible to the renderer and assigns its `Material` asset.
- **`MaterialInstanceComponent`**: Supplies per-entity overrides for `material_mutable` parameter blocks.
- **`RendererSystem`**: Gathers scene cameras, lights, meshes, materials, and CSG objects, builds the per-frame `GpuTaskGraph`, and records Vulkan rendering passes. See [Renderer](Renderer).

### 6. 3D Rigid-Body Physics (`impl/ecs_physics`, `impl/physics`, `impl/assets_physics`)

Defined in `impl/ecs_physics/components.adhd`, `impl/ecs_physics/system_sync.adhd`, `impl/ecs_physics/system.adhd`, `impl/assets_physics/physics_subsystem.adhd`, and `impl/physics/*.adhd`:

- **`RigidBodyComponent`, `ColliderComponent`, & `PhysicsWorldConfigComponent`**: Rigid-body dynamics/damping/sleep properties, collision shape descriptors, and fixed-step / GPU threshold settings (`PhysicsBackendMode::Auto`).
- **`PhysicsSystem` & `PhysicsWorld`**: Synchronizes ECS transforms, rigid bodies, and colliders with `PhysicsWorld` and optionally dispatches compute shaders via `PhysicsGpuDispatcher` and `PhysicsSubsystem` (falling back to the CPU solver if GPU pipelines are unavailable).

---

## 7. Custom UI System and Toolkit (`impl/ecs_ui`)

NWBLot includes a complete GPU-rendered UI layer in `impl/ecs_ui` and `impl/ecs_ui/toolkit/`. Its components, input state, layout validation, and widget styles are authored in `.adhd`:

- **ECS Components (`impl/ecs_ui/components.adhd`, `layer_types.adhd`, `edit_types.adhd`, `clipboard_types.adhd`, `skin_selection.adhd`)**:
  - `UiPaintComponent`: Attaches a custom UI paint callback to an entity.
  - `UiCanvasComponent`, `UiInteractionComponent`, `UiEditStateComponent`: Manage canvas sizing, focus/capture, and text editing state.
- **Toolkit Core (`impl/ecs_ui/toolkit/`)**:
  - `impl/ecs_ui/toolkit/id.adhd`, `impl/ecs_ui/toolkit/paint.adhd`, and `impl/ecs_ui/toolkit/paint_types.adhd`: Stable `UiId` hashing, draw-snapshot builders, and GPU draw/clip command records.
  - `impl/ecs_ui/toolkit/layout/types.adhd` and `impl/ecs_ui/toolkit/layout/validation.adhd`: Box layout, padding, scroll clamping, and finite-value validation.
  - `impl/ecs_ui/toolkit/input/event_types.adhd`, `impl/ecs_ui/toolkit/input/control.adhd`, `impl/ecs_ui/toolkit/input/pointer.adhd`, `impl/ecs_ui/toolkit/input/popup.adhd`, `impl/ecs_ui/toolkit/input/commands.adhd`, `impl/ecs_ui/toolkit/input/input.adhd`, and `impl/ecs_ui/toolkit/input/router.adhd`: Input contracts, pointer hit-testing, active control capture, keyboard focus, and nested popup stacks.
  - `impl/ecs_ui/toolkit/widgets/*.adhd`: Geometry, state, and style schemas for windows (`impl/ecs_ui/toolkit/widgets/window_geometry.adhd` and `window_style.adhd`), common controls and buttons (`style.adhd`), combo boxes (`combo_style.adhd`), lists (`list_style.adhd`), edit boxes (`edit_box_style.adhd` style/metrics alongside `edit_box_state.adhd` host contract and `edit_box.adhd` view), sliders (`slider_style.adhd`), scrollbars (`scrollbar_style.adhd`, `scroll_viewport_placement.adhd`), progress bars (`progress_style.adhd`), radio groups (`radio_group_style.adhd`), images (`image_style.adhd`), popups (`popup_style.adhd`), and tooltips (`tooltip_style.adhd`).
- **UTF-8 Text & OS Clipboard (`core/os/`)**:
  - `core/os/clipboard_service.h`, `clipboard_text.h`, `text_input_service.h`, `text_input_text.h` provide cross-platform UTF-8 clipboard and IME/text input support used by `UiLayerSystem`.
- **Presentation (`UiLayerPresentation`)**:
  - In `UiLayerPresentation::Scene` mode (used by Testbed), `UiLayerSystem` renders a premultiplied display-linear UI texture that the renderer composites with the 3D scene in the final presentation pass.
  - In standalone mode, it presents the UI layer directly over a black background.

```mermaid
flowchart LR
    Input["Frame Input & OS Text/Clipboard"]
    UI["UiLayerSystem (MainThread ECS Update)<br/>UiPaintComponent callbacks + impl/ecs_ui/toolkit (.adhd)"]
    Layer["Prepared UI Draw Lists & Font/Skin Atlases"]
    Graph["GpuTaskGraph Output Layer<br/>Joined at final SDR / HDR10 presentation"]

    Input --> UI --> Layer --> Graph
```
