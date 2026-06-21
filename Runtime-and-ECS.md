# Runtime and ECS

The runtime is built around a small project-facing callback API, a loader-owned frame loop, typed cooked assets, and an ECS world that content systems extend.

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

## ECS Infrastructure

`core/ecs` owns generic ECS behavior:

- entity lifetime
- component pools
- system storage
- queries
- message buffers
- ticking

`World` is the ownership source of truth. `Entity` is the component operation facade.

Core ECS does not know about production scene, renderer, model, skinning, CSG, or UI components. Those content systems live in `impl`.

## Content Components

Important runtime components include:

- `TransformComponent`: aligned decomposed position, rotation quaternion, and scale.
- `CameraComponent`: camera projection data.
- `ActiveCameraComponent`: identifies the active camera entity.
- `LightComponent`: light color/intensity/range state.
- `MeshComponent`: typed reference to a static mesh.
- `SkinnedMeshBindingComponent`: typed mesh/skin references, skeleton entity, and runtime mesh handle.
- `ModelComponent`: typed reference to a model asset.
- `RendererComponent`: material reference and visibility flag.
- `MaterialInstanceComponent`: mutable material parameter overrides.
- `StaticCsgMeshComponent` and `SkinnedCsgMeshComponent`: mark CSG receivers.
- `CsgCutterComponent`: shape type, receiver group, transforms, and parameter bytes.
- `UiComponent`: callback-driven ImGui drawing.

This split keeps ECS infrastructure generic while scene, model, render, CSG, and UI behavior remain in implementation modules.

## Model Expansion

Model assets describe object composition through typed references. At runtime, the model ECS system expands a `ModelComponent` into entities and components for static meshes, skinned meshes, skeleton objects, material references, and renderer participation.

That keeps authored model composition in assets while letting runtime systems operate on focused ECS components.

## Skinning

Skinned mesh runtime state is owned by the ECS mesh/skinning implementation. Skinning binds mesh assets, skin assets, skeleton entities, and renderer-visible mesh handles together. GPU skinning work produces renderer-consumable skinned mesh data each frame.

## UI

`impl/ecs_ui` integrates ImGui as an ECS system. Project code creates a `UiComponent` with a draw callback. Input capture state is exposed so project camera controls can yield to UI when needed.
