# CSG and Transparency

NWBLot integrates CSG, transparent rendering, and refractive caustics into the material-driven renderer. CSG receivers and cutters are ECS components; shape definitions and shader modules are cooked assets; transparent rendering uses AVBOIT-style passes that share the same scene lighting and material infrastructure as opaque rendering. Hardware ray tracing is optional; see [Platform and GPU Support](Platform-and-GPU-Support#ray-effects-and-software-bvhs).

## CSG Components

CSG receiver components:

- `StaticCsgMeshComponent`
- `SkinnedCsgMeshComponent`

Both derive receiver behavior from `CsgReceiverComponent`:

- receiver group
- enabled flag
- affect opaque pass
- affect transparent pass

CSG cutter component:

- receiver group
- shape type
- world-to-shape transform
- shape-to-world transform
- parameter bytes
- active flag

Receiver groups let cutters affect only selected receiver sets.

## Built-In Shapes

Built-in shape assets:

- plane
- box
- sphere
- capsule

Each cooked shape entry provides a shape name, shader module include, eval include, and generated module include. At runtime the shape registry pairs each shape with a descriptor (`CsgShapeTypeDesc`: parameter byte size, default parameter bytes, and a required CPU bounds callback) and assigns it a shape type id on the registry wrapper (`CsgShapeTypeInfo`). The compact GPU id is a deterministic projection of the canonical shape-name hash, not a registration-order ordinal, so cook and runtime agree even when registration order differs. Both sides reject a collision; registration also rejects a null bounds callback.

Generated CSG include files allow renderer shaders to evaluate the active registered shape set consistently. The cooker preflights canonical generated include paths before clearing or writing the tree, so two different modules cannot silently overwrite each other's generated include.

## CSG Frame State

Renderer prepare builds CSG frame state when CSG candidates exist in the world. `CsgFrameState` itself carries work flags and counts:

- opaque static work
- opaque skinned work
- transparent static work
- transparent skinned work
- receiver and cutter counts

Receiver/cutter grouping is held separately in a `CsgFrameReceiverLookup` (a map from receiver group to cutter ranges), and the affected screen-space work region lives on the GPU-side `CsgFrameGpuData`, not on `CsgFrameState`.

Preparation resolves each candidate cutter against the receiver's local/world bounds and its registered shape bounds. A finite cutter that does not intersect a finite receiver is skipped; an intersecting finite cutter clips the CSG work bounds, while an unbounded cutter uses the receiver bounds. A valid but non-finite receiver bound cannot safely cull, so it remains in the CSG path rather than being rejected by an invalid early-out. This keeps peel, clear, and cap work limited to meaningful receiver/cutter overlap without losing viable work.

If no CSG candidates exist, renderer work uses an empty CSG frame state and skips interval work.

## CSG Heap Contract

CSG passes use the global [Bindless Descriptor Heap](Bindless-Descriptor-Heap), not pass-local resource descriptors. One uniform `CsgClipContextSlots` heap entry selects the persistent receiver-range and cutter buffers, material/mesh inputs, deferred target-generation slots, and interval-sample state.

Resource validation creates or recreates CSG targets and their heap handles before rendering begins. If a persistent CSG buffer grows, the renderer publishes a fresh heap handle and retires the old handle through the in-flight quarantine; draw and dispatch paths only consume validated slot contexts.

## Opaque CSG Flow

Opaque CSG work during renderer command recording:

1. gather regular, CSG, and receiver-surface draw partitions
2. begin the first G-buffer raster segment with attachment clears and clear CSG interval targets for the affected region
3. upload CSG frame buffers
4. upload interval sample state
5. dispatch interval peel
6. render receiver surface
7. build receiver spans
8. combine intervals
9. render CSG draw items
10. render interval caps

This lets the material pass and CSG system cooperate without moving CSG into a separate renderer unrelated to material state.

G-buffer color and depth initialization uses attachment load operations in the first raster segment. Continuations load the preserved attachments, which avoids standalone full-surface transfer clears and keeps the path friendly to tile-based GPUs without requiring vendor-specific tile extensions.

The opaque CSG path branches out of normal material rendering only when receivers and cutters participate in the current frame:

```mermaid
flowchart TD
    Components["Receiver and cutter components"]
    Prepare["Build CSG frame state"]
    Gather["Gather draw partitions"]
    Clear["Clear affected deferred and interval targets"]
    Upload["Upload CSG frame buffers"]
    Peel["Dispatch interval peel"]
    Receiver["Render receiver surfaces"]
    Spans["Build receiver spans"]
    Combine["Combine intervals"]
    Draw["Render CSG draw items"]
    Caps["Render interval caps"]
    Continue["Continue shadows, lighting, and composite"]

    Components --> Prepare --> Gather --> Clear --> Upload --> Peel --> Receiver --> Spans --> Combine --> Draw --> Caps --> Continue
```

## CSG Receiver Surface

Receiver surface rendering is separate from regular opaque material draws. It exists so interval computation can know where receiver surfaces are in screen space and where cutter intervals should affect the final image.

## CSG Caps

Cap rendering fills surfaces exposed by CSG operations. Cap behavior must stay attribute-aware and consistent with receiver material/shading expectations.

## Transparent Rendering

Transparent materials use the AVBOIT path. Material assets still drive transparent rendering; transparent rendering is not a separate untyped shader path.

For surface-authored transparent materials, the cook generates transparent occupancy, extinction, and accumulate pixel shaders from the same `.bind` and `.surface` pair. The accumulate shader evaluates the material `.surface` hook, builds a BXDF surface, and dispatches the material's `.bxdf` before applying AVBOIT accumulation. Explicit-shader transparent materials receive the engine fixed transparent shader set. A cooked transparent material must carry all three AVBOIT shader references, while an opaque material carries none; build, serialization, and load validation reject a partial set.

AVBOIT resources include:

- low-resolution raster/coverage targets
- depth warp targets
- extinction accumulation
- integration/transmittance targets
- transparent accumulation
- target heap handles and slot records
- final integration with deferred targets

## Transparent Frame Flow

Transparent renderer flow:

1. prepare AVBOIT pass resources if transparent renderers exist
2. clear AVBOIT targets when transparent data exists or stale targets need clearing
3. build transparent CSG intervals when CSG participates in transparent work
4. render the occupancy material pass
5. dispatch depth warp
6. render the extinction material pass
7. dispatch integration
8. render the accumulate material pass
9. combine the transparent result with the deferred/composite output

The dispatches interleave with the material passes (occupancy -> depth warp -> extinction -> integration -> accumulate) rather than all following them.

Transparent rendering shares scene camera, light, material, and CSG state with the opaque path.

Transparent shadowing is also material-driven. Transparent occluders contribute RGB transmittance from the same surface hook used by the raster paths. The software GPU-BVH traversal consumes the cook-generated transmittance dispatch. On RT hardware, transparent occluders still use the software traversal because the RayQuery path is opaque-only; when soft transparent resources are ready, the colored transparent signal is denoised with the RGB soft-shadow resolve and fold-multiplied onto the soft opaque visibility. If that soft fold is unavailable, a full-resolution software traversal multiplies transparent color onto the hardware-written opaque shadow mask.

On the software path, transparent soft shadows can use a separate half-resolution colored trace, the RGB soft-shadow resolve, and a final multiply fold onto the soft opaque visibility. If the soft transparent path is not available, the renderer falls back to the transparent coarse/adaptive/compact path or the uniform transparent multiply.

## Refractive Caustics

Refractive caustics are tied to material authoring, not to a separate hard-coded glass path. A material marked `refractive` is eligible as a caustic caster; its `.surface` hook supplies the shader-side refraction and transmission values. Lights with caustic slots provide the emission source.

The renderer supports both capability-selected backend paths:

- hardware ray tracing traces caustic photons through the TLAS
- software fallback traces caustic photons through the software scene BVH and per-mesh BVHs

Both paths target refractive instance bounds, splat photon flux into the same RGB integer accumulator, and use the same resolve pass. The resolve writes screen-space caustic irradiance that deferred lighting adds before tone mapping. The irradiance target is cleared to black each frame, so absent resolved caustic work contributes nothing. The accumulator uses the renderer's internal `0.85` temporal decay, persists as splat-space history, decays before each new photon splat, and is normalized in the resolve so static brightness stays stable.

Both caustic producers use the same two-frame checkerboard emission contract. Each frame traces half of the full photon grid selected by `frameIndex & 1`, and the temporal accumulator combines the complementary phases while preserving energy through the per-frame photon-count normalization.

Skinned refractive meshes use a per-frame normal repack before trace work so shadows and caustics bend from the live deformed normals.

The transparent path uses the same renderer state, then runs the AVBOIT sequence before final composition:

```mermaid
flowchart TD
    Transparent["Transparent materials or transparent CSG"]
    Prepare["Prepare AVBOIT resources"]
    Clear["Clear stale AVBOIT targets"]
    Csg["Build transparent CSG intervals when needed"]
    Occupancy["Occupancy material pass"]
    Warp["Depth warp dispatch"]
    Extinction["Extinction material pass"]
    Integration["Integration dispatch"]
    Accumulate["Accumulate material pass"]
    Composite["Composite with deferred output"]

    Transparent --> Prepare --> Clear --> Csg --> Occupancy --> Warp --> Extinction --> Integration --> Accumulate --> Composite
```

## Camera Refraction

Transparent materials with a surface IOR above 1.0001 participate in camera-visible refraction. `RendererSystem::setRefractionEnabled(false)` restores ordinary AVBOIT, and `setRefractionHardwareTracingEnabled(false)` selects the screen-space route without changing device capability reporting. Both settings default to enabled.

The renderer retains one primary refractive instance per pixel. A depth-tested raster pass captures its normal, IOR, absorption tint, and transparent-pass instance identity after opaque visibility and transparent CSG intervals are ready. The primary instance is omitted from AVBOIT occupancy, extinction, and color accumulation; the resolve owns its optical transmission. Other transparent fragments accumulate into foreground or background attachments according to the captured primary depth, so foreground particles and panels keep their camera pixels. Clear glass may have zero `renderCoverage`: coverage is the legacy AVBOIT opacity parameter, not an optical transmission mask.

The resolve has two capability-selected forms:

- hardware: the shared scene TLAS associates the raster entry with an instance, finds the volume exit, and traces the transmitted background. The usual path issues three nearest-hit queries; the bounded loop permits at most seven, including internal reflections and additional ordinary transparent background layers. Absorption uses the traveled distance inside the primary volume with Fresnel transmission at entry and exit, and opaque screen color is reused only after validating visibility against the G-buffer.
- screen: no ray-query work. At most 24 depth-march steps with a straight-through fallback when no usable screen hit is established; without a geometric exit, absorption uses a documented unit-thickness sheet approximation. CSG primaries also use this route because the raw triangle TLAS does not encode boolean-cut exits.

Capture and resolve run at full resolution for sharp glass. The default-format targets add roughly 42 bytes per pixel alongside existing AVBOIT resources. Every resolve thread checks the capture mask first, so pixels without a refractor issue no rays. Resizing replaces the complete target generation; disabling refraction clears captured identity/depth and resolved validity. The current version has no dispersion, rough-transmission sampling, denoising, reflected radiance lobe, or arbitrary nested media stacks; these are deliberate quality limits. See `docs/refraction.md` for the full contract and [Reflections](Reflections) for the reflection radiance the resolve consumes.

## Deformable CSG Editing

Deformable editing keeps preview and commit viability aligned across sequential cuts. Both paths run one deterministic CPU-side rebuild (`impl/ecs_csg/deform_*`), so a previewed shape either commits identically or fails with the same viability reason. There is no separate preview mesher: preview rebuilds into scratch storage, commit rebuilds into scratch with the same pipeline and then copies the result into global storage.

Domain split on `main`:

- `deform_types.h` — shared POD and thresholds. `CsgDeformVertex` (position, normal, tangent, `uv0`, color), `CsgDeformTriangle`, `CsgDeformShape` (shape type, world-to-shape transform, packed `parameter0`), `CsgDeformCutDesc` (shape plus active flag), `CsgDeformBuildOptions` (`distanceEpsilon`, `fillCaps`), `CsgDeformViability` plus `CsgDeformViabilityReason`, and `CsgDeformStats`. One threshold table serves every stage (default distance epsilon `0.00001`, normalize/area/denominator epsilons, `1 << 20` vertex/triangle capacity caps, edge-key and loop constants), plus the canonical edge key that keeps `(a, b)` and `(b, a)` identical for walls and caps.
- `deform_validator` — input gate shared by preview and commit: finite-vertex checks over all attributes, index-topology validation, and option validation. Rejects empty input, non-finite data, bad topology, bad epsilon/options, and oversized meshes before any cutter, wall, or cap work runs.
- `deform_cutter_field` — cutter classification and per-vertex signed distances for plane, box, sphere, and capsule, mirroring the GPU SDF evals, with the shared epsilon snap (`|distance| <= epsilon` reads as zero). Unknown shape types and non-finite cutter state report `InvalidCutter`.
- `deform_wall_builder` — seam-safe, attribute-aware wall handling. Splits triangles at the zero crossing through the shared edge cache (source vertices are never welded), interpolates position, normal, tangent, UV, and color for new edge vertices, and emits the kept side (`distance >= 0` after the snap).
- `deform_cap_builder` — cut-boundary cap fill. Collects boundary edges from the wall output, links them into deterministic loops, validates loop closure and uniqueness, derives the cap normal, enforces the single cap-orientation rule, and emits a deterministic fan. Unclosable or degenerate loops report `CapLoopFailed`.
- `deform_pipeline` — sequential-cut orchestration (`CsgDeformPipeline::RebuildSequentialCuts`). Copies the input into the output buffers, then applies each active cut in order as one wall rebuild plus one cap fill (when `fillCaps` is set). Enforces capacity caps and non-empty-kept-geometry after every cut, re-checks output finiteness, and publishes viability plus stats.
- `deform_edit` — stable facade preserving the existing include path: `CheckCsgDeformCutsViability`, `PreviewCsgDeformCuts` (scratch out-buffers), and `CommitCsgDeformCuts` (same scratch rebuild, then copy to global out-buffers).

Cutter shapes pack the same fields as the shader cutters (`parameter0`: plane xyz normal plus w distance; box xyz half extents; sphere x radius; capsule x radius plus y half height).

Viability reasons: `Ok`, `EmptyInput`, `NonFiniteInput`, `InvalidTopology`, `InvalidCutter`, `CapLoopFailed`, `NoKeptGeometry`, `TooLarge`. Stats report input/output vertex and triangle counts plus applied-cut and cap-triangle counts.

```mermaid
flowchart TD
    Facade["Check / Preview / Commit facade"]
    Validate["Validator: finite input, topology, options"]
    Loop["For each active cut in order"]
    Wall["Wall builder: epsilon snap, edge-cache split, kept side"]
    Cap["Cap builder: boundary loops, orientation check, fan fill"]
    Publish["Publish viability and stats"]

    Facade --> Validate --> Loop --> Wall --> Cap --> Loop
    Cap --> Publish
```
