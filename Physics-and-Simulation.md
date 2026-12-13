# Physics and Simulation

NWBLot provides a 3D rigid-body, continuous-collision, joint, and multi-subsystem physics engine with CPU multi-threaded execution and optional Vulkan compute GPU acceleration.

Core simulation types and algorithms live in `impl/ecs_physics/simulation/` (`nwb_physics`, `nwb_physics_gpu`), ECS integration and debug rendering live in `impl/ecs_physics/` (`nwb_ecs_physics_components`, `nwb_ecs_physics`), runtime soft-body mesh rendering lives in `impl/ecs_mesh/soft_body/` (`nwb_ecs_mesh_soft_body`), physics assets and component serializers live in `impl/assets_physics/` (`nwb_assets_physics`), and GPU compute shaders live alongside the dispatcher in `impl/ecs_physics/simulation/gpu/`.

---

## Core Simulation Architecture (`impl/ecs_physics/simulation/`)

The entry point is `PhysicsWorld` (`impl/ecs_physics/simulation/world.adhd`), configured by `WorldDef` (`impl/ecs_physics/simulation/types.adhd`).

### Bodies, Shapes, and Joints

- **Body types** (`BodyType`): `Static`, `Kinematic`, and `Dynamic`. Bodies use handle pairs (`BodyId`, `ShapeId`, `JointId`) and per-body configuration (`BodyDef`: transform, velocities, damping, gravity scale, sleep thresholds, motion locks, bullet CCD, and gyroscopic torque).
- **Shape types** (`ShapeType`): `Sphere`, `Capsule`, `Hull`, `Mesh`, `Cylinder`, `Cone`, `TaperedCapsule`, `Heightfield`, `Plane`, and `Segment` (`impl/ecs_physics/simulation/shapes.adhd`, `hull.adhd`, `heightfield.adhd`), with per-shape material (`SurfaceMaterial` friction/restitution/combine mode), collision `Filter` (`categoryBits`, `maskBits`, `groupIndex`), sensor mode, and event flags (`ShapeDef`).
- **Joints** (`JointType`, `impl/ecs_physics/simulation/joint.adhd`): `Distance`, `Spherical`, `Revolute`, `Prismatic`, `Fixed`, `Motor`, `Wheel`, `SixDof`, `Gear`, `Pulley`, `RackAndPinion`, `Path`, and `Rope`. Constraints support limits, motors, springs, twist limits, projection, and breakable force/torque thresholds.

### Solver, Continuous Collision, and Spatial Queries

- **Broad phase and trees**: `broad_phase.adhd` and `dynamic_tree.adhd` maintain active/static spatial trees; large mesh shapes use internal BVH structures.
- **Narrow phase and manifolds**: `distance.adhd`, `manifold.adhd`, and `manifold_hull.adhd` compute signed distances and up to `s_MaxManifoldPoints = 4` contact points per manifold.
- **Island splitting and graph-colored solver**: `island.adhd`, `solver_set.adhd`, `constraint_graph.adhd`, `contact_solver.adhd`, and `solver.adhd` partition awake bodies into active/sleeping solver sets and graph-colored islands (`s_GraphColorCount` / `s_ShaderPhysicsGraphColorCount = 24`) executed in parallel across `Core::Task` workers.
- **Spatial queries and explosions**: `PhysicsWorld` provides `rayCastClosest`, `rayCastAny`, `rayCastAll`, `rayCastBatch`, `rayCastCollect`, `shapeCastClosest`, `shapeCastAny`, `shapeCastAll`, `shapeCastBatch`, `shapeCastCollect`, `shapeDistance`, `closestPoint`, `overlapAabb`, `overlapPoint`, `overlapShape`, `overlapShapeDetailed`, `overlapShapeCollect`, and radial `explode(ExplosionDef)`.

### Subsystems and Utility Modules

- **Character controller** (`character_controller.adhd`): capsule/shape sweep-and-slide controller (`CharacterController`) with step-up, ground-state tracking (`CharacterGroundState`), slope limits, push impulse interaction, and controller events (`CharacterControllerEvent`).
- **Vehicle simulation** (`vehicle.adhd`): ray/wheel-cast multi-wheel vehicle dynamics (`VehicleController`, `VehicleEngineDef`, `VehicleWheelDef`) with suspension, Pacejka-style tire grip/slip, gear shifting, steering, and `VehicleTelemetryEvent`.
- **Ragdoll** (`ragdoll.adhd`): multi-bone body/joint chains (`RagdollInstance`, `RagdollBoneDef`, `RagdollAutoGenParams`) with skeleton pose auto-generation, drive targets, and self-collision filter pairs.
- **Buoyancy, fluid volumes, and force fields** (`buoyancy.adhd`): `FluidVolume`, `ForceField`, and `PhysicsEnvironment` compute submerged volume/buoyancy forces, splash events (`FluidSplashEvent`), directional/radial/vortex fields, and immersion records.
- **Reduced-coordinate articulation** (`articulation.adhd`): Featherstone/RNEA articulated multi-body solver (`Articulation`, `ArticulationLinkDef`, mimic/tendon/loop constraints) avoiding joint separation at high mass ratios.
- **Soft bodies** (`soft_body.adhd`): extended position-based dynamics (`SoftBody`, `SoftBodyMeshCreateParams`) supporting distance, volume, dihedral bending, backstop, and goal constraints, rigid-body attachments (`SoftBodyAttachment`), body/particle collision impulses, tearing (`SoftBodyTearEvent`), and runtime mesh generation.
- **Fracture and convex decomposition**:
  - `fracture.adhd`: Voronoi/slice convex hull fracturing (`FracturePatternParams`, `FractureResult`) and runtime breakable `FractureBondGraph`.
  - `vhacd.adhd`: Volumetric Hierarchical Approximate Convex Decomposition (`ComputeConvexDecomposition`, `VhacdParams`, `VhacdResult`).
- **Deterministic snapshots** (`snapshot.adhd`): binary serialization and FNV-1a hashing of world and subsystem state (`SnapshotFnv1a64Sink`) used for state rollback, save/restore, and determinism verification.

---

## GPU Acceleration and Compute Shaders (`impl/ecs_physics/simulation/gpu/`)

`PhysicsWorld` supports three backend modes (`PhysicsBackendMode::Auto`, `CpuOnly`, `GpuPreferred`) and reports the executed path per step (`ExecutionBackendUsed::None`, `Cpu`, `Gpu`, `Hybrid`) in `WorldStepStats`:

- **Island-dispatched GPU steps** (`PhysicsGpuDispatcher` in `impl/ecs_physics/simulation/gpu/gpu_dispatcher.adhd`): offloads broadphase/narrowphase (`broadphase_aabb_cs.adhd`, `narrowphase_cs.adhd`) and graph-colored contact/joint solving (`solver_islands_cs.adhd`, `solver_joint_islands_cs.adhd`, `solver_contacts_cs.adhd`, `solver_joints_cs.adhd`, `solver_integrate_velocities_cs.adhd`, `solver_integrate_positions_cs.adhd`, `solver_finalize_bodies_cs.adhd`).
- **LBVH broadphase** (`WorldDef::useGpuLbvhBroadphase`): Morton encoding, radix sort, and hierarchy construction (`lbvh_broadphase_cs.adhd`).
- **GPU-resident rigid bodies and subsystems** (`WorldDef::gpuResidentMode`): steps rigid-body transforms (`gpu_resident_contact_prep_cs.adhd`, `gpu_resident_step_cs.adhd`) and soft-body / environment workloads (`gpu_subsystems_cs.adhd`) directly in device buffers while keeping CPU synchronization on demand (`syncGpuResidentToWorld`).
- **GPU batch spatial queries**: `spatial_query_cs.adhd` accelerates batched ray and shape queries via `dispatchBatchSpatialQueries`.
- **Direct GPU render-transform export**: `export_render_transforms_cs.adhd` writes simulated world transforms straight into renderer instance buffers.

---

## ECS Integration (`impl/ecs_physics/`, `impl/ecs_mesh/soft_body/`)

### PhysicsSystem (`impl/ecs_physics/system.adhd`)

`PhysicsSystem` synchronizes ECS entities with `PhysicsWorld`, executes fixed-timestep simulation (`PhysicsWorldConfigComponent`), supports optional transform interpolation between fixed steps (`tryGetInterpolatedTransform`), publishes physics and subsystem events (contacts, sensors, wakes, joint breaks, character ground changes, vehicle telemetry, fluid splashes, soft-body tears/impacts), and provides named entity lookup and `syncCsgCuts` / `rebuildCsgCollider` integration with `impl/ecs_csg/`.

#### Components

Declared in `impl/ecs_physics/components.adhd` and `impl/ecs_physics/subsystem_components.adhd`:

| Component | Tag | Role |
| :--- | :--- | :--- |
| `PhysicsWorldConfigComponent` | `"physics_world_config"` | World gravity, backend selection, fixed-step cadence, LBVH/resident toggles, interpolation, collision layer matrix reference. |
| `RigidBodyComponent` | `"rigid_body"` | Body type, mass/damping/motion locks, continuous detection, sleep settings, runtime `BodyId`. |
| `ColliderComponent` | `"collider"` | Shape type, dimensions/asset references (`ConvexHullAsset`, `CompoundHullAsset`, `CollisionMeshAsset`, `HeightfieldAsset`, `PhysicsMaterialAsset`), compound extra shapes, sensor/event flags. |
| `JointComponent` | `"joint"` | Joint definition, primary/extra joints connecting entities (`bodyEntityA`/`bodyEntityB` or named tags). |
| `PhysicsParentComponent` | `"physics_parent"` | Parent relationship inside compound/hierarchy setups. |
| `CharacterControllerComponent` | `"character_controller"` | Character controller configuration, layer, and runtime state. |
| `VehicleComponent` | `"vehicle"` | Engine/wheel definitions, steering/throttle/brake inputs, optional wheel entities and skeleton binding. |
| `RagdollComponent` | `"ragdoll"` | Ragdoll bone definitions, target skeleton/entities, drive parameters, runtime `RagdollInstance`. |
| `FluidVolumeComponent` | `"fluid_volume"` | Buoyant fluid volume bounds, density, drag, flow velocity. |
| `ForceFieldComponent` | `"force_field"` | Directional/point/vortex force field volume and strength parameters. |
| `ArticulationComponent` | `"articulation"` | Reduced-coordinate link tree, joint targets, link/skeleton writeback toggles. |
| `SoftBodyComponent` | `"soft_body"` | `SoftBody` particle/constraint simulation, entity attachment names, collision layer. |
| `GpuRenderTransformExportComponent` | `"gpu_render_transform_export"` | Opts a rigid body into direct GPU instance-transform patching (`instanceIndex`, `localScale`, `flags`). |

#### Direct GPU Render-Transform Patching

`PhysicsSystem` implements `Core::Task::IGpuTaskGraphInstanceTransformPatchContributor` (`core/task/gpu/instance_transform_patch_contributor.h`). When registered with `RendererSystem::setInstanceTransformPatchContributor`, `PhysicsSystem` dispatches `ExportRenderTransformsPipeline` (`impl/ecs_physics/simulation/gpu/export_render_transforms_cs.adhd`) via the GPU task graph right before culling/rendering so GPU-resident body transforms update renderer instance matrices without a CPU readback stall.

#### Soft-Body Render Mesh Provider (`impl/ecs_mesh/soft_body/system.adhd`)

`SoftBodyMeshSystem` implements both `Core::Frame::IRenderPass` and `Impl::IRuntimeMeshProvider`. Before rendering, it builds deformed vertex positions, normals, tangents, bounds, and runtime mesh payloads for live `SoftBodyComponent` entities so the renderer draws dynamic cloth and volumetric soft meshes through standard material and shadow/GI pipelines.

#### Debug Visualization (`impl/ecs_physics/debug_draw.adhd`)

`PhysicsDebugDrawOptions` configures wireframes for shapes, AABBs, fat AABBs, broadphase trees, mesh BVHs, islands, contacts, speculative contacts, contact impulses/details, joints and constraint forces, velocities, inertia tensors, COM vs. origin, subsystem overlays (soft-body normals/velocities, vehicle forces, ragdoll target pose), color modes (`State`, `Island`, `Backend`, `Speed`, `Layer`), frustum culling, and projected 3D-to-screen debug labels.

---

## Physics Assets (`impl/assets_physics/`)

`impl/assets_physics/` defines runtime and cooked asset types under virtual `.nwb` paths and scene metadata:

- **Subsystem asset**: `PhysicsSubsystem` (`"physics_subsystem"`, `impl/assets/subsystems/physics.nwb` / `impl/assets_physics/physics_subsystem.adhd`), paired with the 15 GPU physics compute pipelines authored in `impl/ecs_physics/simulation/gpu/`.
- **Standalone data assets**:
  - `PhysicsMaterialAsset` (`"physics_material"`)
  - `CollisionLayerMatrixAsset` (`"collision_layer_matrix"`, up to 32 named collision layers and pair masks)
  - `ConvexHullAsset` (`"convex_hull"`)
  - `CompoundHullAsset` (`"compound_hull"`)
  - `CollisionMeshAsset` (`"collision_mesh"`)
  - `HeightfieldAsset` (`"heightfield"`)
- **Component assets**: `rigid_body_component`, `collider_component`, `joint_component`, `physics_parent_component`, `physics_world_config_component`, `character_controller_component`, `vehicle_component`, `ragdoll_component`, `fluid_volume_component`, `force_field_component`, `articulation_component`, `soft_body_component`, and `gpu_render_transform_export_component`.

---

## Verification

Unit, cooker, and smoke targets verify simulation correctness, determinism, serialization, and GPU parity:

- `nwb_physics_tests`: core shapes, broadphase/narrowphase, solver, CCD, queries, subsystems (character, vehicle, ragdoll, buoyancy, articulation, soft body), fracture, VHACD, snapshots, and `PhysicsSystem` ECS integration.
- `nwb_physics_cook_tests`: physics asset and component metadata cooking and binary codec round-trips.
- `nwb_physics_stress_smoke`: multi-body/joint runtime stress smoke execution.

See also: [Runtime and ECS](Runtime-and-ECS) · [Asset Types](Asset-Types) · [GPU Task Graph](GPU-Task-Graph) · [Testbed](Testbed) · [Build and Verification](Build-and-Verification)
