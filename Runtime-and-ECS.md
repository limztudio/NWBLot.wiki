# Runtime and ECS

NWBLot's scene and application state run on an Entity-Component-System (`Core::ECS::World`). The generic ECS container lives in `core/ecs/`, while concrete scene, model, mesh, skeleton, CSG, 3D physics, UI, and renderer components and systems live under `impl/ecs_*` (with the 3D rigid-body physics solver under `impl/ecs_physics/simulation/`).

Almost all ECS component structs, systems, and toolkit data types are authored in **`.adhd`** files under `impl/ecs_*/`, which propagate arena-backed fields from their root or mother arena without explicit `*Arena` parameters, arrange ordinary fields to reduce padding, and generate reflection where declared or required. See [ADHD Language](ADHD-Language).

---

## How `Core::ECS::World` Works

An ECS `World` (`core/ecs/world.h`) manages:

- **Entities (`EntityID`)**: Lightweight IDs created and destroyed in the world.
- **Component Pools**: Dense storage for each component type.
- **Systems (`ISystem`)**: Logic passes that declare which components they read (`readAccess`) and write (`writeAccess`).
- **Messages**: Frame-local message queues for communication between systems.
- **CPU Task Scope (`CpuTaskScope`)**: Owned by the world and backed by the frame's shared `CpuTaskScheduler`, so non-conflicting systems and `.adhd` `parallel_for` / `View::eachRange` loops can run in parallel.

### Two-Phase Tick (`prepare` then `update`)

When a project ticks its world (`world.tick(delta)`):

1. **`prepare` phase (serial on the caller thread)**: Systems can safely create/destroy entities and add/remove components.
2. **`update` phase (parallel task graph on `CpuTaskScheduler`)**: The world schedules system `update` calls based on their declared component reads and writes. Systems that only read the same component can run in parallel. Systems with a read/write or write/write conflict run in registration order. UI systems explicitly target `MainThread`.

---

## Concrete ECS Modules (`impl/ecs_*`)

### 1. Scene (`impl/ecs_scene`)

Defined in `impl/ecs_scene/component_types.adhd`, `components.adhd`, `hierarchy.adhd`, `camera_types.adhd`, `lighting_types.adhd`, and `view_types.adhd`:

- **`TransformComponent`**, **`LocalTransformComponent`**, **`SceneParentComponent`**, & **`SceneEntityNameComponent`**: Store world-space transforms, local offsets relative to a parent entity (`inheritScale`), and runtime/scoped names. **`SceneHierarchySystem`** (`hierarchy.adhd`) resolves parent-to-child world transforms and prevents cycles.
- **`CameraComponent` & `ActiveCameraComponent`**: Projection settings (FOV, near/far planes, aspect ratio) and active camera selection. The renderer reads camera state from these components, not from player input state.
- **`LightComponent`**: Directional, point, and spot light properties, shadow/caustic slots, and soft-shadow source radius / angular radius.

### 2. Mesh, Skinning, and Soft-Body Meshes (`impl/ecs_mesh`, `impl/ecs_skeleton`)

Defined in `impl/ecs_mesh/components.adhd`, `impl/ecs_mesh/runtime/types.adhd`, `impl/ecs_mesh/skinning/`, `impl/ecs_mesh/soft_body/`, and `impl/ecs_skeleton/components.adhd`:

- **`MeshComponent`**: Attaches a `Mesh` asset or runtime mesh handle to an entity.
- **`SkeletonPoseComponent` & `SkeletonJointPaletteComponent`**: Hold local joint poses and skinning matrices (linear blend or dual quaternion).
- **`SkinnedMeshBindingComponent`**: Links a skinned entity to its `Skin` asset and skeleton entity.
- **`MeshSystem`**: Tracks static and skinned runtime mesh handles and GPU buffers.
- **`MeshSkinningSystem`**: Runs as a render pass before `RendererSystem` to deform skinned vertices and update meshlet bounds on the GPU.
- **`SoftBodyMeshSystem`** (`impl/ecs_mesh/soft_body/system.adhd`): Implements `IRenderPass` and `IRuntimeMeshProvider` to build deformed cloth and volumetric soft-body runtime meshes for `SoftBodyComponent` entities before rendering.

### 3. Model Expansion and Renderer Sync (`impl/ecs_model`, `impl/ecs_model_renderer`)

Defined in `impl/ecs_model/components.adhd`, `types.adhd`, `system.adhd`, and `impl/ecs_model_renderer/model_renderer.adhd`:

- **`ModelComponent`**: References a cooked `Model` asset.
- **`ModelSystem`**: During `prepare`, expands each `ModelComponent` into child entities (`ModelRuntimeComponent`, `ModelObjectComponent`, `ModelSkeletonComponent`, `ModelStaticMeshAttachmentComponent`, `MeshComponent`, `SkinnedMeshBindingComponent`, `RendererComponent`). During `update`, it refreshes object and joint-attachment transforms, and `impl/ecs_model_renderer` syncs child `RendererComponent` and `MaterialInstanceComponent` state from owner entities.

### 4. CSG and Deformable Cuts (`impl/ecs_csg`)

Defined in `impl/ecs_csg/components.adhd`, `deform_types.adhd`, `frame_types.adhd`, and `shape_types.adhd`:

- **`CsgReceiverComponent` (`StaticCsgMeshComponent`, `SkinnedCsgMeshComponent`)**: Marks a mesh as cuttable by a receiver group in opaque and/or transparent passes.
- **`CsgCutterComponent`**: Defines an active boolean cutter shape (`plane`, `box`, `sphere`, `capsule`), transform, and receiver group.
- **CPU Deformable CSG (`impl/ecs_csg/deform_*`)**: Validates and applies sequential boolean cuts to mesh geometry on the CPU with matching preview and commit behavior. See [CSG and Transparency](CSG-and-Transparency).

### 5. Renderer (`impl/ecs_render`)

Defined in `impl/ecs_render/components.adhd` and domain `.adhd` files (`impl/ecs_render/shared/frame_types.adhd`, `impl/ecs_render/deferred/presentation_settings.adhd`, `impl/ecs_render/reflection/settings.adhd`, `impl/ecs_render/shadow/quality_settings.adhd`, `impl/ecs_render/caustic/settings.adhd`, `impl/ecs_render/gi/quality_settings.adhd`, etc.):

- **`RendererComponent`**: Marks an entity visible to the renderer and assigns its `Material` asset.
- **`MaterialInstanceComponent`**: Supplies per-entity overrides for `[material_mutable]` parameter blocks.
- **`RendererSystem`**: Gathers scene cameras, lights, meshes, materials, and CSG objects, builds the per-frame `GpuTaskGraph`, and records Vulkan rendering passes. See [Renderer](Renderer).

### 6. 3D Physics and Subsystems (`impl/ecs_physics`, `impl/ecs_physics/simulation`, `impl/assets_physics`)

Defined in `impl/ecs_physics/components.adhd`, `subsystem_components.adhd`, `system.adhd`, `system_sync.adhd`, `subsystem_bridges.adhd`, `debug_draw.adhd`, `impl/assets_physics/physics_subsystem.adhd`, and `impl/ecs_physics/simulation/*.adhd`:

- **Core Components**: `RigidBodyComponent` (`"rigid_body"`), `ColliderComponent` (`"collider"`), `JointComponent` (`"joint"`), `PhysicsParentComponent` (`"physics_parent"`), and `PhysicsWorldConfigComponent` (`"physics_world_config"`).
- **Subsystem & GPU Export Components**: `CharacterControllerComponent`, `VehicleComponent`, `RagdollComponent`, `FluidVolumeComponent`, `ForceFieldComponent`, `ArticulationComponent`, `SoftBodyComponent`, and `GpuRenderTransformExportComponent`.
- **`PhysicsSystem` & `PhysicsWorld`**: Synchronizes ECS state with `PhysicsWorld`, executes fixed-step CPU or GPU-accelerated simulation (`PhysicsGpuDispatcher`), keeps colliders synchronized with deformable CSG cuts (`syncCsgCuts`), and implements `IGpuTaskGraphInstanceTransformPatchContributor` for direct GPU instance-transform patching. See [Physics and Simulation](Physics-and-Simulation).

---

## 7. Custom UI System and Toolkit (`impl/ecs_ui`)

NWBLot includes a complete GPU-rendered UI layer in `impl/ecs_ui/` and `impl/ecs_ui/toolkit/`. Its components, input router, layout solver, paint engine, text shaper, and widget builders are authored in `.adhd`:

- **ECS Component & Layer Host (`impl/ecs_ui/`)**:
  - `UiPaintComponent` (`"ui_paint"` in `impl/ecs_ui/components.adhd`, carrying `paint`, `visible`, and `order`) is the ECS component that attaches a callback (`Context` / `Builder` declaration) to an entity.
  - `UiLayerSystem` (`layer_system.adhd`, `edit_box_host.adhd`, `clipboard_publications.adhd`, `edit_clipboard_controller.adhd`) drives declaration, layout, input routing, multi-click selection, IME/clipboard synchronization, accessibility tree publication, cursor shape updates, and GPU submission.
- **Paint & GPU Effects (`impl/ecs_ui/toolkit/paint*.adhd`, `impl/ecs_ui/toolkit/gpu/`)**:
  - `PaintBuilder` and `PaintPath` support primitives (`fillRect`, `strokeRect`, `drawLine`, `drawPolyline`, `fillRoundedRect`, `fillCircle`, `fillEllipse`, `drawArc`, `fillConvexPolygon`, Bezier curves, filled/stroked vector paths), linear/radial/conic gradients, drop shadows, blurs, analytic rounded/ellipse clip masks, blend modes, and `rgba16f` offscreen effect layers.
- **Layout & Text (`impl/ecs_ui/toolkit/layout/`, `impl/ecs_ui/toolkit/text/`)**:
  - Non-recursive `LayoutTree` supports `Row`, `Column`, `Overlay`, `Grid`, `ScrollArea`, `Absolute` anchoring, `zIndex` ordering, and shared `validation.adhd` geometry predicates.
  - `TextService` provides UTF-8 extended grapheme boundaries (`GraphemeBoundaryState`), HarfBuzz/FreeType shaping, `TextBidiMode`, word/character wrapping, and rich text spans.
- **Input, Gamepad & Widgets (`impl/ecs_ui/toolkit/input/`, `impl/ecs_ui/toolkit/edit/`, `impl/ecs_ui/toolkit/widgets/`)**:
  - `InputRouter` handles pointer hit-testing, spatial/directional focus traversal, nested popup stacks, and `GamepadNavigationAdapter` (`gamepad.adhd`, supporting up to four gamepads).
  - `EditModel`, `IntegerEditModel`, and `FloatEditModel` back single-line and multiline text editing with undo/redo, ordered `IEditActionSink` actions, and styled IME preedit clauses (`Raw`, `Converted`, `Target`, `Selected`).
  - `Builder` provides windows, buttons, checkboxes, radio groups, sliders, progress bars, combo boxes, searchable combos, virtualized lists, trees (`ITreeDataSource`), tables (`ITableDataSource`), scroll areas, collapsible headers, tab bars, splitters, dock spaces, modal dialogs, menu bars, context menus, toolbars, status bars, toasts, color pickers, drag/drop, hyperlinks, rich text, plots/canvases, and tooltips.
- **OS Services (`core/os/`)**:
  - `IClipboardService`, `ICursorService`, `IAccessibilityService`, and `ITextInputService` provide cross-platform UTF-8 clipboard, hardware cursor shapes/hiding, accessibility trees/announcements/actions, and IME composition/preedit support consumed by `UiLayerSystem`.
- **Presentation (`UiLayerPresentation`)**:
  - In `UiLayerPresentation::Scene` mode (used by Testbed), `UiLayerSystem` renders a premultiplied display-linear UI texture that the renderer composites with the 3D scene in the final presentation pass.
  - In `UiLayerPresentation::Standalone` mode, it presents the UI layer directly over a black background.

```mermaid
flowchart LR
    Input["Frame Input & OS Text/Clipboard"]
    UI["UiLayerSystem (MainThread ECS Update)<br/>UiPaintComponent callbacks + impl/ecs_ui/toolkit (.adhd)"]
    Layer["Prepared UI Draw Lists & Font/Skin Atlases"]
    Graph["GpuTaskGraph Output Layer<br/>Joined at final SDR / HDR10 presentation"]

    Input --> UI --> Layer --> Graph
```
