# Project API

NWBLot projects plug into the loader through a small callback surface. The Testbed is the current project using that API, and it is the best reference for how projects should create a world, register systems, and request shutdown.

## Namespace Ownership

Project classes and helpers belong to the application namespace. `CoolStuff/Testbed/CMakeLists.txt` sets the generated namespace to `NWB::Testbed`. Testbed uses engine types through API headers, which may include `engine_namespace.h` transitively.

The required functions below form the loader integration adapter and keep their declarations in `NWB`. Their application implementations delegate to project-owned code. Ordinary application types are not declared inside `NWB` or exposed through compatibility aliases. Public features under `NWB::Impl`, such as UI and renderer systems, remain valid application-facing engine APIs; private/detail and selected graphics-provider boundaries still apply.

## Required Project Functions

The loader requires four project functions:

- `QueryProjectFrameClientSize`
- `QueryProjectWindowTitle`
- `ConfigureProjectRuntime`
- `CreateProjectEntryCallbacks`

`QueryProjectFrameClientSize` returns a client-area size. Testbed returns `1280x900`.

`QueryProjectWindowTitle` returns the platform window title. Testbed returns `NWB Testbed`.

`ConfigureProjectRuntime(ProjectStartupContext&)` runs after the loader creates its `Core::Frame` but before graphics/device start. The context provides `graphics`, the project object arena, and `filesystemFactory`. Use it for pre-device policies such as the required bindless heap ABI, an HDR10 request, or a project-owned `IFilesystem` factory; return false to stop startup. Testbed sets the bindless heap ABI and requests HDR10 through this callback, and leaves `filesystemFactory` empty so every mount uses `VolumeFileSystem`. See [HDR10 Presentation](HDR10-Presentation) and [Filesystem](Filesystem).

`CreateProjectEntryCallbacks` returns an `IProjectEntryCallbacks` implementation. Testbed returns `NWB::Testbed::Project`.

Testbed's `CreateInitialProjectWorld(context)` creates and wires the ECS world. It returns `Expected<NotNullUniquePtr<World>>`. On failure, it logs an error and returns `MakeUnexpected(Failure())`, and `CreateProjectEntryCallbacks` returns an empty `UniquePtr<IProjectEntryCallbacks>` so startup aborts cleanly. `ShaderPathResolveCallback` returns `Expected<Name>` for the requested shader/variant/stage, without an output path parameter.

Testbed's `DestroyInitialProjectWorld` unregisters render passes and frame graph contributors, waits for graphics work, clears the world, and releases it.

## Callback Object

`IProjectEntryCallbacks` has three overridable callbacks:

- `onStartup`
- `onShutdown`
- `onUpdate(f32 delta)`

The default implementation returns success and does nothing. Real projects normally use:

- `onStartup` to create scene entities and register input handlers.
- `onUpdate` to update project-side state and return whether runtime should continue.
- `onShutdown` to release project-only resources.

Testbed creates the initial world and its systems in the `NWB::Testbed::Project` constructor, creates scene entities during `onStartup`, and destroys the world during shutdown/destruction.

## Project Runtime Context

`ProjectRuntimeContext` provides engine services that project code is allowed to use:

- graphics runtime
- input dispatcher
- clipboard, cursor, accessibility, and native text-input services
- project object arena
- frame-owned `CpuTaskScheduler`
- frame-owned `GpuTaskScheduler`
- loader-owned project `CpuTaskScope`
- typed asset manager
- mounted `IFilesystem`
- frame graph registry
- read-only perf session
- shader path resolver
- telemetry capture setter
- telemetry upload flush callback
- perf capture setter
- request quit callback

Convenience methods:

- `setTelemetryCapture(options)`
- `flushTelemetryUpload(clearAfterUpload)`
- `setPerfCapture(options)`
- `gpuTimingView()`

The context is assembled by the loader after graphics start, cooked volume mounting, asset codec registration, asset manager creation, and shader archive loading. Project code can assume those services exist when callbacks are created.

## Testbed World Wiring

Testbed creates a `Core::ECS::World` using the context object arena and `cpuTasks`. It then adds these systems:

- `PhysicsSystem`
- `MeshSystem`
- `RendererSystem`
- `ModelSystem`
- `MeshSkinningSystem`
- `SoftBodyMeshSystem`
- `UiLayerSystem`

The renderer is constructed with:

- the world
- `Core::GraphicsRuntime`
- `AssetManager`
- shader path resolver

`PhysicsSystem` is registered with `RendererSystem::setInstanceTransformPatchContributor(...)` so GPU-resident physics transforms patch renderer instances directly through the GPU task graph. See [Physics and Simulation](Physics-and-Simulation).

The model system is constructed with model renderer hooks (`impl/ecs_model_renderer`), so model expansion can create and sync renderer-facing components.

The mesh skinning system (`MeshSkinningSystem`) and soft-body mesh system (`SoftBodyMeshSystem`) prepare skinned and deformable mesh payloads on the GPU/CPU before `RendererSystem` consumes them.

The UI system (`UiLayerSystem`) is constructed with world, graphics, input, clipboard, cursor, accessibility, and text-input services, asset manager, shader path resolver, default skin reference, font references, and a `UiLayerPresentation` mode.

## Render Pass Registration

Testbed registers render passes in this order:

1. `MeshSkinningSystem`
2. `SoftBodyMeshSystem`
3. `RendererSystem`
4. `UiLayerSystem`

That order is important:

- skinning updates posed skeletal mesh buffers before scene rendering
- soft-body mesh updates write deformed cloth/volumetric runtime meshes before scene rendering
- renderer draws the scene into deferred/transparency/composite targets
- UI prepares an independent display-linear layer that final presentation blends with mapped scene color

Testbed uses `UiLayerPresentation::Scene`: the UI contributes its layer to the renderer graph and does not submit a separate backbuffer draw or presentation. Render-pass registration order establishes preparation, skinning, and soft-body inputs. Graph resource dependencies join the UI layer at final presentation. The output-layer contributor declares independent raster work and exact-generation consumption at accepted final presentation.

Testbed also registers `RendererSystem` as a frame graph contributor so telemetry capture can include renderer frame-graph information.

## World Destruction

`DestroyInitialProjectWorld` validates that expected systems still exist, then:

1. unregisters renderer frame graph contribution and the instance-transform patch contributor
2. removes skinning, soft-body mesh, renderer, and UI render passes
3. calls `GraphicsRuntime::waitForIdle()` and requires either a successful join or terminal device loss
4. joins the world's CPU task scope while clearing the ECS world
5. releases the world pointer

This avoids destroying ECS-owned renderer state while backend command work may still reference it.

## Shutdown Rule

Project code should request shutdown through:

```text
ProjectRuntimeContext::requestQuit
```

Do not call platform-specific quit APIs from project code or smoke-test projects. The frame owns the platform loop and can exit without submitting another graphics frame when quit is requested during project update.

## Testbed Scene Creation

During `onStartup`, Testbed loads the project start scene (`project/scenes/main`, set by `asset.start_scene` in `CoolStuff/Testbed/assets/project.nwb`) via `ActiveSceneSubsystems::loadProjectStartScene(...)` (which binds the ten active scene subsystems and instantiates the initial female character and ground entities along with physics primitives), initializes the active Testbed physics scene mode (`Default`, `Stress`, or `Showcase`), creates the camera and lights, and attaches a UI entity with a `UiPaintComponent` callback (`drawUiControls`).

The character and ground plane are model-driven. Their ECS entities contain `ModelComponent` and `RendererComponent` with typed asset references; model expansion and renderer systems do the rest.
