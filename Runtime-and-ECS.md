# Runtime and ECS

The runtime is built around a loader-owned frame loop, typed cooked assets, and an ECS world that content systems extend. The loader and project callback boundary is covered in [Runtime Boot](Runtime-Boot) and [Project API](Project-API). This page focuses on runtime state once the world exists.

## Loader Responsibilities

The loader is responsible for common runtime setup:

- install crash capture early
- parse runtime options
- initialize logging
- create `Frame`
- initialize graphics and window state
- mount cooked resources from `res`
- register asset codecs
- create `AssetManager`
- load shader archive records
- build `ProjectRuntimeContext`
- create and call project callbacks
- run the frame loop
- tear down project and engine resources in order

The loader keeps project code small. Projects supply the window title, preferred frame client size, startup/shutdown callbacks, and world creation/destruction functions.

## Project Runtime Context

`ProjectRuntimeContext` is the bridge from project code into engine services. It provides access to systems such as:

- graphics
- input
- asset manager
- project `JobSystem` and `ThreadPool`
- frame graph registry
- telemetry hooks
- shader path resolver
- project quit callback

Project code requests shutdown through `ProjectRuntimeContext::requestQuit`.

## Frame Ownership

`Frame` owns:

- platform setup and window lifecycle
- graphics initialization
- input dispatcher
- project update callback
- render pass execution
- frame timing
- project and graphics arenas
- project and graphics worker pools
- telemetry and frame graph capture

The frame owns separate graphics and project scheduling resources. This lets renderer work and project work use different scheduling/arena domains while still being coordinated by a single frame loop.

## Scheduler Domains

`Core::Alloc::ThreadPool` and `Core::Alloc::JobSystem` are separate failure domains. The frame owns project and graphics instances, graphics orchestration uses `JobSystem`, and Vulkan internals use `ThreadPool` directly for fine-grained work. A `JobSystem` may own its backing pool or borrow one whose lifetime is controlled by the enclosing runtime object.

### ThreadPool

Each worker has two work sources: ordinary queued tasks and the currently published `parallelFor` descriptor. Workers claim work under the task mutex and execute user code after releasing it. A parallel range has its own completion latch and remains published until the caller and every active helper have left it.

Queued work has one exact first-failure result. If a task throws, the pool retains that exception, cancels queued tasks that have not started, destroys their captures, and lets already active workers finish before the domain becomes quiescent. Later enqueue attempts observe the retained failure. `enqueueBatch` prepares the complete batch before publication and rolls back the entire batch if construction or queue publication fails; callers never observe a partially admitted batch.

`parallelFor` failure is local to that range: every participating chunk retires before the captured exception is rethrown to the caller. Nested ranges on the same pool run serially. Cross-pool nesting also follows the pools' stable domain order, serializing a lower-or-equal domain reached from a higher one so two pools cannot form a cyclic nested wait. With zero workers, queued tasks and ranges run synchronously on the caller.

`wait()` and `finish()` quiesce queued work and rethrow the domain failure at an owning boundary. Calling either from an execution in that same pool is rejected instead of self-waiting. `drain()` only quiesces and never observes or rethrows a failure; it is reserved for callback-free cleanup while another exception is already unwinding. Destruction quiesces the domain and requires any retained failure to have been observed, except during that active terminal unwind.

### JobSystem

A job handle carries the exact job-system domain, node index, and generation. Dependencies are published failure-atomically, completed handles are reusable only through a new generation, and ready dependents use work-first execution with bounded inline continuation depth.

The first job exception fails the job domain, cancels pending jobs and dependents, destroys canceled captures, completes their wait signals, and rejects further submission with the same exception. `wait(handle)`, `waitAll()`, and `finish()` expose that exact failure. A failure in a shared backing `ThreadPool` remains independently observable unless it prevents or cancels a JobSystem execution wrapper, in which case the JobSystem imports the matching failure so its jobs cannot remain pending forever.

A backing-pool execution cannot wait for a pending job in that JobSystem, and it cannot call `waitAll()`, `finish()`, or `drain()` for the domain it is currently servicing. Foreign, stale, invalid, and already completed handles are non-blocking. Normal owner teardown calls `finish()` for the JobSystem and then its borrowed pool; if the JobSystem reports a failure, the pool is drained before that original exception is rethrown. During an existing exception unwind, loader, frame, graphics, and tool owners use callback-free `drain()` paths so the original exception reaches the application-entry boundary.

## ECS Infrastructure

`core/ecs` owns generic ECS behavior:

- entity lifetime
- component pools
- system storage
- queries
- message buffers
- ticking
- task scheduling integration

`World` is the ownership source of truth. `Entity` is the component operation facade.

Core ECS does not know about production scene, renderer, model, skinning, CSG, or UI components. Those content systems live in `impl`.

Important world operations:

- `createEntity`
- `entity(EntityID)` to obtain an entity facade for a stored id
- `destroyEntity`
- `tryGetComponent<T>`
- `componentMutationVersion<T>`
- `view<T...>`
- `view<T...>().parallelEach(...)`
- `addSystem<T>`
- `getSystem<T>`
- `postMessage<T>`
- `consumeMessages<T>`
- `tick`
- `clear`

Component pools are created lazily. Adding the first component of a type creates the pool for that component type. Mutation versions are tracked per component pool, which lets systems observe when component data changed.

`View<T...>` supports serial `each` iteration and thread-pool-backed `parallelEach`. The parallel form can take an explicit grain size and uses the view's anchor pool just like serial iteration, so single-component and multi-component views share the same candidate filtering behavior.

Systems derive from `ISystem` and are stored in the world. The world scheduler ticks systems and tracks system access declarations. `RendererSystem` is both an ECS system and an `IRenderPass`; `MeshSkinningSystem` and `UiSystem` also participate in render pass ordering.

The ownership boundary is intentionally narrow: the loader owns shared services and the frame loop, while the project owns the ECS world and ticks it from the update callback.

```mermaid
flowchart TD
    Loader["loader"]
    Frame["Core::Frame<br/>loop, input, render passes"]
    Context["ProjectRuntimeContext<br/>engine services"]
    Project["Project callbacks"]
    World["ECS World"]
    Systems["Systems and components"]
    RenderPasses["Registered render passes<br/>skinning, renderer, UI"]

    Loader --> Frame
    Loader --> Context --> Project --> World --> Systems
    Project --> Frame
    Systems --> RenderPasses --> Frame
```

## Entity Facade

`Entity` wraps an `EntityID` plus a reference to the world. `createEntity()` returns one, and `world.entity(id)` obtains one when code holds a stored id. It is the public facade for operations associated with a particular entity:

- `entity.addComponent<T>()`
- `entity.removeComponent<T>()`
- `entity.getComponent<T>()`
- `entity.hasComponent<T>()`
- `entity.destroy()`

`World::addComponent`, `removeComponent`, `getComponent`, and `hasComponent` are internal implementation operations. The facade keeps project code concise while preserving world ownership; `World` remains the source of truth for lifetime and storage.

## Content Components

Important runtime components include:

- `TransformComponent`: aligned decomposed position, rotation quaternion, and scale.
- `CameraComponent`: camera projection data.
- `ActiveCameraComponent`: identifies the active camera entity.
- `LightComponent`: light color/intensity/range state.
- `SkeletonPoseComponent`: local skeleton joint transforms and parent indices.
- `SkeletonJointPaletteComponent`: renderer/skinning-ready joint palette data.
- `MeshComponent`: typed reference to a static mesh.
- `SkinnedMeshBindingComponent`: typed mesh/skin references, skeleton entity, and runtime mesh handle.
- `ModelComponent`: typed reference to a model asset.
- `ModelRuntimeComponent`: expanded model runtime summary on the owner entity.
- `ModelObjectComponent`: common metadata for expanded model object entities.
- `ModelSkeletonComponent`: skeleton asset reference for a model skeleton object.
- `ModelStaticMeshAttachmentComponent`: parent object/joint attachment data for static mesh objects.
- `RendererComponent`: material reference and visibility flag.
- `MaterialInstanceComponent`: mutable material parameter overrides.
- `CsgReceiverComponent`: shared CSG-receiver base with receiver group, enabled flag, and affect-opaque / affect-transparent pass flags.
- `StaticCsgMeshComponent` and `SkinnedCsgMeshComponent`: mark CSG receivers (both derive from `CsgReceiverComponent`).
- `CsgCutterComponent`: shape type, receiver group, transforms, and parameter bytes.
- `UiComponent`: callback-driven ImGui drawing.

This split keeps ECS infrastructure generic while scene, model, render, CSG, and UI behavior remain in implementation modules.

## Scene Runtime

Scene components live under `impl/ecs_scene`.

`TransformComponent` is an aligned, standard-layout component containing:

- position
- rotation quaternion
- scale

`CameraComponent` stores projection parameters in one aligned vector:

- vertical field of view
- near plane
- far plane
- optional aspect ratio

If camera aspect ratio is zero, renderer code derives aspect from the active framebuffer.

`ActiveCameraComponent` stores the active camera entity. Renderer camera state is resolved from ECS scene components, not from project input/controller state.

`LightComponent` supports:

- directional lights
- point lights
- spot lights

It also carries physical soft-shadow source size: `angularRadius` for directional lights and `sourceRadius` for point/spot lights. `enableCaustics` controls whether a directional or spot light can receive a caustic slot when refractive casters are present.

Scene helpers gather renderer-ready `SceneLight` records and provide a default neutral directional light when the world has no lights.

## Model Expansion

Model assets describe object composition through typed references. At runtime, the model ECS system expands a `ModelComponent` into entities and components for static meshes, skinned meshes, skeleton objects, material references, and renderer participation.

That keeps authored model composition in assets while letting runtime systems operate on focused ECS components.

`ModelSystem::prepare` calls `syncModelRuntimes`, while `update` keeps expanded object transforms and static mesh attachments current. Testbed and smoke helpers can call `syncModelRuntimes` after startup entity creation so model-owned child entities exist before the first render frame.

Model expansion produces object entities that can include:

- transform/model object metadata
- skeleton data
- static mesh references
- static mesh attachment data
- skinned mesh binding data
- renderer material data

For asset-level detail, see [Mesh Model and Skinning](Mesh-Model-and-Skinning).

## Skinning

Skinned mesh runtime state is owned by the ECS mesh/skinning implementation. Skinning binds mesh assets, skin assets, skeleton entities, and renderer-visible mesh handles together. GPU skinning work produces renderer-consumable skinned mesh data each frame.

Skinning systems work with:

- `Skin` assets containing influences and inverse bind matrices
- `Skeleton` assets containing hierarchy and bind pose data
- skeleton ECS components containing pose and palette state
- `SkinnedMeshBindingComponent` linking mesh, skin, skeleton entity, and runtime mesh handle
- GPU resources for skinned vertex data and updated meshlet bounds

Skinning runs before the main renderer in the Testbed render pass order.

## UI

`impl/ecs_ui` integrates ImGui as an ECS system. Project code creates a `UiComponent` with a draw callback. Input capture state is exposed so project camera controls can yield to UI when needed.

`UiDrawContext` includes:

- world reference
- UI entity id
- delta seconds

The UI system owns graphics resources for ImGui rendering and exposes keyboard/mouse capture state to project code. Testbed uses this to avoid applying fly-camera input while ImGui wants keyboard or mouse capture.
