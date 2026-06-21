# NWBLot Wiki

## Runtime Graphics Feature Check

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
- Runtime ray tracing setup completed, including BLAS builds, scene TLAS creation, and RT shadow pipeline plus shader table creation.

Conclusion: on this Linux debug run, Testbed rendered through compute-emulated mesh processing while the ray tracing path was enabled.
