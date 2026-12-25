# Asset types

An asset's type tells the cooker how to check it. It also tells the engine how to read it. In a `.nwb` file, `mesh plane;` declares a mesh named `plane`.

## Pick a type

| Type | What it describes |
| --- | --- |
| `project` | The first scene to load and the window and graphics settings. |
| `scene` | The subsystems and startup entities in a scene. |
| `entity` | A set of components for one object, such as a transform and a model. |
| `prefab` | A reusable set of component assets for spawning an entity, such as a physics prop. |
| `mesh` | The points, surface data, and triangles of a shape. |
| `model` | A group of named meshes and skeletons. |
| `skeleton` | The joints, their parents, and their starting poses. |
| `skin` | How much each joint moves each vertex of a mesh. |
| `material` | The surface, lighting rules, and values the renderer uses. |
| `texture` | An image, six cube faces, or a stack of image slices. A matching `.tex` file holds the data. |
| `sampler` | How the GPU reads a texture between pixels and near its edges. |
| `audio_clip` | A sound clip paired with a WAV, FLAC, Ogg Vorbis, or Ogg Opus source file. |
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

Shader programs use [ADHD source files](Shader-and-Material-System). Material fields such as `asset.surface` select shader-root declarations by attribute nickname. For example, `"default"` selects `[surface("default")]` in Testbed.

## Choose the right kind of reference

Look at the field that will receive the value. It tells you whether to use a local variable, a string path or a local object name.

| Example | How to read it |
| --- | --- |
| `asset.components = [transform, model, renderer];` | The entity refers to component variables declared in the same document. |
| `model.asset = "project/characters/female/model";` | The component requests a model from the project. |
| `"mesh": plane` | An object in a static model binds a mesh variable in the same file. |
| `"skeleton": "rig"` | A skinned object selects a skeleton object named `rig` in the same model. That object in turn names the skeleton asset. |

The [character entity](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/entities/female.nwb) uses the first two forms. The [ground](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/meshes/ground_plane.nwb) uses the third. A [CSG cutter](CSG-and-Transparency) selects a registered shape by nickname.

## Check a model before cooking

A model must have at least one object. Keep object names unique across its lists.

- A `static_meshes` entry needs a mesh. It can also specify a material and transform. To attach a rigid part to a bone, set `parent_object` to a local skeleton object and `parent_joint` to a joint on that skeleton.
- A `skinned_meshes` entry needs a skin and a local skeleton object. The skin already identifies the mesh. An extra `mesh` field on the skinned object fails validation.
- A transform uses three rows of four finite numbers. The last column holds translation. Omit the field for the identity transform. A 4 × 4 matrix fails the source check.

See the [model field guide](https://github.com/limztudio/NWBLot/blob/main/impl/assets_model/README.md) and [FBX import](FBX-to-NWB-Conversion).

## Keep related files together

| Asset | Related data |
| --- | --- |
| Texture | `brick.nwb` describes the image. `brick.tex` holds the encoded mip levels. See [Texture conversion](Texture-Conversion). |
| Sampler | A separate asset sets filtering and edge behavior. For example, [linear wrap](https://github.com/limztudio/NWBLot/blob/main/impl/assets/samplers/linear_wrap.nwb) interpolates samples and repeats the image outside its edges. |
| Audio clip | One same-stem audio file supplies the samples. See the [audio guide](https://github.com/limztudio/NWBLot/blob/main/docs/audio.md). |
| Font and font atlas | A document can publish a face and its atlas. Both use the sibling `.font` file. [Latin text](https://github.com/limztudio/NWBLot/blob/main/impl/assets/ui/fonts/default/latin.nwb) uses `engine/ui/fonts/default/latin/face` and `engine/ui/fonts/default/latin/atlas`. |
| UI skin | A skin references a texture and names regions such as `button.hover`. The [widget contract](https://github.com/limztudio/NWBLot/blob/main/impl/assets_ui_skin/README.md) lists the regions the built-in controls need. |

## Find a working example

- [Testbed entities and materials](https://github.com/limztudio/NWBLot/tree/main/CoolStuff/Testbed/assets)
- [Shared engine assets and system settings](https://github.com/limztudio/NWBLot/tree/main/impl/assets)
- [Mesh and model fields](Mesh-Model-and-Skinning)
