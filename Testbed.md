# Testbed

The Testbed is the current executable project using NWBLot. It links the loader/runtime pieces, scene/model/mesh/skinning/render/UI ECS systems, material/shader/mesh/model/skeleton assets, and the cooked engine/project assets.

## Startup Scene

At startup it creates:

- active camera
- 45-degree directional light
- point light
- female skinned character
- white ground plane
- ImGui control window

## Controls

Camera controls are project-level state:

- `W/S`: forward/back
- `A/D`: left/right
- `Shift`: speed boost
- right mouse drag: mouse look

The Testbed deliberately displays the renderer as a mesh-shader path with compute-emulation fallback because the same authored mesh shader is the source for both hardware and emulated paths.

## Latest Runtime Feature Check

Last checked: 2026-06-22 KST with the Linux debug Testbed smoke run.

Verification context:

- Build preset: `linux-clang-dbg`
- Testbed smoke output: `__cmake/build/linux-clang-x64/Testing/smoke/dbg/testbed_window_capture.bmp`
- Startup log: `__exec/linux/x64/full/dbg/testbed_20260622_004117.log`
- Captured window size: `1280x900`
- Vulkan device: `AMD BC-250 (RADV GFX1013)`

Observed feature selection:

- Native mesh shaders were not activated on this device. The renderer selected `CS + PS` by compiling mesh shaders for compute emulation because the device does not support mesh shaders.
- Ray tracing was active. Acceleration structure, ray tracing pipeline, and ray query capability were all reported as `true`.
- Runtime ray tracing setup completed, including BLAS builds, scene TLAS creation, RT shadow pipeline creation, and shader table creation.

Conclusion: on this Linux debug run, Testbed rendered through compute-emulated mesh processing while the ray tracing path was enabled.
