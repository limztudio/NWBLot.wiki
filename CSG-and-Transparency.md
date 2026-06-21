# CSG and Transparency

NWBLot integrates CSG and transparent rendering into the material-driven renderer. CSG receivers and cutters are ECS components; shape definitions and shader modules are cooked assets; transparent rendering uses AVBOIT-style passes that share the same scene lighting and material infrastructure as opaque rendering.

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

Each cooked shape can provide:

- shape name
- shader module include
- shape type id
- parameter byte layout
- default parameter bytes
- optional CPU bounds callback

Generated CSG include files allow renderer shaders to evaluate the active registered shape set consistently.

## CSG Frame State

Renderer prepare builds CSG frame state when CSG candidates exist in the world. Frame state separates:

- opaque static work
- opaque skinned work
- transparent static work
- transparent skinned work
- receiver/cutter groups
- affected work region

If no CSG candidates exist, renderer work uses an empty CSG frame state and skips interval work.

## Opaque CSG Flow

Opaque CSG work during renderer command recording:

1. gather regular, CSG, and receiver-surface draw partitions
2. clear deferred targets and CSG interval targets for the affected region
3. upload CSG frame buffers
4. upload interval sample state
5. dispatch interval peel
6. render receiver surface
7. build receiver spans
8. combine intervals
9. render CSG draw items
10. render interval caps

This lets the material pass and CSG system cooperate without moving CSG into a separate renderer unrelated to material state.

## CSG Receiver Surface

Receiver surface rendering is separate from regular opaque material draws. It exists so interval computation can know where receiver surfaces are in screen space and where cutter intervals should affect the final image.

## CSG Caps

Cap rendering fills surfaces exposed by CSG operations. Cap behavior must stay attribute-aware and consistent with receiver material/shading expectations.

## Transparent Rendering

Transparent materials use the AVBOIT path. Material assets still drive transparent rendering; transparent rendering is not a separate untyped shader path.

AVBOIT resources include:

- low-resolution raster/coverage targets
- depth warp targets
- extinction accumulation
- integration/transmittance targets
- transparent accumulation
- target binding sets
- final integration with deferred targets

## Transparent Frame Flow

Transparent renderer flow:

1. prepare AVBOIT pass resources if transparent renderers exist
2. clear AVBOIT targets when transparent data exists or stale targets need clearing
3. build transparent CSG intervals when CSG participates in transparent work
4. render transparent material passes
5. dispatch depth warp
6. dispatch integration
7. combine transparent result with deferred/composite output

Transparent rendering shares scene camera, light, material, and CSG state with the opaque path.

## Regression Coverage

Smoke coverage includes:

- transparent multi-object rendering
- transparent CSG early/mid/late captures
- visible CSG capture
- compute-emulated CSG capture
- skinned CSG visible captures
- skinned sphere CSG captures
- skinned transparent sphere CSG captures

These tests check both rendering output and log constraints such as rejecting unexpected `[ERROR]` messages and shader resolution failures.

## Editing Invariant

Deformable editing and CSG changes must keep preview and commit viability aligned across sequential cuts. CPU-side rebuild or remesh behavior should be deterministic, and wall/cap handling must preserve attributes needed by rendering.
