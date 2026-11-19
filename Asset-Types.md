# Asset Types

This page is the quick reference for every asset type in NWBLot, what files you author, and what the runtime loads.

All asset payloads and metadata structures are defined in `.adhd` files across `impl/assets_*/` (using `[arena, asset("...")]`, `[arena, subsystem("...")]`, and `[serialize]`). See [ADHD Language](ADHD-Language).

---

## Summary Table

| Asset Type | `.nwb` Declaration | Schema / Implementation | What It Contains |
| --- | --- | --- | --- |
| **Shader** | `compute_shader`, `pixel_shader`, `vertex_shader`, `mesh_shader`, etc. | `impl/assets_shader/types.adhd` | Compiled SPIR-V bytecode and entry-point name (`.slang` source compiled offline). |
| **Material** | `material asset;` | `impl/assets_material/types.adhd`, `cook_types.adhd` | Typed `.bind` parameter bytes, `.surface` & `.bxdf` dispatch IDs, texture/sampler refs, and shader refs. |
| **Texture** | `texture asset;` | `impl/assets_texture/types.adhd`, `global/texture_payload.h` | Linear UASTC 2D, cubemap, or 3D volume mip chain paired with a `.tex` sidecar. |
| **Sampler** | `sampler asset;` | `impl/assets_sampler/types.adhd` | GPU texture filtering, addressing, and anisotropy settings. |
| **Mesh** | `mesh asset;` | `impl/assets_mesh/payload_types.adhd`, `cook_types.adhd` | Positions, normals, tangents, UVs, colors, and prebuilt GPU meshlets. |
| **Skeleton** | `skeleton asset;` | `impl/assets_skeleton/joint_types.adhd` | Joint names, parent hierarchy, and local bind poses. |
| **Skin** | `skin asset;` | `impl/assets_mesh/skin_types.adhd` | Mesh reference, skeleton reference, 4-joint vertex weights, and inverse bind matrices. |
| **Model** | `model asset;` | `impl/assets_model/types.adhd` | Named maps of `skeletons`, `static_meshes`, and `skinned_meshes` that compose a 3D object. |
| **CSG Shape** | `csg_shape asset;` | `impl/assets_csg/shape_id.adhd` | Analytic boolean cutter shape (`plane`, `box`, `sphere`, `capsule`) and shader include paths. |
| **Scene & Subsystems** | `scene asset;` + subsystem types | `impl/assets_scene/component_binary.adhd`, `impl/assets_subsystem/types.adhd`, `impl/assets_physics/physics_subsystem.adhd` | Entities, component asset records, and modular subsystem references (graphics and 3D physics). |
| **Font & Font Atlas** | `font asset;`, `font_atlas asset;` | `impl/assets_font/types.adhd`, `impl/assets_font_atlas/types.adhd` | Baked glyph metrics, kerning, and SDF/coverage atlas textures for UI text. |
| **UI Skin** | `ui_skin asset;` | `impl/assets_ui_skin/types.adhd` | Visual theme and texture references for the custom UI toolkit. |

---

## 1. Shader Assets (`impl/assets_shader`)

A shader `.nwb` file sits next to its `.slang` file and declares a concrete physical shader stage:

- `vertex_shader`
- `hull_shader`
- `domain_shader`
- `geometry_shader`
- `pixel_shader`
- `compute_shader`
- `amplification_shader`
- `mesh_shader`
- `ray_generation_shader`
- `any_hit_shader`
- `closest_hit_shader`
- `miss_shader`
- `intersection_shader`
- `callable_shader`

```nwb
compute_shader asset;

asset.entry_point = "main";
asset.ray_query = 1;
```

- Generic `shader asset;` and `asset.stage` are rejected.
- `entry_point` is required and preserved in the compiled SPIR-V.
- `ray_query` is optional (`0` or `1`, default `0`).
- `optimization_level` is optional (`none`, `default`, `high`, or `maximal`).
- `emit_mesh_compute_shadow` is optional on `mesh_shader` (`0` or `1`, default `1`) and controls whether the cooker also generates the compute-emulation shader.

See [Shader and Material System](Shader-and-Material-System).

---

## 2. Material Assets (`impl/assets_material`)

Materials connect a `.bind` parameter interface, a `.surface` shader hook, and a `.bxdf` lighting model:

```nwb
material asset;

asset.interface = "project/materials/standard_bind";
asset.surface = "project/materials/standard_surface";
asset.bxdf = "project/materials/standard_bxdf";
asset.shader_variant = "default";
asset.transparent = 0;
asset.two_sided = 0;
asset.refractive = 0;
asset.parameters = {
    "surface": {
        "base_color_map": "project/textures/albedo",
        "base_color_sampler": "engine/samplers/linear_repeat",
    },
};
```

- `transparent`, `two_sided`, and `refractive` must always be written explicitly (`0` or `1`).
- A material declares either `surface` (which generates the G-buffer pixel shader, plus AVBOIT occupancy/extinction/accumulate pixel shaders when `transparent = 1`) or explicit `shaders` (allowed only when `transparent = 0` and `refractive = 0`).
- `texture2d` and `sampler` fields live in `material_constant` blocks inside the `.bind` file and are resolved into global bindless heap slots at runtime.

See [Shader and Material System](Shader-and-Material-System).

---

## 3. Texture and Sampler Assets (`impl/assets_texture`, `impl/assets_sampler`)

A texture consists of a `.nwb` file and a same-basename `.tex` file containing linear UASTC 4x4 blocks (created with `tex_conv`):

```nwb
texture asset;
asset.format = "uastc_ldr_4x4";
asset.dimension = "2d";
asset.resolution = [1024, 1024];
asset.alpha_mode = "opaque";
```

- Supported formats: `uastc_ldr_4x4` (`alpha_mode`: `opaque` or `embedded_ldr`) and `uastc_hdr_4x4` (`alpha_mode`: `opaque`, `constant_unorm8`, or `separate_uastc_ldr_4x4`).
- Supported dimensions: `2d`, `cube`, and `volume`.
- The cooker computes the full mip chain layout from `resolution` and checks the exact `.tex` byte size. At runtime, the Vulkan loader uploads ASTC, BC7/BC6H, or uncompressed RGBA8/RGBA16F based on device support.

See [Texture Conversion](Texture-Conversion).

---

## 4. Mesh, Skeleton, Skin, and Model Assets (`impl/assets_mesh`, `impl/assets_skeleton`, `impl/assets_model`)

3D geometry and characters are split into four clean asset types (usually exported from `.fbx` via `fbx-to-nwb`):

- **`mesh`**: Vertex streams (positions, normals, tangents, `uv0`, colors) compiled into GPU meshlets (`MSH8` payload format).
- **`skeleton`**: Joint hierarchy, parent indices, and local bind poses.
- **`skin`**: Binds a `mesh` and a `skeleton` with 4 joint indices/weights per vertex and inverse bind matrices.
- **`model`**: Composes named `skeletons`, `static_meshes`, and `skinned_meshes` (`MDL2` payload format). Static mesh entries name their `mesh` and optional parent attachment. Skinned mesh entries name their `skin` and local `skeleton` object (the `skin` asset supplies the mesh).

See [FBX to NWB Conversion](FBX-to-NWB-Conversion) and [Mesh, Model, and Skinning](Mesh-Model-and-Skinning).

---

## 5. Scene and Subsystem Assets (`impl/assets_scene`, `impl/assets_subsystem`)

Scene assets describe a complete scene along with modular subsystem assets and component records defined in `.adhd`:

- **Component assets** (`impl/assets_scene/component_binary.adhd`): Classes such as `TransformComponentAsset`, `CameraComponentAsset`, and `LightComponentAsset` use `[arena, asset("...")]` and implement `IComponent`. They map authored component data directly to runtime ECS components when loading scene files such as `CoolStuff/Testbed/assets/scenes/main.nwb`.
- **Subsystem assets**: Classes such as `impl/assets_graphics/mesh_subsystem.adhd` and `impl/assets_physics/physics_subsystem.adhd` (`PhysicsSubsystem`) use `[arena, subsystem("...")]` and derive from `Core::Assets::TypedAsset<Decl, Impl::ISubsystem>`. Scenes such as `CoolStuff/Testbed/assets/scenes/main.nwb` reference these modular configurations as independent typed assets.

---

## 6. CSG Shape, Font, and UI Skin Assets

- **CSG Shapes (`impl/assets_csg/shape_id.adhd`)**: Built-in shapes (`engine/csg/plane`, `engine/csg/box`, `engine/csg/sphere`, `engine/csg/capsule`) with deterministic name-hash GPU IDs.
- **Fonts & Font Atlases (`impl/assets_font`, `impl/assets_font_atlas`)**: Built by `font-builder` (`utilities/font_builder/bake_types.adhd`) for crisp UI text rendering.
- **UI Skins (`impl/assets_ui_skin/types.adhd`)**: Built by `ui-skin` (`utilities/ui_skin/`) to style windows, buttons, sliders, combos, and lists in `impl/ecs_ui`.
