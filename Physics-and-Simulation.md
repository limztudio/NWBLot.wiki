# Physics and simulation

`PhysicsSystem` connects the [ECS world](Runtime-and-ECS) to `PhysicsWorld`, which calculates motion and collisions. A visible model and a collision shape serve different purposes. For example, a ball can use a detailed mesh for drawing and a sphere for collisions.

[Body setup](#set-up-a-body) · [Timing](#how-time-works) · [Collisions](#follow-a-collision) · [Checks](#inspect-and-test)

## Set up a body

1. Give the entity a `TransformComponent` for its starting position and rotation.
2. Add a `RigidBodyComponent`. Choose a static body for a floor, a dynamic body for a falling ball or a kinematic body for a moving platform that the project controls.
3. Add a `ColliderComponent`. Choose a shape and set its size. Check the collision layers if two bodies pass through each other.
4. To link two bodies, add a `JointComponent` and identify both ends. A hinge lets a door rotate around one axis.

Use `PhysicsWorldConfigComponent` to set gravity, the length of each simulation step and how many steps the engine can run in one frame.

### Example of a falling ball

This ADHD example assumes the world already has a physics system. It creates the collision body. Add a model and renderer separately if the ball should be visible.

```text
Entity ball = world.createEntity();
mut TransformComponent transform = ball.addComponent<TransformComponent>();
transform.position = f32x4(0.0f, 3.0f, 0.0f, 0.0f);

mut RigidBodyComponent body = ball.addComponent<RigidBodyComponent>();
body.type = BodyType::Dynamic;

mut ColliderComponent collider = ball.addComponent<ColliderComponent>();
collider.primaryShape.shapeType = ShapeType::Sphere;
collider.primaryShape.radius = 0.5f;
collider.primaryShape.enableContactEvents = true;
```

For a box, set `halfExtents` to half the full size on each axis. Add `extraShapes` when one body needs several colliders. Density affects mass. Friction affects sliding. Restitution affects bounce. To detect entry without blocking movement, use a sensor.

The [Testbed spawning code](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/subsystems/testbed_physics_spawning.adhd) sets the `dirty` flags when it configures bodies and shapes. Mark edited components dirty so the next sync can apply the changes. Let the system fill in runtime body and shape IDs.

## How time works

The simulation advances in fixed steps. A frame can run several steps or none. For example, with a step of 1/60 of a second, two frames of 1/120 of a second each add up to one step.

The ECS physics system updates controllers before advancing the physics world for each fixed step. Each world step updates motion and resolves contacts and joints. The system can send events for contacts, sensors and broken joints. Turn on transform interpolation to smooth the visible motion between steps.

| Setting | Component default | Meaning |
| --- | --- | --- |
| `fixedDeltaTime` | 1/60 second | Duration of one simulation step. |
| `subStepCount` | 4 | How many smaller intervals the solver uses within a step. |
| `maxSubStepsPerFrame` | 4 | Limit on whole fixed steps in one update. |
| `interpolateTransforms` | Off | Blend between saved poses for display. |

The system caps incoming time at `fixedDeltaTime × maxSubStepsPerFrame`. With these defaults, a long pause cannot produce more than four catch-up steps in one update. The fraction left after whole steps sets the interpolation weight. While paused, `requestSingleStep()` runs one fixed step and resets the accumulated time.

## Follow a collision

1. The physics system reads changed bodies, shapes, joint settings and kinematic targets from the ECS. For a moving platform, set `driveKinematicFromTransform` if the project supplies its target pose.
2. The broad phase finds pairs whose bounds can overlap. Layer masks and shape filters can exclude a pair. The narrow phase checks the shapes and finds contact points.
3. The solver applies contact and joint constraints. Continuous collision checks help catch fast objects crossing a surface in one step. Check `enableContinuous` and the body's `isBullet` setting when a small fast object passes through a thin wall.
4. The system updates poses and gathers events. Use `ecsContactBeginEvents()` or `ecsSensorBeginEvents()` for results tied to entity IDs. Copy values that you need after the next update.

### Receive events in another system

Enable the relevant collider flag, such as `enableContactEvents`, `enableHitEvents` or `enableSensorEvents`. For [ECS messages](Runtime-and-ECS), also enable `publishEventsToMessageBus` on the world config. Body motion, continuing contacts and sensor stays additionally require `publishContinuousEventsToMessageBus`. These flags are off by default. A message posted during a tick becomes visible when the world drains the pending message queue at the start of the next tick. See [event publication](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/system_events.adhd).

### Ask about a shape

Use `PhysicsSystem.rayCastAny` for a yes or no check, `rayCastClosest` for a pick and `rayCastAll` for all hits. Use `shapeCastClosest` when the moving object has width. `closestPoint` takes a maximum distance and a choice about sensors. Check the hit and the returned entity ID before using it. These queries use collision geometry. A detailed visible model can have a much simpler collider.

## Check which processor did the work

`PhysicsBackendMode` lets you choose `CpuOnly`, `GpuPreferred` or `Auto`. A GPU preference leaves room for CPU work. Read `PhysicsSystem.lastStepStats()` to see what ran.

| Field in `WorldStepStats` | What it tells you |
| --- | --- |
| `backendUsed` | The reported mode for the step. Values are `None`, `Cpu` and `Gpu`. |
| `cpuSolvedBodyCount` and `gpuSolvedBodyCount` | How many bodies each processor solved. |
| `awakeBodyCount` and `contactCount` | How many bodies are awake and how many contacts exist. |

The [GPU dispatcher](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/simulation/gpu/dispatcher_state.adhd) first needs an eligible world. For example, deterministic mode, global continuous collision detection and double-precision positions rule out the GPU world step. A custom filter or a pre-solve or post-solve callback can also rule out keeping the simulation on the GPU.

With no awake bodies, the dispatcher skips GPU stepping. `GpuPreferred` can use the GPU below the usual threshold. `Auto` normally checks the awake count against `gpuDispatchThreshold`, which defaults to 32. It can also reuse live GPU data to avoid reading changed bodies back to the CPU. Check these conditions separately from the [rendering device's ray tracing support](Graphics-Device-Selection).

For bodies kept on the GPU, `GpuRenderTransformExportComponent` lets the renderer use the simulated transforms directly. Testbed selects the [physics subsystem](https://github.com/limztudio/NWBLot/blob/main/impl/subsystems/physics.adhd), which supplies this integration. `SoftBodyMeshSystem` updates the mesh of a flexible object, such as cloth, before drawing.

### Check the link to rendering

An object with a correct collider but a stale image may have a missing render connection. Check the [export target](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/subsystem_components.adhd), `subTargetIndex` and local scale. The physics subsystem connects the physics system to the renderer with `setInstanceTransformPatchContributor`. The [GPU graph](GPU-Task-Graph) must apply those transforms before visibility checks and drawing. For cloth, check the particle provider and the [soft body mesh pass](Mesh-Model-and-Skinning).

## Step a vehicle controller

With the standalone API, call `VehicleController.step(world, input, dt)` once before advancing the world by the same `dt`. The controller casts the wheels, solves suspension loads together and accumulates forces and torques for the world step to integrate. With ECS-owned vehicles, `PhysicsSystem` performs that sequence. See the [controller integration](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/simulation/vehicle_integration.adhd) and [ECS subsystem bridges](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/subsystem_bridges.adhd).

## Assets and snapshots

Use [physics assets](https://github.com/limztudio/NWBLot/tree/main/impl/assets_physics) for shared materials, layer rules, convex hulls, collision meshes and heightfields. The simulation also has systems for characters, vehicles, articulated bodies, ragdolls, soft bodies, fluids and fracture.

For a repeatable test, call `captureWorldSnapshot(bytes)`, advance a known number of fixed steps, then call `restoreWorldSnapshot(bytes)` and replay the same inputs. Check both return values. A world snapshot synchronizes resident GPU state back to the world and includes subsystem data. `captureQuerySnapshot()` copies the current CPU-side geometry and query state without initiating a GPU readback. Keep this operation outside timed rendering runs. See the [physics API](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/system.adhd) and [restore code](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/system_snapshot.adhd).

## Inspect and test

Use the [Testbed](Testbed) debug controls to inspect shapes, contacts and joints. Compare the collider with the visible mesh.

For the ball example, add a static floor. Pause and step until the first contact. Check the height, the reported contact and the event delivered to the next tick. Repeat with `CpuOnly` and `GpuPreferred`. Record the actual solved counts for each run. A test with all bodies asleep cannot verify the GPU path.

Read the [component definitions](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/components.adhd), [step logic](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_physics/system_update.adhd) and [simulation modules](https://github.com/limztudio/NWBLot/tree/main/impl/ecs_physics/simulation). The modules also cover vehicles, characters, ragdolls, fluids and snapshots.

For automated checks, use `nwb_physics_tests` for simulation, `nwb_physics_cook_tests` for assets and `nwb_physics_stress_smoke` for a running scene. See [Build and verification](Build-and-Verification).
