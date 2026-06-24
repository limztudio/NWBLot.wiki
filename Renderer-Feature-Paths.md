# Renderer Feature Paths

NWBLot renderer paths are selected from device features and material/shader capabilities. The same authored content should continue to render when optional hardware features are unavailable, as long as the engine has an implemented fallback path.

## Mesh Shader Path

Materials expose mesh and pixel stages for the ECS renderer.

When native mesh shaders are supported:

```text
MeshShader + PS
```

The renderer uses the material mesh stage directly.

## Compute-Emulated Mesh Path

When native mesh shaders are unavailable:

```text
CS + PS
```

The renderer derives compute-emulation resources from the authored mesh shader. The material and shader asset remain the source of truth; authors do not need to maintain a separate compute material.

Smoke tests verify this path by checking logs for the selected `CS + PS` path and by rendering CSG/meshlet scenes on devices without native mesh shader support.

Compute emulation is not strictly tied to missing hardware: the renderer can also select `CS + PS` on a device that does support mesh shaders. The logs distinguish the two cases — one message says the mesh shader was compiled for compute emulation "because this device does not support mesh shaders", the other simply says `CS + PS through compute emulation`.

## Ray Tracing Capability

The ray tracing system queries:

- acceleration structures
- ray tracing pipeline
- ray query

When hardware support is present, it can build BLAS/TLAS resources and create ray tracing shadow pipelines/shader tables.

Runtime logs report capability once. The log line is:

```text
RendererSystem: ray tracing capability - accel struct {}, pipeline {}, ray query {}
```

where the three `{}` are filled with the boolean results of the accel-struct, pipeline, and ray-query feature queries.

## Hardware Shadow Path

When acceleration structures and ray tracing pipeline support are active, the renderer can:

- build per-mesh BLAS resources
- build scene TLAS resources
- upload per-instance shadow material records
- create RT shadow binding sets
- create RT shadow pipeline
- create shader table
- render shadow visibility through ray tracing

The ray tracing path uses an any-hit shader for material-aware shadow transmittance. Transparent hits evaluate the material surface hook through the generated transmittance dispatch and keep tracing; opaque hits terminate traversal. The deferred lighting pass consumes the resulting RGB shadow visibility target.

## Software GPU BVH Shadow Path

When hardware ray tracing is unavailable, the renderer can fall back to a software/GPU-BVH path.

Software path work includes:

- per-mesh BVH build or refit
- BVH bitonic sort resources
- scene BVH buffers
- per-mesh normal/UV attribute buffers for hit shading
- per-instance shadow material records
- software shadow compute pipeline
- software shadow binding set
- GPU traversal into the same shadow visibility target

Debug builds may run BVH self-tests. There are three self-test functions:

- BVH sort
- BVH build (which also validates refit as a second phase)
- scene BVH

## Visibility Target Rule

Deferred lighting always samples shadow visibility. Therefore:

- hardware RT writes RGB transmittance when available
- software BVH writes RGB transmittance when selected
- otherwise renderer clears it to all-lit white

This avoids stale occlusion data affecting later frames.

## Vulkan Device Policy

Windowed Vulkan initialization rejects CPU/software devices, including lavapipe. Native mesh-shader mode remains disabled unless the selected physical device reports the required support.

Feature reporting should reflect enabled feature structs and loaded function pointers, not extension names alone.

Important feature queries include:

- meshlets
- ray query
- acceleration structures
- ray tracing pipeline
- sampler feedback
- variable rate shading
- shader specializations
- virtual resources
- cooperative vector support
- advanced ray tracing extensions

Two details are worth noting: "cooperative vector support" is actually two separate queries (inferencing and training), and "sampler feedback" and "virtual resources" exist in the feature enum but the Vulkan backend currently reports them as unsupported.

## Specialization Data

Vulkan specialization setup uses aligned `u32` payloads with byte-counted `VkSpecializationInfo::dataSize`. This is important because specialization constants are part of pipeline creation and must be ABI-stable.

## GPU Crash Diagnostics

GPU fault injection is opt-in via `NWB_ENABLE_GPU_FAULT_INJECTION`. The runtime gate is the numeric `NWB_DEBUG_GPU_FAULT_INJECTION` environment value:

- unset or `0`: disabled
- any nonzero unsigned value: injected fault address

Device-lost handling captures the crash before debug-trapping error logs. AMD `VK_EXT_device_fault` vendor bytes are packaged as `gpu_crash.rgd`, NVIDIA Aftermath dumps as `gpu_crash.nv-gpudmp`, and the crash path should always emit at least a minimal `gpu_crash.txt`.

## Testbed Observed Path

As a concrete example of feature selection, a Linux debug Testbed smoke run on RADV (`AMD BC-250 (RADV GFX1013)`) showed:

- native mesh shaders were not activated on this device
- the renderer selected compute-emulated mesh processing (`CS + PS`)
- ray tracing was active: acceleration structures, ray tracing pipeline, and ray query were all reported as true

The exact device and selection depend on the GPU and driver, so treat this as one illustrative result rather than a fixed expectation. See [Testbed](Testbed) for the smoke context.
