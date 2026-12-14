# Asset types

An asset's type tells the cooker how to check it. It also tells the engine how to read it. In a `.nwb` file, `mesh plane;` declares a mesh named `plane`.

## Pick a type

| Type | What it describes |
| --- | --- |
| `project` | The first scene to load. |
| `scene` | The systems and entities in a scene, plus any named resources. |
| `entity` | A set of components for one object, such as a transform and a model. |
| `mesh` | The points, surface data, and triangles of a shape. |
| `model` | A group of named meshes and skeletons. |
| `skeleton` | The joints, their parents, and their starting poses. |
| `skin` | How much each joint moves each vertex of a mesh. |
| `material` | The surface, lighting rules, and values the renderer uses. |
| `texture` | An image, six cube faces, or a stack of image slices. A matching `.tex` file holds the data. |
| `sampler` | How the GPU reads a texture between pixels and near its edges. |
| `csg_shape` | A shape that cuts into another object. Built-in choices include a plane, box, sphere, and capsule. |
| `font` and `font_atlas` | Letter sizes, spacing, and the images used to draw text. |
| `ui_skin` | How controls such as buttons and lists look. |

Physics uses `physics_material` for friction and bounce. A `collision_layer_matrix` sets which groups can collide. Shapes can use `convex_hull`, `compound_hull`, `collision_mesh`, or `heightfield`. See [Physics and simulation](Physics-and-Simulation).

## Link two assets

The [Testbed project](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/project.nwb) points to a scene with a virtual path.

```text
project asset;

asset.start_scene = "project/scenes/main";
```

Use `project/` for game assets and `engine/` for shared engine assets. Leave off the `.nwb` extension. If a file groups several objects in an `asset_bunch`, use the name of the object you need. See [Asset flow](Asset-Flow) for an example.

Shader programs use [ADHD source files](Shader-and-Material-System). Material fields such as `asset.surface` name those files with the `.adhd` extension.

## Find a working example

- [Testbed entities and materials](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets)
- [Shared engine assets and system settings](https://github.com/limztudio/NWBLot/tree/main/impl/assets)
- [Mesh and model fields](Mesh-Model-and-Skinning)
