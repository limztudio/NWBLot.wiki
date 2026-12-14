# Physics and simulation

`PhysicsSystem` connects the [ECS world](Runtime-and-ECS) to `PhysicsWorld`, which calculates motion and collisions. A visible model and a collision shape serve different purposes. For example, a ball can use a detailed mesh for drawing and a sphere for collisions.

## Set up a body

1. Give the entity a `TransformComponent` for its starting position and rotation.
2. Add a `RigidBodyComponent`. Choose a static body for a floor, a dynamic body for a falling ball or a kinematic body for a moving platform that the project controls.
3. Add a `ColliderComponent`. Choose a shape and set its size. Check the collision layers if two bodies pass through each other.
4. To link two bodies, add a `JointComponent` and identify both ends. A hinge lets a door rotate around one axis.

Use `PhysicsWorldConfigComponent` to set gravity, the length of each simulation step and how many steps the engine can run in one frame.

## How time works

The simulation advances in fixed steps. A frame can run several steps or none. For example, with a step of 1/60 of a second, two frames of 1/120 of a second each add up to one step.

Each step updates motion and resolves contacts and joints. The system can send events for contacts, sensors and broken joints. Turn on transform interpolation to smooth the visible motion between steps.

## Check which processor did the work

`PhysicsBackendMode` lets you choose `CpuOnly`, `GpuPreferred` or `Auto`. A GPU preference leaves room for CPU work. Read `PhysicsSystem.lastStepStats()` to see what ran.

| Field in `WorldStepStats` | What it tells you |
| --- | --- |
| `backendUsed` | The reported mode for the step. Values are `None`, `Cpu` and `Gpu`. |
| `cpuSolvedBodyCount` and `gpuSolvedBodyCount` | How many bodies each processor solved. |
| `awakeBodyCount` and `contactCount` | How many bodies are awake and how many contacts exist. |

For bodies kept on the GPU, `GpuRenderTransformExportComponent` lets the renderer use the simulated transforms directly. Testbed registers the physics system with the renderer for this purpose. `SoftBodyMeshSystem` updates the mesh of a flexible object, such as cloth, before drawing.

## Inspect and test

Use the [Testbed](Testbed) debug controls to inspect shapes, contacts and joints. Compare the collider with the visible mesh.

Read the [component definitions](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/components.adhd), [step logic](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/system_update.adhd) and [simulation modules](https://github.com/limztudio/NWBLot/tree/main/impl/ecs_physics/simulation). The modules also cover vehicles, characters, ragdolls, fluids and snapshots.

For automated checks, use `nwb_physics_tests` for simulation, `nwb_physics_cook_tests` for assets and `nwb_physics_stress_smoke` for a running scene. See [Build and verification](Build-and-Verification).
