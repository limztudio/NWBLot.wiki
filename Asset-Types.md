# Asset Types

This page is the quick reference for every asset type in NWBLot, what files you author, and what the runtime loads.

All asset payloads and metadata structures are defined in `.adhd` files across `impl/assets_*/` (using `[asset("...")]`, `[subsystem("...")]`, and `[serialize]`). See [ADHD Language](ADHD-Language).

---

## Summary Table

| Asset Type | `.nwb` Declaration | Schema / Implementation | What It Contains |
| --- | --- | --- | --- |
| **Shader** | Code-owned `.adhd` (`[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`, `[shader("...")]`) | `impl/assets_shader/types.adhd` | Compiled SPIR-V bytecode and entry-point name (lowered via `adhd_shader_bridge` and compiled offline by `nwb::slangc`). |
| **Material** | `material asset;` | `impl/assets_material/types.adhd`, `cook_types.adhd` | Typed `.bind` parameter bytes, `.surface` & `.bxdf` dispatch IDs, texture/sampler refs, and shader refs. |
| **Texture** | `texture asset;` | `impl/assets_texture/types.adhd`, `global/texture_payload.h` | Linear UASTC 2D, cubemap, or 3D volume mip chain paired with a `.tex` sidecar. |
| **Sampler** | `sampler asset;` | `impl/assets_sampler/types.adhd` | GPU texture filtering, addressing, and anisotropy settings. |
| **Mesh** | `mesh asset;` | `impl/assets_mesh/payload_types.adhd`, `cook_types.adhd` | Positions, normals, tangents, UVs, colors, and prebuilt GPU meshlets. |
| **Skeleton** | `skeleton asset;` | `impl/assets_skeleton/joint_types.adhd` | Joint names, parent hierarchy, and local bind poses. |
| **Skin** | `skin asset;` | `impl/assets_mesh/skin_types.adhd` | Mesh reference, skeleton reference, 4-joint vertex weights, and inverse bind matrices. |
| **Model** | `model asset;` | `impl/assets_model/types.adhd` | Named maps of `skeletons`, `static_meshes`, and `skinned_meshes` that compose a 3D object. |
| **CSG Shape** | `csg_shape asset;` | `impl/assets_csg/shape_id.adhd` | Analytic boolean cutter shape (`plane`, `box`, `sphere`, `capsule`), module name, and `.adhd` eval path. |
| **Physics Assets** | `physics_material`, `collision_layer_matrix`, `convex_hull`, `compound_hull`, `collision_mesh`, `heightfield` | `impl/assets_physics/physics_assets.adhd` | Surface material friction/restitution, 32-layer collision matrix, convex/compound hulls, BVH collision meshes, and terrain heightfields. |
| **Scene & Subsystems** | `scene asset;`, `entity asset;`, component & subsystem types | `impl/assets_scene/`, `impl/assets_graphics/`, `impl/assets_physics/`, `impl/assets_subsystem/` | Entities, graphics/scene/physics component assets, and modular subsystem references (`renderer`, `mesh`, `deferred`, `bvh`, `shadow`, `gi`, `reflection`, `csg`, `transparent`, `refractive`, `skinning`, `ui`, `physics`). |
| **Font & Font Atlas** | `font asset;`, `font_atlas asset;` | `impl/assets_font/types.adhd`, `impl/assets_font_atlas/types.adhd` | Baked glyph metrics, kerning, and SDF/coverage atlas textures for UI text. |
| **UI Skin** | `ui_skin asset;` | `impl/assets_ui_skin/types.adhd` | Visual theme and texture references for the custom UI toolkit. |

---

## 1. Shader Assets (`impl/assets_shader`)

Standalone shader `.nwb` metadata files are retired. Code-owned `.adhd` shader files sit alongside their owning modules (`impl/ecs_render/**/gpu/`, `impl/physics/gpu/`, `impl/ecs_mesh/skinning/gpu/`, `impl/ecs_ui/toolkit/gpu/`, `tests/smoke/gpu/`) and declare concrete physical stages using `[gpu_kernel]`, `gpu_for`, `[gpu_pipeline]`, or `[shader("stage")]`:

- `"vertex"` (`VertexShader`)
- `"hull"` (`HullShader`)
- `"domain"` (`DomainShader`)
- `"geometry"` (`GeometryShader`)
- `"fragment"` (`PixelShader`)
- `"compute"` (`ComputeShader`)
- `"amplification"` (`AmplificationShader`)
- `"mesh"` (`MeshShader`)
- `"raygeneration"` (`RayGenerationShader`)
- `"anyhit"` (`AnyHitShader`)
- `"closesthit"` (`ClosestHitShader`)
- `"miss"` (`MissShader`)
- `"intersection"` (`IntersectionShader`)
- `"callable"` (`CallableShader`)

```cpp
[shader("compute"), numthreads(8, 8, 1), shader_opt("maximal"), shader_define("MODE", "0", "1")]
void main([semantic("SV_DispatchThreadID")] in u32x3u tid){
    // ...
}
```

- Generic `shader asset;` `.nwb` files and authored `asset.stage` are rejected.
- The entrypoint name is preserved in the compiled SPIR-V.
- `shader_opt("none"|"default"|"high"|"maximal")`, `shader_define("NAME", "v0", ...)`, and `shader_name("...")` author cook options directly in `.adhd`.
- SPIR-V capabilities (`spvRayQueryKHR`, `spvGroupNonUniform*`), mesh `payload` parameters, and mesh compute-emulation variants (`NWB_MESH_SHADER_EMULATION_COMPUTE`) are deduced automatically.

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
- A material declares either `surface` (which generates the G-buffer pixel shader, assigns `impl/ecs_render/mesh/gpu/shared_ms/mesh`, and generates AVBOIT occupancy/extinction/accumulate pixel shaders when `transparent = 1`) or explicit `shaders` (allowed only when `transparent = 0` and `refractive = 0`).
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

## 5. Scene, Component, and Subsystem Assets (`impl/assets_scene`, `impl/assets_graphics`, `impl/assets_physics`, `impl/assets_subsystem`)

Scene assets describe entities and modular subsystem configurations composed in `.adhd`:

- **Scene Component Assets (`impl/assets_scene/component_binary.adhd`)**: `TransformComponentAsset` (`transform_component`), `LocalTransformComponentAsset` (`local_transform_component`), `SceneParentComponentAsset` (`scene_parent_component`), `CameraComponentAsset` (`camera_component`), `LightComponentAsset` (`light_component`), and `ActiveCameraComponentAsset` (`active_camera_component`).
- **Graphics Component Assets (`impl/assets_graphics/components.adhd`)**: `ModelComponentAsset` (`model_component`), `MeshComponentAsset` (`mesh_component`), `RendererComponentAsset` (`renderer_component`), `MaterialInstanceComponentAsset` (`material_instance_component`), `SkeletonJointPaletteComponentAsset` (`skeleton_joint_palette_component`), `SkeletonPoseComponentAsset` (`skeleton_pose_component`), `SkinnedMeshBindingComponentAsset` (`skinned_mesh_binding_component`), `CsgReceiverComponentAsset` (`csg_receiver_component`), `StaticCsgMeshComponentAsset` (`static_csg_mesh_component`), `SkinnedCsgMeshComponentAsset` (`skinned_csg_mesh_component`), and `CsgCutterComponentAsset` (`csg_cutter_component`).
- **Physics Assets & Component Assets (`impl/assets_physics/`)**: Standalone assets (`physics_material`, `collision_layer_matrix`, `convex_hull`, `compound_hull`, `collision_mesh`, `heightfield`) plus 13 `IComponent` asset types (`rigid_body_component`, `collider_component`, `joint_component`, `physics_parent_component`, `physics_world_config_component`, `character_controller_component`, `vehicle_component`, `ragdoll_component`, `fluid_volume_component`, `force_field_component`, `articulation_component`, `soft_body_component`, `gpu_render_transform_export_component`). See [Physics and Simulation](Physics-and-Simulation).
- **Subsystem Assets**: Classes in `impl/assets_graphics/*_subsystem.adhd`, `impl/assets_mesh/skin_types.adhd` (`SkinningSubsystem`), `impl/assets_ui_skin/types.adhd` (`UiSubsystem`), and `impl/assets_physics/physics_subsystem.adhd` (`PhysicsSubsystem`) use `[subsystem("...")]` and derive from `Core::Assets::TypedAsset<Decl, Impl::ISubsystem>`. Scenes such as `CoolStuff/Testbed/assets/scenes/main.nwb` reference these modular configurations as independent typed assets.

---

## 6. CSG Shape, Font, and UI Skin Assets

- **CSG Shapes (`impl/assets_csg/shape_id.adhd`)**: Built-in shapes (`engine/csg/plane`, `engine/csg/box`, `engine/csg/sphere`, `engine/csg/capsule`) with deterministic name-hash GPU IDs.
- **Fonts & Font Atlases (`impl/assets_font`, `impl/assets_font_atlas`)**: Built by `font-builder` (`utilities/font_builder/bake_types.adhd`) for crisp UI text rendering.
- **UI Skins (`impl/assets_ui_skin/types.adhd`)**: Built by `ui-skin` (`utilities/ui_skin/`) to style windows, buttons, sliders, combos, and lists in `impl/ecs_ui`.
