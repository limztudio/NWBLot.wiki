# Caustics

A glass ball in sunlight can make a bright patch on the floor. Rays bend as they enter and leave the ball. Where many rays land close together, the floor receives more light. This pattern is a **caustic**.

There are three things to look for in the same image. [Reflections](Reflections) show the room on the outside of the glass. [Refraction](Refraction) bends the view through it. The caustic lights the **receiving surface**. The renderer finds that light by tracing small packets of energy, called photons, from the light toward the glass.

[Scene setup](#set-up-a-scene) · [One photon](#follow-one-photon-through-glass) · [Photon budget](#read-the-photon-budget) · [Image checks](#check-the-effect-in-isolation)

## Set up a scene

| Part | What to use | Why it matters |
| --- | --- | --- |
| Light | A directional light aimed through the ball. Leave `LightComponent.enableCaustics` at its default of `true`. | Directional and spot lights can emit photons. A point light alone cannot. |
| Glass | A visible mesh with a refractive material, a closed shell and consistent outward faces. | The shader must tell when a ray enters and leaves the material. Transparency alone does not give it this information. |
| Medium | Give the volume a uniform index of refraction and absorption. Set `RendererComponent.opticalBoundaryMode` to `ClosedNested` for a single ball. | The index controls bending. Absorption controls how much light survives a trip through the volume. |
| Receiver | Put a light, matte, opaque floor below the ball. Keep the patch in the camera view. | The final pass checks each landing point against the visible surface at that pixel. |

`ClosedNested` describes volumes inside one another. `ClosedPriority` lets the renderer choose the active medium by priority where volumes overlap. See [Refraction](Refraction) for the boundary rules.

**One unsupported volume can stop photon work for the whole frame.** The default boundary mode is `Unspecified`. If the log says `caustic photons unavailable`, start with the first entity named in the warning. Check every visible refractive renderer. Fix open geometry before giving it a closed volume mode. Overlapping copies suppressed by the optical volume system do not become extra emission targets.

## How the renderer aims photons

1. The renderer gathers refractive renderers with usable meshes and bounds. It transforms each bounding box into world space. For runtime meshes, it expands the local half sizes by a factor of 1.25 before the transform.
2. It selects up to four eligible lights in order of radiant importance. The scene needs at least one target and one selected light. [Shadow slots](Shadows) are separate.
3. It splits the frame's photon budget among light and target pairs. With two selected lights and ten targets there are 20 pairs. A budget of 8,192 gives 409 photons to each pair and one more to the first 12 pairs.
4. It samples a grid across the target as seen along the light direction. A small random offset moves the sample within its cell. For a spot light the starting plane passes through the light position. These rays share a direction. The photon pass does not reproduce a full cone of diverging rays.
5. It scales the energy of a photon by the sampled area, the target count and the inverse photon count. This keeps a smaller grid from simply dimming every photon deposit. The emitter caps light color at 1.5 per channel and intensity at 2. Raising the light above those limits can still change other parts of the image.

A bounding box is only an aiming aid. A ray can pass through the box and miss the glass. A photon count therefore tells you how many attempts the shader makes. It cannot tell you how many will light the floor.

## Follow one photon through glass

The shader finds the closest surface. If a wall blocks the light before the photon reaches any glass, the photon leaves no caustic on that wall. This avoids counting direct light twice.

At the glass, the geometric normal tells the shader whether the ray enters or leaves. It records the media around the crossing and finds the index of refraction on each side. It uses those two indices to bend the ray. It removes the fraction of light reflected at the boundary. Inside a medium, each color fades with distance according to its absorption. Thick glass can give a stronger tint than thin glass.

After a crossing, the shader offsets the next ray slightly from the surface. This keeps it from hitting the same face again. Once the path reaches an opaque surface after passing through glass, the shader returns the hit position and remaining RGB energy.

The loop allows up to 16 steps. It can end sooner for a miss, very little energy, an invalid crossing or an exhausted query budget. Total internal reflection ends this transmitted path. This pass does not follow a separate reflected photon to a new receiver.

### Hardware, software and cuts

- The hardware path uses inline ray queries. The software path walks the [BVH](BVH) in GPU compute.
- Both paths can use a fast pass and a deferred pass, including with active [CSG](CSG-and-Transparency). The split path requires both matching shader variants and room to queue the full current photon budget. The fast pass queues unresolved photon indices for the full boundary trace.
- The direct software CSG route limits each dispatch to 128 groups of 64 lanes and still processes the chosen frame budget. Either traversal can pass through removed material and bend at a retained cut face. An ambiguous boundary normal can end the path.

## How a landing point becomes a pixel

The shader projects the hit into the camera view. It rejects points behind the camera, outside the image or on background pixels. It compares the hit with the world position in the geometry buffer. The tolerance depends on the world distance to the neighboring pixel. This helps keep a hidden floor from lighting a wall in front of it.

The shader checks full-resolution geometry, then folds the weights into up to four half-resolution accumulator cells. It adds each color to a separate integer channel using atomic adds. This means two photons that reach the same pixel can both contribute.

The renderer keeps a running sum. The default decay keeps 85% of an old contribution per decay step. The resolve scales the sum by `2 × (1 − 0.85) = 0.3`. This limits how bright a steady pattern gets as photons accumulate. A moving pattern can take time to fade.

The resolve starts at half width and half height. Five wavelet filters sample neighbors at steps of 1, 2, 4, 8 and 16 texels. Each step smooths a wider area. Distant world positions get less weight, which helps preserve edges. Eligible live deferred lighting can upsample the half-resolution result directly. Other schedules produce a full-resolution irradiance target for downstream lighting. [Global illumination](Global-Illumination) supplies a separate estimate of diffuse bounce.

## Read the photon budget

`CausticQualitySettings.photonGridDivisor` accepts 1, 2 or 4. It divides both sides of the grid. The renderer traces two alternating phases. Each frame gets half the grid.

| Divisor | Grid from a 512 base | Photons per frame | Typical setting |
| ---: | ---: | ---: | --- |
| 1 | 512 × 512 | 131,072 | Renderer default |
| 2 | 256 × 256 | 32,768 | Direct Stress when the logical device exposes `RayQuery` |
| 4 | 128 × 128 | 8,192 | Direct Stress without `RayQuery` |

Hardware uses a 512 base. Software also uses 512 with `NWB_FINAL` or `NWB_OPTIMIZE`. Other software builds start at 128. At that base, divisor 1 already gives 8,192 photons per frame.

The Stress harness accepts `--caustic-photon-grid-divisor`. Compare equal builds, lights, camera positions and warmup times. A smaller grid can increase noise, hide a thin bright line or take longer to settle. The table counts photons across the whole scene.

## Check the effect in isolation

After [building the tests](Build-and-Verification), run the optical test with a display that can show the full 1280 × 900 framebuffer. This example uses Windows ARM64.

```powershell
ctest --preset windows-clang-arm64-dbg -R "^nwb_caustic_optical_capture_smoke$" --output-on-failure
ctest --preset windows-clang-arm64-dbg -R "^nwb_skinned_caustic_csg_transition_smoke$" --output-on-failure
```

The first test captures the combined image and three views with one effect disabled at a time. Compare the same patch of ground with caustics enabled and disabled. The combined image should add light there. Disabling reflection should change the ball while leaving the ground control stable. Disabling camera refraction should change the view through the ball.

The second test checks hardware photon work as CSG changes on a skinned mesh. It needs the requested hardware path. A skip leaves that path untested. If the ball looks correct but the floor stays dark, first check the selected light type and volume warning. Then check the target bounds and whether the landing point is visible.

## Read the implementation

- [Light selection](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/caustic_light_selector.adhd), [target collection](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/rt_caustics_render.adhd) and [work requirements](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/rt_caustics_pipelines.adhd)
- [Photon budget](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/settings.adhd), [pair selection](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/light_pick.adhd) and [emission](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/caustic_photon_emission.adhd)
- [Photon tracing](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/caustic_trace.adhd) and [CSG crossings](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/csg_hit.adhd)
- [Screen deposits](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/splat.adhd), [wavelet filter](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/caustic/caustic_resolve_wavelet.adhd) and [image checks](https://github.com/limztudio/NWBLot/blob/main/tests/smoke/caustic_optical_image_evidence.py)
