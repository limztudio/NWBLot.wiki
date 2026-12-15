# Ray tracing (RT)

A ray asks what a line from one point hits. For a shadow, start on the floor and look toward a light. For a mirror, start on the mirror and look along the reflected direction. The starting point, direction and end of the search change with the question.

The [renderer](Renderer) draws the main opaque view into the G-buffer. This gives it the first visible surface at each pixel. A second ray can leave the camera view. The renderer needs a way to find surfaces that have no pixel in that image.

[Effect guide](#what-each-effect-asks) · [Device choice](#how-the-engine-selects-a-path) · [Scene setup](#build-a-scene-for-hardware-queries) · [Compare both paths](#compare-both-paths)

## What each effect asks

| Effect | Question | What matters at the hit |
| --- | --- | --- |
| [Shadows](Shadows) | How much of the light reaches this point? | An opaque blocker can stop the search. Glass may pass some light. |
| [Global illumination](Global-Illumination) | What light bounces toward a surface sample? | The hit surface, its material and its lighting affect the returned color. |
| [Caustics](Caustics) | Where does light land after it bends through a volume? | Entry and exit faces change the direction. A receiver collects the light. |
| [Reflections](Reflections) | What can I see in this surface? | A hit gives a new point to shade. A miss needs another source of color. |
| [Refraction](Refraction) | What do I see through this object? | The view depends on the materials on each side of a boundary. |

## How the engine selects a path

The loader sets the hardware RT policy before device creation. Automatic selection favors a compatible GPU with acceleration structures and ray queries. Check the [adapter selection rules](Graphics-Device-Selection) when the machine has more than one GPU.

Read the three fields in `RendererSystem: ray tracing capability` separately.

| Log field | What it allows |
| --- | --- |
| `accel struct` | The device can build and read a search structure for geometry. |
| `ray query` | A shader can ask the device to follow a ray inside that structure. The inline path needs both of these features. |
| `pipeline` | The device supports a separate ray tracing pipeline. This flag alone cannot tell you whether inline queries ran. |

When inline tracing is off, compute shaders can walk the engine's [BVHs](BVH) on the selected GPU. Shadows can also use images drawn from the light. Camera reflection and refraction use screen data on this path. See the [effect table](Renderer-Feature-Paths) before comparing two captures.

## Build a scene for hardware queries

1. **Prepare a mesh.** The renderer checks the position buffer, vertex stride and triangle indices. It builds a bottom-level acceleration structure (BLAS) for that geometry. Several instances of one rigid mesh can refer to the same BLAS.
2. **Place each instance.** The scene record stores the transform, a reference to the BLAS, an instance ID and a mask. The ID lets a hit find the matching entry in the frame's material and instance data.
3. **Build the top level.** The top-level acceleration structure (TLAS) covers the placed instances. If GPU physics supplies transforms, the builder can use a patched instance buffer. The query must see the transforms used by this frame.
4. **Publish the resources.** The [task graph](GPU-Task-Graph) orders the builds and the passes that read them. A shader resolves a `GpuAccelStruct` slot through the [address table](Bindless-Descriptor-Heap). The table holds an address. The instance and material buffers still supply the surface data.

A static scene can reuse a matching TLAS. A moving object can change its transform while its mesh stays the same. The renderer can update an accepted TLAS when its storage, instance count, topology and GPU patch mode still match. After 64 consecutive updates it needs a rebuild on the next change. A bending mesh may also need a bottom-level update. The [BVH guide](BVH) explains that separate decision.

See [scene preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/raytracing_scene_acceleration.adhd) and [build and confirmation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/raytracing_mesh_blas_and_tlas_builds.adhd).

## Follow a hit

Consider a point light three meters from the floor sample. With a unit direction, a ray parameter of three reaches the light. Start the search a small distance away from the surface to avoid hitting the floor itself. Stop at the light. An object four meters along that line cannot block this light.

The [ordinary closest-hit query](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/surface_hit.adhd) fills `RayDesc` with the origin, direction and distance limits. It runs `TraceRayInline` and advances the query with `Proceed`. A committed triangle hit gives the distance, face side, instance ID, triangle ID, two coordinates on the triangle and a transform.

Those two coordinates are **barycentric coordinates**. If they are 0.2 and 0.3, the three vertex weights are 0.5, 0.2 and 0.3. The shader can use the weights to find the texture coordinates between the vertices. [Surface reconstruction](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/surface_reconstruct.adhd) turns the geometry result into a surface that a lighting pass can use.

The [instance masks](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/types.adhd) let a query select groups such as opaque blockers, transparent blockers or refractive objects. With [CSG](CSG-and-Transparency) active, the closest-hit code also checks cut geometry. The first triangle on the original mesh may lie inside a hole. The cut can expose another surface closer than the ordinary hit.

## Compare both paths

Run each command in its own process from the repository root. Use `python3` on Linux.

```sh
python -m launcher testbed --config dbg --with-profile
python -m launcher testbed --config dbg --with-profile -- --disable-hardware-ray-tracing
```

1. Record the device name for both runs. Switching the policy can change which adapter wins.
2. Check the capability line. In the second run look for `Loader: hardware ray tracing disabled before device creation`.
3. Look for `built BLAS for mesh` or `built software BVH for mesh` during the first build. A reused mesh may have no new build message.
4. Check the effect itself. For example, `dispatched software shadow traversal` confirms the renderer recorded that work. It says nothing about whether a caustic photon reached the floor.

The [software RT tests](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/software_raytracing.md) check the policy and the work that ran. Use [Build and verification](Build-and-Verification) to run them. For timing, use the [stress test](Rendering-Stress-Test) with the same scene, window size and quality settings on both runs.
