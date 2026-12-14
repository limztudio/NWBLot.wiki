# Runtime and ECS

A project keeps its scene in a `World`. The world uses an entity, component and system model, often called ECS.

| Term | Meaning | Camera example |
| --- | --- | --- |
| Entity | An object with an ID | One camera in the scene |
| Component | Data attached to an entity | A transform gives the camera a position and rotation. |
| System | Code that reads or changes components | The renderer reads the active camera to draw the view. |

## Choose the active camera

A scene can contain several cameras. Testbed stores the ID of the camera to use in an `ActiveCameraComponent`.

This example from [CreateStartupCameraAndLights](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/project_world_interop.adhd) assumes the project already has a `world` and a `cameraPosition`.

```text
Entity activeCameraEntity = world.createEntity();
mut ActiveCameraComponent activeCamera = activeCameraEntity.addComponent<ActiveCameraComponent>();
activeCamera.camera = CreateSceneCameraEntity(world, cameraPosition);
```

The first line creates an entity to hold the selection. The last line creates the camera itself. To switch views, set the selection to the ID of another live camera.

## What happens during a tick?

The project calls `world.tick(delta)` from its update callback. Check the result before you continue. An update can fail if the scheduler cannot accept a task.

1. The world waits for its own pending work. It then makes queued messages available to readers.
2. The world calls each system's `prepare` method in order. Use this step to add or remove entities and components.
3. Systems run `update` according to the data they use. Declare each component type with `readAccess` or `writeAccess`.

Two systems can read the same component at the same time. If either system writes it, registration order decides which runs first. For example, register a system that moves a camera before a system that must read the new position.

Messages posted during an update normally become visible at the next tick. Use a component for state that must persist.

## Where to look

- [World](https://github.com/limztudio/NWBLot/blob/main/core/ecs/world.cpp) owns entities, components and messages.
- [System scheduler](https://github.com/limztudio/NWBLot/blob/main/core/ecs/system.cpp) checks which updates can run together.
- [Scene hierarchy](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_scene/hierarchy.adhd) combines local transforms with parent transforms.
- [CPU task scheduler](CPU-Task-Scheduler) explains how systems share workers.
