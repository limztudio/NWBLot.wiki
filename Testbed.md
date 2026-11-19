# Testbed

The Testbed is the current executable project using NWBLot. Its application classes and helpers, including `Testbed::Project`, live in the `Testbed` namespace set by `CoolStuff/Testbed/CMakeLists.txt`. The four loader adapters remain in `NWB`. It links the loader/runtime pieces, scene/model/mesh/skinning/render/UI ECS systems, material/shader/mesh/model/skeleton assets, and the cooked engine/project assets.

It is a useful reference for how a project should use the loader and ECS runtime because it exercises:

- project callback API
- initial world creation
- render pass registration
- cooked volume loading
- shader archive resolution
- typed model/material references
- skinned mesh rendering
- custom UI (paint callbacks over `impl/ecs_ui/toolkit` + `impl/ecs_ui`)
- smoke-test window capture

## Build and run

Use the repository launcher from the checkout root (`python3` on Linux):

```powershell
python -m launcher testbed --build-only --config opt
python -m launcher testbed --config opt
```

Both commands select the matching preset, configure when needed, and build Testbed with its pipeline and asset dependencies. `--build-only` stops before starting Testbed. The project owns `CoolStuff/Testbed/launch.py`; the root launcher discovers it through `CoolStuff/launch.py`. To build several targets or all targets, use `python -m launcher build <targets...>`. See [Build and Verification](Build-and-Verification) for architecture, domain, custom directory, and test controls.

## Startup Scene

At startup, `Project::onStartup()` loads the project start scene (`project/scenes/main`, set by `asset.start_scene` in `CoolStuff/Testbed/assets/project.nwb`) via `ActiveSceneSubsystems::loadProjectStartScene(...)`, which instantiates from `CoolStuff/Testbed/assets/scenes/main.nwb`:

- 45-degree directional light
- point light
- female skinned character
- white ground plane

`Project::onStartup()` also creates:

- active camera
- custom UI window (`NWB Testbed` window with renderer/character notes plus widget galleries)

The active camera starts at `1280x900` default client size and looks back toward the model. The directional light uses a 45-degree pitch/yaw setup. The point light provides a cool fill from above/right.

The main scene asset references are:

- character model: `project/characters/female/model`
- character material: `project/materials/mat_skinned_uv`
- ground plane model: `project/meshes/ground_plane/model`
- ground plane material: `project/materials/mat_white_opaque`

The character and ground are model-driven ECS entities. Each owner entity has a `ModelComponent` and a `RendererComponent`; the model system expands the underlying static/skinned objects.

## World Systems

Testbed creates and verifies these systems:

- `MeshSystem`
- `RendererSystem`
- `ModelSystem`
- `MeshSkinningSystem`
- `UiLayerSystem`

These systems are bootstrap requirements. World creation checks allocation and the shader resolver, then creates these systems. If scene entity creation fails, `onStartup` logs the failure and returns false so the loader stops startup.

Render pass order:

1. `MeshSkinningSystem`
2. `RendererSystem`
3. `UiLayerSystem`

`RendererSystem` is also registered as a frame graph contributor.

## Controls

Camera controls are project-level state:

- `W/S`: forward/back
- `A/D`: left/right
- `Shift`: speed boost
- right mouse drag: mouse look

The Testbed displays the selected mesh-processing path. The same authored mesh contract supplies native mesh rendering, eligible persistent indexed raster, or compute-emulated compute-plus-raster draws.

Project camera input yields to the UI when `UiLayerSystem::wantsKeyboard()`/`wantsPointer()` report capture. This prevents fly-camera movement while the user interacts with UI controls.

## UI

The Testbed UI is an ECS `UiPaintComponent` with a paint callback (`drawUiControls` in `CoolStuff/Testbed/`). The main window shows:

- renderer path note
- character note

with further widget galleries (combo/list/edit/image/popup/slider/radio/progress/skin-preview) beside it.
Scene and UI gallery constants live in `CoolStuff/Testbed/scene_constants.adhd` and `CoolStuff/Testbed/ui_gallery_constants.adhd`. Combo, list, nested-popup, popup-tools, and search-combo galleries are backed by `ui_skin_preview.adhd`, `ui_gallery_interop.adhd`, and `ui_gallery_layout.adhd`; numeric-edit and text-area galleries cover the remaining input widgets.

The UI system follows the scene renderer in the render pass list and uses `UiLayerPresentation::Scene`. It prepares an independent display-linear layer. The renderer graph joins that layer with mapped scene color in final presentation rather than issuing a second backbuffer draw. The layer is frozen before recording.

## Presentation Output

Testbed requests HDR10 presentation from `ConfigureProjectRuntime` before device creation. On a surface that advertises the HDR10/PQ swapchain format, the renderer presents HDR10. Otherwise it logs the reason and continues with SDR. Run Testbed with `python -m launcher run testbed -- --sdr` to force the SDR path. See [HDR10 Presentation](HDR10-Presentation).

## Asset Cooking

The Testbed target automatically cooks assets when `nwb_asset_builder` is available. The custom `nwb_testbed_assets` target runs `pipeline/launch.py --skip-build` over:

- `impl/assets`
- `CoolStuff/Testbed/assets`

The output is written to the runtime `res` directory. The runtime loader then mounts the cooked `graphics` volume from that directory.

The Testbed executable links asset modules with whole-archive linkage for mesh, skeleton, model, material, and shader assets so auto-registration can provide the needed codecs.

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
