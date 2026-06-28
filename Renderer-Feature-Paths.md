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

When hardware support is present, it can build BLAS/TLAS resources. Shadow visibility currently uses inline RayQuery compute; other ray tracing work can still depend on the reported pipeline capability.

Runtime logs report capability once. The log line is:

```text
RendererSystem: ray tracing capability - accel struct {}, pipeline {}, ray query {}
```

where the three `{}` are filled with the boolean results of the accel-struct, pipeline, and ray-query feature queries.

## Hardware RayQuery Shadow Path

When acceleration structures and ray query support are active, the renderer can:

- build per-mesh BLAS resources
- build scene TLAS resources
- upload per-instance shadow material records
- create shadow trace and resolve binding sets
- create inline RayQuery shadow trace and adaptive resolve compute pipelines
- trace shadow visibility into a half-resolution target
- edge-adaptively resolve shadow visibility into the full-resolution target consumed by lighting

Shadow selection uses acceleration structures plus ray query. Ray tracing pipeline support is still reported as a graphics capability, but this shadow path is an inline RayQuery compute path rather than an RT pipeline/shader-table path.

Transparent hits evaluate the material surface hook through the generated transmittance dispatch and keep tracing; opaque hits terminate traversal. The integrator pairs transparent intervals with geometric face normals while preserving the material hook's shading normal input, so hard normals stay stable in transparent shadow paths.

The hardware path traces one occlusion ray per half-resolution pixel. `shadow_resolve_cs` reconstructs full-resolution visibility by using geometry-stopped bilinear filtering in flat regions and re-tracing only edge pixels at full resolution. The retrace path uses the same RayQuery helper as the half-resolution trace and averages four subpixel samples for smoother silhouettes. Only active shadow slots are resolved; inactive slots remain at the cleared all-lit value. `NWB_SHADOW_RESOLVE_EDGE_THRESHOLD` can override the per-channel edge threshold for tuning.

## Software GPU BVH Shadow Path

When the acceleration-structure plus RayQuery shadow path is unavailable, the renderer can fall back to a software/GPU-BVH path.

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

## Refractive Caustic Path

Refractive materials can participate in caustic rendering when they are marked with the material `refractive` flag and the scene has at least one light with a caustic slot. The flag is separate from `transparent`; material `.surface` code provides the actual IOR, thickness, transmission, and tint values used by the shader paths.

Both ray tracing backends have caustic photon producers:

- hardware ray tracing dispatches a ray-generation shader over the scene TLAS
- software fallback dispatches a compute shader over the software scene BVH and per-mesh BVHs

Both producers use the same photon push-constant layout, target refractive instance bounds, trace iterative refraction through the material surface data, and splat RGB flux into the same integer screen-space accumulator. The shared resolve pass converts that accumulator into the caustic irradiance texture that deferred lighting samples.

The resolve is spatial, not temporal. It prepares the fixed-point accumulator once, runs a geometry downsample pre-pass into a half-resolution receiver cache, runs five edge-aware a-trous wavelet passes through two half-resolution ping-pong targets, then edge-aware upsamples into the full-resolution irradiance target. The irradiance target is cleared to black each frame; black is the additive identity, so a frame with no caustic work is a no-op for lighting.

Skinned refractors use a per-frame normal repack path so ray-traced shadows and caustics read live deformed normals instead of bind-pose attributes.

## Visibility And Caustic Target Rules

Deferred lighting always samples shadow visibility. Therefore:

- hardware RT writes half-resolution RGB transmittance and upsamples it when available
- software BVH writes RGB transmittance when selected
- otherwise renderer clears it to all-lit white

This avoids stale occlusion data affecting later frames.

Deferred lighting also samples caustic irradiance. Therefore:

- hardware RT and software BVH caustic producers write the same accumulator/resolve target
- otherwise renderer clears the caustic irradiance target to black

This keeps additive caustic lighting deterministic and prevents stale focused light from affecting later frames.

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
