# Meshes, models, and skinning

A **mesh** holds the triangles that give an object its shape. A **model** groups parts and gives each one a name. **Skinning** moves the vertices of a mesh as its joints move.

[Static mesh](#start-with-a-static-shape) · [Moving model](#read-a-moving-model) · [Ray tracing](#follow-a-changed-vertex-into-ray-tracing) · [Checks](#diagnose-a-moving-model)

## Start with a static shape

The [Testbed ground](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/meshes/ground_plane.nwb) uses four positions and two triangles. Each row in `vertex_refs` picks a position, a normal, a tangent, a texture coordinate, and a color. Each triangle in `indices` points to three of those rows.

The model lists the plane in `static_meshes`. It can also give the plane a material and a transform. If you omit the transform, the part stays in its original position. Write transforms as three rows of four numbers. The last column sets the position.

To attach a rigid part to a moving hand, set `parent_object` to the name of a skeleton in the model. Set `parent_joint` to the name of the hand joint. The part follows that joint without bending.

### Check the model names and transforms

Each key in `skeletons`, `static_meshes` or `skinned_meshes` gives an object a local name. Use a different name for each object. A model needs at least one object. A reference to a local skeleton must name the skeleton object in this model. A path to its asset will fail that check.

For a rigid attachment, follow the transforms from the model owner to the skeleton object, then to the joint and finally to the attached part. The local transform lets you adjust the grip without changing the joint pose. All matrix values must be finite. The cooker rejects a fourth row.

This 3 × 4 matrix leaves the axes unchanged and moves a part two units along its parent's Y axis.

```text
1  0  0  0
0  1  0  2
0  0  1  0
```

## Read a moving model

The [Testbed character](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/characters/female.nwb) groups its mesh, skeleton, skin, and model in one file. The skeleton lists the joints and their starting poses. The skin links that skeleton to a mesh.

The model uses local names to put the parts together.

```text
model.skeletons = {
    "skeleton": {
        "skeleton": skeleton,
    },
};

model.skinned_meshes = {
    "mesh": {
        "skin": skin,
        "skeleton": "skeleton",
    },
};
```

In `skinned_meshes`, the quoted value `"skeleton"` refers to the local name in `model.skeletons`. The skin already identifies the mesh. Adding a `mesh` field to this entry causes a cook error.

### Follow a pose to the skin

A skeleton stores joint names, parent links and local bind poses. The bind pose is the starting shape. A skin stores the mesh and skeleton references, the inverse bind matrices and the joints and weights that affect each vertex. The inverse bind matrices let the engine measure a joint's change from that starting pose.

At runtime, `ModelSystem.prepare` creates the objects and connects each skinned mesh to its skeleton entity. During update, the model system refreshes object transforms and any rigid attachments. The [renderer hooks](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_model_renderer/model_renderer.adhd) keep the child objects in sync with the owner.

[Skinning input selection](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_mesh/skinning/skin_payload.adhd) checks `SkeletonPoseComponent` first. If it has pose data, the system uses that data. Otherwise, it can use the joint matrices in `SkeletonJointPaletteComponent`. If neither supplies data, the system resets the input to an empty linear blend pose. The [runtime components](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_skeleton/components.adhd) allow linear blend or dual quaternion skinning.

## How the engine draws it

1. The cooker divides the mesh into small groups called meshlets. Each holds up to 96 vertices and 126 triangles.
2. The [model system](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_model/system.adhd) creates scene objects for the named parts.
3. The [skinning system](https://github.com/limztudio/NWBLot/tree/main/impl/ecs_mesh/skinning) uses joint positions and weights to move the vertices. The GPU also computes bounds for the new shape.
4. The renderer can reuse that shape when the pose, mesh data, skinning mode, and output buffer stay the same.

If a part bends incorrectly, check its joint indices and weights. Each set has four slots. Weights must be finite, nonnegative, and add up to 1 within 0.001.

## Inspect the cooked data

The [mesh cooker](https://github.com/limztudio/NWBLot/tree/main/impl/assets_mesh) groups triangles, computes bounds, reorders streams and encodes references. The runtime [validates the payload](https://github.com/limztudio/NWBLot/blob/main/impl/assets_mesh/payload_validation.adhd) before the renderer uses it.

| Record | Layout | Why it matters |
| --- | --- | --- |
| [Mesh attributes](https://github.com/limztudio/NWBLot/blob/main/impl/assets_mesh/asset.adhd) | Positions use three 32-bit floats. UVs use two. Normals, tangents and colors each use four 16-bit floats. | A vertex can share its position with another vertex and still have different texture coordinates or a different normal. |
| [Meshlet bounds](https://github.com/limztudio/NWBLot/blob/main/impl/assets_mesh/meshlet_constants.adhd) | 20 bytes. A bounding sphere takes 16 bytes and a packed cone takes four. | Visibility checks can skip a whole meshlet. |
| [GPU skin influence](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_mesh/skinning/constants.adhd) | 24 bytes, aligned to eight. Four 16-bit joint indices take the first eight bytes. Four 32-bit weights follow. | Each weight must match the joint in the same slot. |
| [Compute-generated vertex](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/mesh/runtime_constants.adhd) | 64 bytes. Position, normal, tangent, UV, color and world position start at bytes 0, 16, 24, 32, 40 and 48. | The compute writer and raster reader must agree on every offset. |

The [upload code](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_mesh/runtime/buffer_upload.adhd) pads raw byte streams to a whole 32-bit word. This lets the shader read the final word safely. Use the logical counts from the mesh to find the last triangle. Padding is storage and adds no triangles.

## Follow a changed vertex into ray tracing

Moving a whole character changes its instance transform. Bending an elbow changes the mesh itself. This distinction tells you which data the renderer needs to update.

1. **Skin the mesh.** The skinning pass writes new positions and updates meshlet bounds. It combines the meshlet results into [local bounds](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_mesh/skinning/local_bounds.adhd) for the deformed object. The [soft body pass](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_mesh/soft_body/system.adhd) uses simulated particles for flexible objects.
2. **Check the submission.** The [skinning state](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_mesh/skinning/submission_state.adhd) clears pending edits only for an accepted submission with the matching edit revision. A rejected submission or another edit leaves work to do. Reuse checks the output buffer, mode, edit revision and exact joint matrix values.
3. **Update the mesh tree.** The [renderer checks](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/mesh/mesh_acceleration_state_policy.adhd) the current geometry revision against the revision used by each accepted build. An unknown revision of zero or a changed revision requires an update for a runtime mesh. The hardware path updates a bottom-level acceleration structure. The software path updates its mesh [BVH](BVH). Each tracks its own accepted state.
4. **Update the scene.** If only the object moved, the mesh tree can stay the same. The scene tree still needs the new instance transform. If vertices moved, the scene also needs the updated mesh bounds. The [optical bounds pass](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/optics/optical_bounds_finalize.adhd) transforms valid local bounds for transparent runtime meshes into world space.
5. **Read the result.** Raster drawing uses the mesh data and visibility bounds. [Ray tracing](Ray-Tracing) needs the corresponding scene and mesh trees. Check that the [GPU graph](GPU-Task-Graph) orders the writes before the readers.

## Diagnose a moving model

- **The part is missing at startup.** Check local names and the skin's mesh reference. Then inspect the child entity's transform, material and visibility in the [ECS world](Runtime-and-ECS).
- **The part follows the wrong joint.** Compare the joint name with the parent skeleton. Check whether a pose is taking priority over a supplied palette.
- **The surface moves but its shadow or reflection stays behind.** Freeze the camera and move one joint. Compare the accepted deformation revision with the mesh tree revision. Repeat on both [ray tracing paths](Ray-Tracing).
- **The object disappears near the edge of the view.** Check the bounds after deformation. For a transparent part, also check the local bounds slot, its validity flag and the instance transform.

The [mesh tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/mesh) check stream and skin data. The [model tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/model) cover the model side.

See [Import an FBX model](FBX-to-NWB-Conversion) and the [model field reference](https://github.com/limztudio/NWBLot/blob/main/impl/assets_model/README.md).
