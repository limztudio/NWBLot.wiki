# Meshes, models, and skinning

A **mesh** holds the triangles that give an object its shape. A **model** groups parts and gives each one a name. **Skinning** moves the vertices of a mesh as its joints move.

## Start with a static shape

The [Testbed ground](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/meshes/ground_plane.nwb) uses four positions and two triangles. Each row in `vertex_refs` picks a position, a normal, a tangent, a texture coordinate, and a color. Each triangle in `indices` points to three of those rows.

The model lists the plane in `static_meshes`. It can also give the plane a material and a transform. If you omit the transform, the part stays in its original position. Write transforms as three rows of four numbers. The last column sets the position.

To attach a rigid part to a moving hand, set `parent_object` to the name of a skeleton in the model. Set `parent_joint` to the name of the hand joint. The part follows that joint without bending.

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

## How the engine draws it

1. The cooker divides the mesh into small groups called meshlets. Each holds up to 96 vertices and 126 triangles.
2. The [model system](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_model/system.adhd) creates scene objects for the named parts.
3. The [skinning system](https://github.com/limztudio/NWBLot/tree/main/impl/ecs_mesh/skinning) uses joint positions and weights to move the vertices. The GPU also computes bounds for the new shape.
4. The renderer can reuse that shape when the pose, mesh data, skinning mode, and output buffer stay the same.

If a part bends incorrectly, check its joint indices and weights. Each set has four slots. Weights must be finite, nonnegative, and add up to 1 within 0.001.

See [Import an FBX model](FBX-to-NWB-Conversion) and the [model field reference](https://github.com/limztudio/NWBLot/blob/main/impl/assets_model/README.md).
