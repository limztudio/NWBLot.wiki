# Runtime and ECS

A project keeps its scene in a `World`. The world uses an entity, component and system model, often called ECS.

| Term | Meaning | Camera example |
| --- | --- | --- |
| Entity | An object with an ID | One camera in the scene |
| Component | Data attached to an entity | A transform gives the camera a position and rotation. |
| System | Code that reads or changes components | The renderer reads the active camera to draw the view. |

## Choose the active camera

A scene can contain several cameras. Testbed stores the ID of the camera to use in an `ActiveCameraComponent`.

This example from [CreateStartupCameraAndLights](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/subsystems/testbed_runtime_helpers.adhd) assumes the project already has a `world` and a `cameraPosition`.

```text
Entity activeCameraEntity = world.createEntity();
mut ActiveCameraComponent activeCamera = activeCameraEntity.addComponent<ActiveCameraComponent>();
activeCamera.camera = CreateSceneCameraEntity(world, cameraPosition);
```

The first line creates an entity to hold the selection. The last line creates the camera itself. To switch views, set the selection to the ID of another live camera.

### Keep a reference to an entity

An [`EntityID`](https://github.com/limztudio/NWBLot/blob/main/core/ecs/entity_id.h) packs a 22-bit index and a 10-bit generation into one value. The world can reuse an index after destruction. `id.valid()` checks that the index is usable. `world.alive(id)` also checks the generation against that world. Keep IDs local to the world that created them.

For a component that may be missing, use `borrowComponent`. For example, after checking that the selected camera is alive, you can read its position like this in ADHD.

```text
const Optional<mut TransformComponent> pose =
    world.borrowComponent<TransformComponent>(activeCamera.camera);
if(pose.has_value()){
    const f32x4 selectedPosition = pose.value().position;
}
```

[Component pools](https://github.com/limztudio/NWBLot/blob/main/core/ecs/component.h) store each type in a dense array. Removing a component can move the last element into the gap. Adding one can grow the array. Keep the ID and borrow again after a change to storage. Destroying an entity removes its components.

## What happens during a tick?

The loader calls `world.tick(delta)` after subsystem updates unless a subsystem skips the tick or the frame is quitting. Check the result when driving a world directly. The tick reports scheduler admission failures and failed system updates.

1. The world waits for its own pending work. It then makes queued messages available to readers.
2. The world calls each system's `prepare` method in order. Use this step to add or remove entities and components.
3. Systems run `update` according to the data they use. Declare each component type with `readAccess` or `writeAccess`.

Two systems can read the same component at the same time. If either system writes it, registration order decides which runs first. For example, register a system that moves a camera before a system that must read the new position.

Messages posted during an update normally become visible at the next tick. Use a component for state that must persist.

### Decide which updates can overlap

The scheduler checks component types. Even if two systems intend to edit different cameras, they both write `TransformComponent`. Their updates run in order. To split a single large update, use `parallel_for` with `View::eachRange` and let each iteration write only its own items. Finish the loop before changing the set of entities in the view.

| System in registration order | Access | Result |
| --- | --- | --- |
| Move cameras | Write transforms | Runs first among the transform users. |
| Build the view | Read transforms and cameras | Waits for movement. |
| Collect light positions | Read transforms and lights | Also waits for movement. Can overlap the view reader. |

A failed update prevents its dependent updates from running. Independent work may still finish. The world joins accepted tasks before returning the error. Check the tick result before passing data on to graphics.

### Send an event

Call `world.postMessage(event)` to write a message. The [message bus](https://github.com/limztudio/NWBLot/blob/main/core/ecs/message_bus.h) holds posted events in a pending queue. At the start of a tick the world drains that queue into the current read buffer. `consumeMessages<T>` visits the current read buffer. Several readers can see the same event. Copy any values you need later. For example, a sensor event can tell a door to open, while a component stores how far it has opened.

## Follow the scene through the systems

| Feature | Data to follow | Where to check |
| --- | --- | --- |
| Parent and child | `SceneParentComponent` identifies the parent. `LocalTransformComponent` gives the offset. The hierarchy resolves the world transform. | Inspect the parent ID, `inheritScale` and possible parent cycles in the [hierarchy code](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_scene/hierarchy.adhd). |
| Model | `ModelSystem.prepare` creates or refreshes the runtime objects for a `ModelComponent`. Its update refreshes object and attachment transforms. | Follow the [model system](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_model/system.adhd) into the [renderer hooks](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_model_renderer/model_renderer.adhd) for child materials and visibility. |
| Deformed mesh | Skinning uses the skeleton pose and mesh binding. Soft bodies use simulated particles. | Check that [mesh passes](Mesh-Model-and-Skinning) run before the scene renderer. |
| Cut surface | A cutter affects receivers in its group. | Check the receiver, cutter shape and active draw path in [CSG and transparency](CSG-and-Transparency). |
| Motion | The physics system reads bodies, shapes and joints. It can write transforms back to the world or supply GPU transforms to the renderer. | See [Physics and simulation](Physics-and-Simulation). |
| Audio | The audio subsystem attaches an ECS system that reads emitters, listeners, and scene transforms. It submits voice controls to the mixer, while decoding and stream refills run outside the audio render thread. | See the [audio guide](https://github.com/limztudio/NWBLot/blob/main/docs/audio.md) and [audio system](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_audio/system.adhd). |
| UI | `UiLayerSystem` schedules its update on the main thread and supplies an output layer. | Trace [layer setup](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_ui/layer_system.adhd) and [project pass order](Project-API). |

## Check a new system

1. Register it with `world.addSystem<T>`. Declare all the component types used by its update, including those a helper touches.
2. Run a tick with an empty world and another with one matching entity. Check that an update produces its result before a dependent system reads it.
3. Remove the entity in a safe phase. Check that the next tick handles a missing component and a stale ID. See the [ECS tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/ecs).
4. Before `world.clear()`, disconnect external users of the systems. The world waits for its scope, clears messages and scheduling data, removes systems in reverse registration order, then releases component storage and entity records.

## Where to look

- [World](https://github.com/limztudio/NWBLot/blob/main/core/ecs/world.cpp) owns entities, components and messages.
- [System scheduler](https://github.com/limztudio/NWBLot/blob/main/core/ecs/system.cpp) checks which updates can run together.
- [Scene hierarchy](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_scene/hierarchy.adhd) combines local transforms with parent transforms.
- [CPU task scheduler](CPU-Task-Scheduler) explains how systems share workers.
