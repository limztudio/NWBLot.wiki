# Testbed

The Testbed is the current executable project using NWBLot. It links the loader/runtime pieces, scene/model/mesh/skinning/render/UI ECS systems, material/shader/mesh/model/skeleton assets, and the cooked engine/project assets.

It is a useful reference for how a project should use the loader and ECS runtime because it exercises:

- project callback API
- initial world creation
- render pass registration
- cooked volume loading
- shader archive resolution
- typed model/material references
- skinned mesh rendering
- ImGui UI
- smoke-test window capture

## Startup Scene

At startup it creates:

- active camera
- 45-degree directional light
- point light
- female skinned character
- white ground plane
- ImGui control window

The active camera starts at `1280x900` default client size and looks back toward the model. The directional light uses a 45-degree pitch/yaw setup, while the point light provides a cool fill from above/right.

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
- `UiSystem`

These are bootstrap invariants. Testbed asserts that required scene entities and its `ModelSystem` are created successfully, rather than treating a broken fixed startup scene as a recoverable `onStartup` result. An assertion therefore signals invalid Testbed wiring, assets, or engine setup.

Render pass order:

1. `MeshSkinningSystem`
2. `RendererSystem`
3. `UiSystem`

`RendererSystem` is also registered as a frame graph contributor.

## Controls

Camera controls are project-level state:

- `W/S`: forward/back
- `A/D`: left/right
- `Shift`: speed boost
- right mouse drag: mouse look

The Testbed deliberately displays the renderer as a mesh-shader path with compute-emulation fallback because the same authored mesh shader is the source for both hardware and emulated paths.

Project camera input yields to ImGui when the UI system reports keyboard or mouse capture. This prevents fly-camera movement while the user interacts with UI controls.

## UI

The Testbed UI is an ECS `UiComponent` with an ImGui draw callback. The current window shows:

- renderer path note
- character note

The UI system renders after the scene renderer in the render pass list.

## Presentation Output

Testbed requests HDR10 presentation from `ConfigureProjectGraphics` before device creation. On a surface that advertises the HDR10/PQ swapchain format, the renderer presents HDR10; otherwise it logs the reason and continues with SDR. Run Testbed with `python launcher.py run testbed -- --sdr` to force the SDR path. See [HDR10 Presentation](HDR10-Presentation).

## Asset Cooking

The Testbed target automatically cooks assets when `nwb_resource_cooker` is available. It scans:

- `impl/assets`
- `CoolStuff/Testbed/assets`

The output is written to the runtime `res` directory. The runtime loader then mounts the cooked `graphics` volume from that directory.

The Testbed executable links asset modules with whole-archive linkage for mesh, skeleton, model, material, and shader assets so auto-registration can provide the needed codecs.

## Runtime Feature Check (Example)

A Linux debug Testbed smoke run produced the following. Treat it as an illustrative result; the device and feature selection depend on the GPU and driver.

Verification context:

- Build preset: `linux-clang-dbg`
- Testbed smoke output: `__cmake/build/linux-clang-x64/Testing/smoke/<config>/testbed_window_capture.bmp`
- Startup log: a timestamped `__exec/linux/x64/full/<config>/testbed_<timestamp>.log` (per-run, untracked)
- Captured window size: `1280x900`
- Vulkan device: `AMD BC-250 (RADV GFX1013)`

Observed feature selection:

- Native mesh shaders were not activated on this device. The renderer selected `CS + PS` by compiling mesh shaders for compute emulation because the device does not support mesh shaders.
- Ray tracing was active. Acceleration structure, ray tracing pipeline, and ray query capability were all reported as `true`.
- Runtime ray tracing setup completed, including BLAS builds, scene TLAS creation, inline RayQuery opaque shadow trace resources, and the shared soft-shadow resolve path when prepared.
- Shadow-slot lights carry physical soft-shadow source size through scene light data; the exact softness depends on each light's authored `angularRadius` or `sourceRadius`.

Conclusion: on this Linux debug run, Testbed rendered through compute-emulated mesh processing while the ray tracing path was enabled.

## Smoke Test

CTest target:

```text
nwb_testbed_window_capture_smoke
```

The smoke runner starts the executable, waits for the `NWB Testbed` window, captures the frame, and writes:

```text
__cmake/build/linux-clang-x64/Testing/smoke/dbg/testbed_window_capture.bmp
```

On Linux, the capture runner requires `DISPLAY` and defaults `NWB_LINUX_BACKEND` to `x11` unless the caller has already selected a backend. In headless environments, or when X11 cannot open the display, the smoke test skips with code `77` rather than failing.

On X11, the window search accepts either an exact requested title or the requested title followed by a space and runtime suffix, while still checking the process id when the window publishes one. This lets smoke projects share the same capture runner even when they append live diagnostic state to the title bar.
