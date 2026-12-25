# Refraction

Look through a glass ball at a striped wall. The stripes should bend inside the ball. A sticker **in front** of the ball should stay in place. This is a useful first check because a tint alone can darken the stripes without moving them.

Refraction changes the view **through** a surface. [Reflections](Reflections) add the view that bounces **off** the surface. [Caustics](Caustics) put light on another surface, such as the floor under the ball. The renderer controls each effect separately.

[Glass setup](#make-a-glass-surface) · [Hardware rays](#hardware-entry-and-exit) · [Screen search](#screen-search-and-fallback) · [Scene checks](#check-a-scene)

## Make a glass surface

Use a transparent material. In its surface hook, pass the base color and world normal to [`NwbMakeGlassSurface`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/mesh/surface.adhd). Here is a return value for a smooth pane with a slight blue tint. The hook supplies `albedo` and `normal`.

```text
return NwbMakeGlassSurface(
    albedo, normal, 1.5h,
    VectorHalf(0.6h, 0.8h, 1.0h, 1.0h), 0.5h
);
```

| Input | What it changes |
| --- | --- |
| `refractionIor` | The index of refraction (IOR) sets the bend. The [camera test](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/ior.adhd) requires a finite value greater than 1. The resolve clamps the index to 4. |
| `tint` | The color of light that survives one unit of travel. The helper mixes white toward this color by the density. |
| `density` | The helper clamps this to 0 through 1 and writes `renderCoverage`. Zero can still bend light. It produces a white absorption tint in this helper. |
| `normal` | The direction the surface faces. It controls the entry angle. For a solid, use a closed mesh with consistent face winding. |

This example writes `shadowAbsorptionTint.rgb` near `(0.8, 0.9, 1)`. After two units inside the glass, the tint alone passes about 64% of red, 81% of green and all of blue. Each boundary also reflects some light. The helper sets roughness to zero and computes the straight-on reflectance as `((IOR - 1) / (IOR + 1))²`. It is about 4% at an IOR of 1.5.

For the ray scene, mark a glass material as `refractive` and keep its surface values consistent with that choice. A light needs its own `enableCaustics` setting to cast a caustic. See the [material system](Shader-and-Material-System) and [shadows](Shadows).

## Choose the camera path

Call these methods on [`RendererSystem`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/module.adhd).

| Method | Default | Effect |
| --- | --- | --- |
| `setRefractionEnabled` | `true` | Set to `false` to stop bending the background. Reflections can still use the glass surface. |
| `setRefractionHardwareTracingEnabled` | `true` | Allow hardware ray queries. Set to `false` to force the screen search for this effect only. |
| `setRefractionDiagnosticsEnabled` | `false` | Collect counters where debug runtime features are available. |
| `tryGetLatestRefractionStatistics()` | — | Returns an `Expected<RefractionStatistics>` for completed work. Check for a value before using it. |

With visible glass, [frame preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/renderer_frame_prepare_and_state.adhd) requests a surface capture if either reflection or refraction is enabled. With only reflection on, the [screen shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_screen_cs.adhd) samples the background at the original pixel and applies glass attenuation. The reflection pass still uses the glass normal. With both off, the renderer can use ordinary [transparent layers](CSG-and-Transparency#overlapping-transparent-surfaces) without that capture.

The hardware preference leaves [device capabilities](Renderer-Feature-Paths) unchanged. If the device lacks the needed features or the scene is not ready, the renderer can use its prepared screen shader. **Software camera refraction uses the depth image.** The software [BVH](BVH) used for other lighting work does not supply an exit point for this shader.

## Follow one pixel

1. Opaque rendering establishes the closest solid surface. Transparent [CSG](CSG-and-Transparency) prepares its cut intervals and caps.
2. A [depth-tested pass](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/avboit_refraction_capture_tasks.adhd) checks opaque depth and writes its own depth. It keeps one primary refracting surface at this pixel. A value below 1 in the capture depth marks a current hit.
3. Capture records depth, normal, IOR, tint, coverage and [identity](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/avboit/refraction_identity.adhd). Two float channels hold the low and high 16 bits of the entity ID. Bit 16 of the first channel marks a front boundary and bit 17 marks a generated cap.
4. The transparency passes skip this primary in their occupancy, extinction and color sums. They separate other fragments in front of the glass from those behind it. This prevents a second layer of tint on the primary.
5. The renderer resolves reflections. The refraction shader can read opaque color plus opaque reflections. It finds the background seen through the glass, applies the glass transmission and writes a color with a validity flag in alpha.
6. The [final composite](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/deferred/composite_cs.adhd) checks current capture depth and the validity flag. For a valid result it adds the separate glass reflection, then puts the foreground back at the original camera pixel.

In linear color, the last step is `frontColor + frontTransmission × (transmittedColor + glassReflection)`. Background transparency already carries a foreground weight. When the shader samples it, it divides out that weight with a floor of `0.0001`. The composite applies the foreground once. A displaced sample may reuse transparent color only where the primary ID matches. Otherwise it can still use the opaque background.

## Hardware entry and exit

The [hardware shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_hw_cs.adhd) shares the scene's top-level acceleration structure (TLAS), mesh data and material records with [ray tracing](Ray-Tracing).

1. **Find the entry.** Reconstruct its position from the camera depth for the glass. When capture cannot certify the entry, a short ray checks for a nonopaque, front-facing hit on the matching entity within the entry distance window. The query requires the instance’s refractive flag, and the diagnostic variant also checks the IOR. A nearby object with the same IOR is a different boundary.
2. **Bend into the volume.** Orient the normal against the incoming ray. The entry uses the ratio `1 / IOR`. A small offset keeps the next ray away from the same surface.
3. **Seek an exit.** The exit must be a back face on the same ray scene instance. The shader interpolates the stored vertex normals. A cut face uses the cutter's geometric normal. A CSG scene selects the `NWB_RT_CSG_ENABLED` variant.
4. **Bend out.** The exit uses the ratio `IOR`. At a steep angle the light may stay inside. This is total internal reflection (TIR). The shader can follow two such bounces. It adds all interior travel to the absorption distance.
5. **Find the background.** A visible opaque hit can reuse the camera image when depth and position agree. For an uncached hit the shader [shades the surface](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/hardware_background_trace.adhd) with simplified direct lighting. Up to two ordinary transparent layers can precede an opaque hit. The third background query is the last.
6. **Apply transmission.** [Absorption](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_common.adhd) grows with path length. Fresnel transmission uses the angles at both entry and exit. The separate reflection pass provides the reflected image.

### When the entry query can be skipped

[Scene preparation](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/raytracing_scene_acceleration.adhd) can certify one isolated refractive instance. It needs a static scene, complete valid bounds, one refractor, no scene CSG and a successful [bounds isolation check](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/refractive_bounds_isolation.adhd). The [per-pixel check](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/interface_hit.adhd) also checks the front face, flags, entity, distance tolerance and near plane. If all pass, the captured entry is enough.

| Path | Typical queries | Maximum logical queries |
| --- | ---: | ---: |
| Certified entry | 2 | 6 |
| Entry traced | 3 | 7 |

The typical case has one exit and one opaque background hit. The limits allow three exit attempts and three background attempts, plus the entry query when needed. CSG can require extra physical work for a single logical query.

## Screen search and fallback

The [screen shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_screen_cs.adhd) bends the incoming ray at the primary surface. The [shared search](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/resolve_common.adhd) takes up to 24 steps. It starts with small steps and spaces them farther apart with distance. It needs an opaque depth at the starting pixel to set the range.

A depth crossing is only a candidate. The reconstructed point must lie ahead on the ray, close to the ray and farther from the camera than the starting surface. Leaving the screen, crossing the near plane or failing a hit check can end the search. When it fails, the shader samples straight through at the original pixel.

| Condition | Result |
| --- | --- |
| Screen mode or no reliable hardware entry or exit | Search from the entry. Use a sheet one unit thick and the entry angle for both transmission factors. |
| Valid exit followed by a miss, another glass volume or too many transparent layers | Search from the exit. Keep its direction, measured thickness and both boundary factors. |
| Search cannot find a usable sample | Keep the appropriate transmission factors and use the original background pixel. |
| TIR still traps the ray after two bounces, the entry direction is invalid, or CSG reports a traversal failure | The hardware shader ends with black transmitted light. The composite can still add foreground and glass reflection. |

Camera refraction models one primary volume per pixel. It does not trace an arbitrary chain of nested media. It has no color dispersion, rough transmission sampling or denoising. An intersecting pair of solids can fail the same-instance exit test. A prism can show dark facets at the TIR limit.

## Exact duplicates

[`RendererComponent`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/components.adhd) defaults to `opticalVolumeCoincidence = Independent`. Each copy contributes. To represent a single pane with duplicate static entities, choose a [grouping policy](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/optics/coincident_volume_types.adhd).

- `IdenticalMaterial` requires the same mesh, material, exact transform and effective surface inputs.
- `SharedGroup` also needs a matching, nonempty `opticalVolumeGroup`. It permits different mutable surface values, such as two tints, when both describe the same boundary. The mesh, material asset and transform must still match.

Both policies assume the surface and geometry hooks are independent of the dense instance index. The highest `opticalVolumePriority` wins. The lowest full entity identity breaks ties. A small translation makes two distinct panes. Runtime meshes, deformed meshes and CSG do not use this grouping.

## Storage and work per frame

The seven full-resolution images add 46 bytes per pixel to the transparency targets before allocation padding, or about 91 MiB at 1920 × 1080. The dispatch buffers are separate.

| Targets | Usual format | Total bytes per pixel |
| --- | --- | ---: |
| Foreground color, normal and IOR, tint and coverage, resolved color | Four `RGBA16_FLOAT` images | 32 |
| Foreground extinction | `R16_FLOAT` | 2 |
| Packed entity and boundary | `RG32_FLOAT` | 8 |
| Glass depth | `D32` | 4 |

The [tile classifier](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/classify_tiles_cs.adhd) checks current capture depth in 8 × 8 tiles. One glass pixel activates the entire tile. The GPU stores each active tile index in four bytes. A [finalizer](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/finalize_tiles_cs.adhd) writes a 32-byte buffer with two dispatch sizes, the active count and a reserved word.

- When all tiles are active and the width fits the dispatch limit, groups map directly to the screen.
- Otherwise groups read the compact tile list. Rows have at most 65,535 groups. Edge groups check pixel bounds.
- The unused dispatch issues zero groups. Empty tiles can keep unused data because the composite checks this frame's depth first.

The [split hardware CSG route](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/rt_refraction_targets_and_tasks.adhd) uses a compatible list of individual pixels from reflection compaction when available and classifies its own list otherwise. It runs fast trace, fast total-internal-reflection continuation, analytic trace, streaming trace, deferred trace and finish dispatches. Its shared list reserves one 32-bit index per pixel after rounding the dimensions up to whole tiles. The deferred storage reserves 53 words of 32 bits per padded pixel, with indirect arguments in separate buffers.

The [graph](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/task_graph_refraction_resolve.adhd) orders the counter clear and classification when needed, indirect dispatch, and the final read. A hardware preparation failure can rebuild a tile list for screen fallback. Resizing replaces the targets and queue together. Include classification and shared scene work when timing the effect.

## Check a scene

Use a debug build. These commands use Windows x64. See [Build and verification](Build-and-Verification) for other presets.

```powershell
python -m launcher build nwb_refraction_smoke --arch x64 --config dbg
ctest --preset windows-clang-dbg -R "^nwb_refraction_capture_smoke$" --output-on-failure
python -m launcher smoke refraction --config dbg --refraction-case torus
```

The [capture test](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/REFRACTION.md) compares disabled, automatic and forced screen modes. Look for movement in **both** stripe directions. Check that the red foreground panel and the area outside the glass stay stable. Add `--refraction-geometry` to the interactive command to inspect the solid shapes.

| Symptom | What to check |
| --- | --- |
| Automatic looks like screen mode | Compare `hardwareRequested`, `hardwareAvailable`, `hardwareReady` and `hardwarePixels` in [completed statistics](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/refraction/types.adhd). Check `csgHardwareEnabled` for a cut scene. |
| A pane has the wrong tint | Check density, path length, duplicate entities and `entryWrongEntities`. A low `entryQueries` count alone can mean a certified entry. |
| The view flattens near an overlap | Check `exitMisses`, `secondaryGlassPixels`, `backgroundLayerCapPixels` and `exitStraightFallbackPixels`. |
| A face is black | Compare `tirEvents` and `tirCappedPixels`. Check `entryFailures`, `exitFailures` and `backgroundFailures` for CSG errors. |
| The frame is expensive | Compare `physicalQueries` with `queryBudgetUnits`. Inspect `cachedOpaqueReturns` and `shadedOpaqueReturns`. Check `overflowFlags` before interpreting totals. |

Use `nwb_refraction_duplicate_capture_smoke` for ties and tint. Use `nwb_refraction_identity_capture_smoke` for nearby entities, near-air IOR and CSG overflow. Use `nwb_refraction_lifecycle_capture_smoke` for toggles and resize. The [test list](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/refraction_smoke.cmake) also covers tile density, diagnostics, cut geometry and GPU validation.
