# Testbed

The Testbed is the current executable project using NWBLot. Its application classes and helpers, including `NWB::Testbed::Project`, live in the `NWB::Testbed` namespace set by `CoolStuff/Testbed/CMakeLists.txt`. The four loader adapters remain in `NWB`. It links the loader/runtime pieces, scene/model/mesh/skinning/soft-body/physics/render/UI ECS systems, material/shader/mesh/model/skeleton/physics assets, and the cooked engine/project assets.

It is a useful reference for how a project should use the loader and ECS runtime because it exercises:

- project callback API
- initial world creation and destruction
- render pass registration (`MeshSkinningSystem`, `SoftBodyMeshSystem`, `RendererSystem`, `UiLayerSystem`)
- 3D rigid-body/subsystem CPU and GPU physics (`PhysicsSystem` + `PhysicsDebugDrawOptions`)
- direct GPU transform patching (`setInstanceTransformPatchContributor`)
- cooked volume loading
- shader archive resolution
- typed model/material references
- skinned and soft-body mesh rendering
- custom UI (5-tab physics/inspection UI plus widget galleries over `impl/ecs_ui/toolkit` + `impl/ecs_ui`)
- smoke-test window capture

## Build and run

Use the repository launcher from the checkout root (`python3` on Linux):

```powershell
python -m launcher testbed --build-only --config opt
python -m launcher testbed --config opt
```

Both commands select the matching preset, configure when needed, and build Testbed with its pipeline and asset dependencies. `--build-only` stops before starting Testbed. The project owns `CoolStuff/Testbed/launch.py`; the root launcher discovers it through `CoolStuff/launch.py`. To build several targets or all targets, use `python -m launcher build <targets...>`. See [Build and Verification](Build-and-Verification) for architecture, domain, custom directory, and test controls.

## Startup Scene and Physics Scene Modes

At startup, `Project::onStartup()` loads the project start scene (`project/scenes/main`, set by `asset.start_scene` in `CoolStuff/Testbed/assets/project.nwb`) via `ActiveSceneSubsystems::loadProjectStartScene(...)`, which binds ten modular subsystems (`renderer`, `mesh`, `deferred`, `bvh`, `shadow`, `gi`, `reflection`, `skinning`, `ui`, `physics`) and instantiates initial entities from `CoolStuff/Testbed/assets/scenes/main.nwb`:

- female skinned character (`project/characters/female/model` + `project/materials/mat_skinned_uv`)
- white ground plane (`project/meshes/ground_plane/model` + `project/materials/mat_white_opaque`)
- physics box and sphere primitives (`physics_box`, `physics_sphere`)

`Project::onStartup()` also sets up directional and point lighting, spawns the active Testbed physics scene (`Default`, `Stress`, or `Showcase` via `TestbedPhysicsSceneMode`), creates the active camera, and attaches the custom UI entity (`NWB Testbed`):

- **`Default`**: stacked boxes/tower and rigid spheres over the ground plane.
- **`Stress`**: multi-body and constrained-joint dynamic simulation workload.
- **`Showcase`**: demonstrates character controller (`CharacterControllerComponent`), vehicle (`VehicleComponent`), ragdoll (`RagdollComponent`), buoyancy fluid volume (`FluidVolumeComponent`) and force field (`ForceFieldComponent`), reduced-coordinate articulation (`ArticulationComponent`), cloth/soft body (`SoftBodyComponent`), sensors, joints, and multiple shape types.

See [Physics and Simulation](Physics-and-Simulation) for the underlying simulation and subsystem contracts.

## World Systems

Testbed creates and verifies these systems:

- `PhysicsSystem` (registered with `RendererSystem::setInstanceTransformPatchContributor`)
- `MeshSystem`
- `RendererSystem`
- `ModelSystem`
- `MeshSkinningSystem`
- `SoftBodyMeshSystem`
- `UiLayerSystem`

These systems are bootstrap requirements. World creation checks allocation and the shader resolver, then creates these systems. If scene entity creation fails, `onStartup` logs the failure and returns false so the loader stops startup.

Render pass order:

1. `MeshSkinningSystem`
2. `SoftBodyMeshSystem`
3. `RendererSystem`
4. `UiLayerSystem`

`RendererSystem` is also registered as a frame graph contributor.

## Controls

Project controls cover camera navigation, physics interaction, and character/vehicle driving (`TestbedControlMode`: `Camera`, `Character`, `Vehicle`; `TestbedCameraMode`: `Fly`, `Chase`, `Orbit`):

- `W/S`, `A/D`, `Q/E`: move / strafe / vertical fly movement (or drive/move character and vehicle in those control modes)
- `Shift`: speed boost in `Fly` camera mode
- Right mouse drag: look / orbit
- Mouse wheel: adjust grab distance while holding an object, orbit distance in `Chase`/`Orbit` mode, or `Fly` speed scale
- Left click / drag: ray-pick entities, soft-body particles, ragdoll bones, or articulation links and manipulate 3D translation gizmo axes
- `Tab`: cycle control mode (`Camera` -> `Character` -> `Vehicle`)
- `Space`: pause/resume physics simulation (or character action / handbrake outside `Camera` mode when UI does not capture keyboard)
- `.` (Period): advance a single fixed physics step
- `R`: reset active physics scene
- `F`: shoot a projectile body forward from the camera
- `G`: trigger a radial explosion
- `F1`: toggle `PhysicsDebugDraw` wireframe overlay
- `F5` / `F9`: save and restore deterministic `PhysicsWorld` snapshots

Project camera and gameplay inputs yield to the UI when `UiLayerSystem::wantsKeyboard()` / `wantsPointer()` report capture. The Testbed displays the selected mesh-processing path (`VK_EXT_mesh_shader`, persistent `VertexIndexed`, or compute emulation).

## UI

The Testbed UI is an ECS `UiPaintComponent` with a paint callback (`drawUiControls` in `CoolStuff/Testbed/`). The main `NWB Testbed` window uses five tabs (`TestbedUiTab`):

- **`Sim`**: physics scene/backend/timing stats, sparklines, scene mode selector (`Default`, `Stress`, `Showcase`), backend selector (`Hybrid`, `CpuOnly`, `GpuFull`), pause/step/reset, and snapshot save/load.
- **`Dbg`**: `PhysicsDebugDrawOptions` toggles (shapes, AABBs, broadphase/BVH trees, contacts, impulses, joints, islands, color modes, labels, and subsystem debug overlays).
- **`Spn`**: interactive spawner for rigid shapes (`Box`, `Sphere`, `Capsule`, `Cylinder`, `Cone`, `Stack`, `Barrel`), `SoftBody`, `Ragdoll`, `Articulation`, `Character`, and `Vehicle`.
- **`Prm`**: runtime physics world/solver settings (gravity, substeps, iterations, interpolation, LBVH/GPU resident toggles).
- **`Ins`**: selected entity inspector (transform, wake/enable/body-type/bullet toggles, gravity scale, impulses, delete, camera focus).

Alongside the main panel sit widget galleries covering combos, search combos, lists, nested popups, numeric integer/float spin and edit boxes, multiline text areas, sliders, radio groups, progress bars, tables/trees/tabs/plots/dock/effects, and `UiSkinPreview` (`ui_skin_preview.adhd`, `ui_gallery_interop.adhd`, `ui_gallery_layout.adhd`, `scene_constants.adhd`, `ui_gallery_constants.adhd`).

The UI system follows the scene renderer in the render pass list and uses `UiLayerPresentation::Scene`. It prepares an independent display-linear layer. The renderer graph joins that layer with mapped scene color in final presentation rather than issuing a second backbuffer draw. The layer is frozen before recording.

## Presentation Output

Testbed requests HDR10 presentation from `ConfigureProjectRuntime` before device creation. On a surface that advertises the HDR10/PQ swapchain format, the renderer presents HDR10. Otherwise it logs the reason and continues with SDR. Run Testbed with `python -m launcher run testbed -- --sdr` to force the SDR path. See [HDR10 Presentation](HDR10-Presentation).

## Asset Cooking

The Testbed target automatically cooks assets when `nwb_asset_builder` is available. The custom `nwb_testbed_assets` target runs `pipeline/launch.py --skip-build` over:

- `impl/assets`
- `CoolStuff/Testbed/assets`

The output is written to the runtime `res` directory. The runtime loader then mounts the cooked `graphics` volume from that directory.

The Testbed executable links asset modules with whole-archive linkage for mesh, skeleton, model, material, shader, texture, font, font atlas, UI skin, sampler, subsystem, scene, graphics, and physics assets so auto-registration can provide the needed codecs.

## Platform-Sensitive Feature Selection

Testbed uses the same capability-driven renderer as every project:

- Windows ARM64 disables native mesh shaders by default, even when a driver advertises them. Eligible fixed engine meshes use persistent indexed raster. Other draw sets use compute emulation. A project may explicitly opt in before graphics instance creation.
- Other supported targets may use native mesh shaders when the device supports them and the project configuration enables them.
- Ray tracing is optional. Hardware acceleration structures, ray queries, and ray-tracing pipelines are used only by paths whose required capabilities are available. Software GPU BVHs cover shadow, GI, and caustic work otherwise.
- Texture upload chooses ASTC, BC, or an uncompressed format from actual Vulkan format support rather than CPU architecture.

The startup log records the selected adapter and active feature paths. See [Platform and GPU Support](Platform-and-GPU-Support) and [Renderer Feature Paths](Renderer-Feature-Paths).

## Smoke Test

CTest target:

```text
nwb_testbed_window_capture_smoke
```

The smoke runner starts the executable, waits for the `NWB Testbed` window, captures the frame, and writes beneath the selected configure preset:

```text
__cmake/build/<configure-preset>/Testing/smoke/<config>/testbed_window_capture.bmp
```

On Linux, the capture runner requires `DISPLAY` and defaults `NWB_LINUX_BACKEND` to `x11` unless the caller has already selected a backend. In headless environments, or when X11 cannot open the display, the smoke test skips with code `77` rather than failing.

The capture runner also covers renderer target replacement: `--resize-client W H` is opt-in (absent by default), uses 2.0 s settle intervals, rejects incompatible modes (application capture, explicit window handles, out-of-range sizes, non-positive or non-finite timeouts, sub-second resize settle), and refuses to combine resize with an active freeze-frame capture or a self-capture request. It waits for the original render, the runtime resize acknowledgement, and the final render before capturing.

On X11, the window search accepts either an exact requested title or the requested title followed by a space and runtime suffix. It checks the process ID when the window publishes one. This lets smoke projects share the same capture runner even when they append live diagnostic state to the title bar. Top-level X11 windows are tagged with `_NET_WM_PID` so headless XWayland teardown can find the exact window for a graceful `WM_DELETE_WINDOW` close even when the window is never mapped.
