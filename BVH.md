# Bounding volume hierarchy (BVH)

A BVH is a tree of boxes. A box contains everything below it in the tree. If a ray misses that box, it misses every triangle inside. This saves the most work when a small part of the scene lies along the ray.

NWBLot builds its own trees for software [ray tracing](Ray-Tracing). The searches run in GPU shaders. The device manages the internal layout of hardware acceleration structures. The node fields below describe the engine's software trees.

[Mesh tree](#build-the-mesh-tree) · [Scene tree](#build-the-scene-tree) · [Ray search](#follow-a-ray-down-the-tree) · [Refits](#reuse-refit-or-rebuild) · [Wrong hits](#inspect-a-bad-hit)

## Two trees, two spaces

| Tree | What a leaf points to | Where the boxes live | Who builds it |
| --- | --- | --- | --- |
| Scene | One instance | World space | CPU scene builder, with GPU updates when needed |
| Mesh | One triangle | Local space of the mesh | GPU compute shaders |

Imagine two copies of the same chair and one floor. The scene tree has three leaves and two internal nodes. The chairs can share one mesh tree. If the ray crosses only the left chair's box, the shader converts the ray to that chair's local space. It tests its mesh without moving a single vertex. Sliding the chair across the room changes the scene box. Bending its legs can also change the mesh boxes.

Here is one possible tree for that room. The two chair leaves point to the same triangle data through different transforms.

```text
Scene root
├── Both chairs
│   ├── Left chair   → chair mesh tree
│   └── Right chair  → chair mesh tree
└── Floor            → floor mesh tree
```

## Build the mesh tree

The [software builder](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/raytracing_software_bvh.adhd) uses these steps for a full build.

1. [Make a key](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/bvh_morton_cs.adhd) for each triangle. Find its center by averaging its three positions. Map that center into the mesh bounds. A Morton code mixes bits from the three coordinates so nearby centers often sort together. Keep the original triangle number with the key.
2. [Sort the pairs](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/bvh_bitonic_sort_cs.adhd) with a bitonic sort. The sort uses a power of two with at least 256 slots. For 300 triangles it uses 512 slots. The extra slots do not add geometry.
3. [Connect the nodes](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/bvh_topology_cs.adhd). Shared leading bits group sorted keys. When two keys match, the shader uses the sorted positions to tell them apart. A single triangle needs no internal node.
4. [Fit the boxes](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/bvh_fit_cs.adhd). Each leaf takes the minimum and maximum of its three vertices on each axis. The first child to reach a parent stops there. The second combines both boxes and continues up the tree. A visit counter tracks which child got there first.

A full binary tree with `N` leaves has `2 × N − 1` nodes. The example with 300 triangles has 599 nodes. The mesh builder puts the internal nodes first and the leaves after them. The sort capacity, node count and triangle count are three different numbers.

## Build the scene tree

The [scene builder](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/scene_bvh.adhd) starts with a world box and a center for each instance. It groups the centers into bins along each axis. It tries dividing the bins into two groups. This is a **surface area heuristic**. It estimates the work for each split from the area of each group's box and the number of triangles inside it.

A tight box around a very detailed object can save many tests. A split with the same number of objects on each side may leave large boxes that overlap. A ray through that overlap has to visit both sides.

The [packing step](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/scene_bvh_build.adhd) checks child indices before upload. When a mesh changes on the GPU, the [scene refit shader](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/scene_refit_cs.adhd) can read the mesh root, transform its bounds and carry the new box up the scene tree.

## Follow a ray down the tree

1. Start at the root. Test the ray against the box on each axis. The ranges where the ray is inside all three axes must overlap the allowed ray distance.
2. If the ray crosses both child boxes, visit the nearer one first. Save the farther one on a small stack.
3. At a scene leaf, use the instance's world-to-object transform. Translation applies to the origin. Only the linear part applies to the direction. Keeping the transformed direction's length preserves the ray parameter through scale.
4. Walk the mesh tree. A box hit only identifies a possible triangle. Test the triangle itself.
5. For a closest hit, shorten the remaining search to the best distance so far. If a triangle is at 2 m, a saved box starting at 5 m can be skipped. A simple opaque visibility test can finish at the first blocker. [Glass](Refraction) and [cuts](CSG-and-Transparency) need more checks.

See the [ray iterator](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/ray_iterator.adhd), [intersection tests](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/ray_intersect.adhd) and a [working example in GI](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/gi/gi_sw_trace.adhd).

## Reuse, refit or rebuild

**Reuse** keeps a valid result. For example, a static scene can skip a fresh upload when the stored identity, instance count and buffers still match. The [upload policy](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/scene_bvh_upload_policy.adhd) records the new identity after acceptance.

**Refit** keeps the connections and updates the boxes. This works well for small movements. Over time the boxes can overlap more and make the search slower. A **rebuild** groups the triangles again. It also resets the refit count.

The hardware mesh BLAS and the software mesh tree share a [limit for runtime meshes](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/push_constants.adhd). The first build must create the structure. On later changes, an eligible mesh can use this many consecutive refits before the next rebuild.

| Triangles per mesh | Maximum consecutive refits |
| --- | --- |
| 1 to 7 | 8 |
| 8 to 63 | 16 |
| 64 to 511 | 32 |
| 512 or more | 64 |

These counts measure updates to that mesh. An unchanged frame uses none of the budget. The hardware scene TLAS has its own [update rules](Ray-Tracing#build-a-scene-for-hardware-queries).

## Inspect a bad hit

- **One large mesh is missing.** Search for `mesh exceeds software BVH primitive cap`. The [build check](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/raytrace/raytracing_build_policy.adhd) allows up to 262,144 triangles per software mesh. Inspect the triangle count of each submitted mesh.
- **A hit follows an old pose.** Check the order of skinning, mesh fit, scene refit and the pass reading the result. Check which transform the frame used.
- **A child index looks huge.** In [`NwbBvhNode`](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/constants.adhd) the high bit of `leftChild` marks a leaf. In a scene node, bits 31 and 30 of `rightChild` mark transparent and opaque occluder subtrees, respectively. Use `s_BvhChildIndexMask` (`0x3fffffff`) to read the right child index.
- **A walk stops early.** Inspect the iterator's `overflow` flag. Exhausting the stack ends that walk. Check the caller's failure handling before treating the result as a clear line of sight.

Use [the software ray tracing tests](Build-and-Verification#test-software-ray-tracing) to exercise the tree with glass, cuts and moving objects.
