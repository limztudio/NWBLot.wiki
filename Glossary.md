# Glossary

This page defines common NWBLot terms in plain language. Most pages use these words without redefining them.

## Asset

An asset is named content that the engine can load. Examples include shaders, materials, textures, meshes, skins, skeletons, models, and CSG shapes.

NWBLot assets are typed. A shader asset is loaded as a shader asset, a material as a material, and so on.

## Authored Asset

An authored asset is the source version of an asset. It is meant for humans and tools to edit.

Examples:

- `CoolStuff/Testbed/assets/materials/mat_white_opaque.nwb`
- `CoolStuff/Testbed/assets/shaders/surface.bind`
- `CoolStuff/Testbed/assets/shaders/surface.surface`
- `CoolStuff/Testbed/assets/shaders/lambert.bxdf`
- shared engine shader files under `impl/assets/graphics`

Authored assets are inputs to the cooker.

## Cooked Asset

A cooked asset is the runtime version of an asset. It is already parsed, validated, packed, and ready for typed loading.

Runtime code should load cooked assets from mounted volumes instead of parsing authored source files.

## Resource Cooker

The resource cooker is the tool that converts authored assets into cooked assets. In this repository, that role is handled by `nwb_resource_cooker`.

It validates metadata, compiles shader language, records dependencies, packs binary payloads, and writes cooked volume data.

## Volume

A volume is a cooked resource container. The loader mounts the `graphics` volume from the runtime `res` directory and serves asset bytes from it.

Think of a volume as the runtime asset store.

## Virtual Path

A virtual path is the path used by engine systems to refer to an asset inside the asset system. It is not the same thing as arbitrary filesystem access at runtime.

Virtual paths let cooked assets refer to each other without depending on physical source locations.

## Asset Codec

An asset codec knows how to load one asset type from binary payload bytes.

For example, material assets and shader assets have different runtime payload formats, so they use different codecs.

## Asset Registry

The asset registry maps asset type names to codecs. When the asset manager receives bytes for a typed asset, the registry selects the correct loader.

## Asset Manager

The asset manager is the runtime service that loads assets for project and engine systems. It reads bytes from a binary source and deserializes them through the registered typed codecs.

## Loader

The loader is the common runtime executable shell. It starts crash capture, logging, frame/window state, graphics, input, telemetry, cooked volume mounting, asset registration, shader archive lookup, project callbacks, and the frame loop.

## Project

A project is an engine client. The current project is `Testbed`.

Project code supplies callbacks, creates an ECS world, registers systems, and decides what scene content exists at startup.

## Project Runtime Context

`ProjectRuntimeContext` is the bridge from project code to engine services. It gives project code access to graphics, input, asset loading, worker systems, telemetry hooks, shader path resolution, and quit requests.

## ECS

ECS means entity-component-system.

- An entity is an ID for something in the world.
- A component is data attached to an entity.
- A system runs logic over matching entities and components.

Core ECS is content-agnostic. Scene, model, skinning, render, and UI components live in implementation modules.

## World

The ECS world owns entities, components, systems, message buffers, and update scheduling.

The project creates the world. The frame loop ticks it.

## Renderer System

`RendererSystem` is the main ECS/render pass bridge. It reads scene and render components, loads renderer-facing asset resources, prepares frame targets and pipelines, and records rendering work.

## Graphics Backend

The graphics backend is the implementation of the engine graphics API. The current backend is Vulkan.

Backend code owns device selection, swapchain handling, buffers, textures, pipelines, command lists, acceleration structures, shader modules, synchronization, and GPU diagnostics.

## Shader Archive

The shader archive maps cooked shader names, variants, and stages to cooked shader asset paths.

Runtime renderer code resolves shaders through this archive instead of compiling shader source.

## Material Interface

A material interface describes typed shader/material parameters. In the current material path, binding uses generated typed `.bind` helpers at binding `6`.

Material and shader interface names must match, and stable authored instance identifiers are part of the contract.

## Material Surface

A material surface is an authored `.surface` hook that defines a material's base color, normal, alpha, BXDF parameters, shadow transmittance, and shader-side refraction values. The cook wraps it with engine authoring code and the material `.bind` interface to generate the G-buffer pixel shader, and may also reuse it for transparent AVBOIT passes, shadow transmittance dispatch, and refractive caustics.

## BXDF

A BXDF is an authored `.bxdf` lighting model. Each material names one, the cook assigns a deterministic shading-model id per unique BXDF source, and deferred lighting or transparent accumulation dispatches to it from the material id.

## Meshlet

A meshlet is a small chunk of mesh geometry prepared for GPU rendering. The renderer can use hardware mesh shaders when available or a compute/vertex emulation path when native mesh shader support is not active.

## CSG

CSG means constructive solid geometry. NWBLot includes renderer support for CSG receivers and cutters, interval passes, cap rendering, and runtime transparency interaction.

## AVBOIT

AVBOIT is the renderer's transparency path for order-independent transparency. It is kept consistent with the opaque material helper logic and has dedicated smoke coverage.

## Shadow Transmittance

Shadow transmittance is the RGB light that survives a shadow ray hit. Transparent occluders compute it through their material surface hook; opaque occluders block the ray.

## Bindless Descriptor Heap

A single Device-owned global descriptor heap addressed by an opaque `GpuDescriptorHandle`. It is the only active renderer resource transport and supplies traversal geometry, raster mesh/frame data, renderer targets, scene/light inputs, and UI bindings. `VK_EXT_descriptor_buffer` is required; descriptor indexing remains required only for shader heap indexing. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

## Descriptor Buffer

A required `VK_EXT_descriptor_buffer` transport. `DescriptorBufferManager` owns mapped resource and sampler segments; the global heap writes driver-sized descriptors into aligned blocks and command lists select those blocks by offset. Every pipeline layout is descriptor-buffer compatible, while pipeline-local layouts carry push constants only. There is no classic descriptor-set fallback. See [Bindless Descriptor Heap](Bindless-Descriptor-Heap).

## Command-List Resource-State Handoff

`CommandListResourceStateHandoff` carries final tracked texture and buffer state, queue-sharing contract, and (for exclusive resources) queue owner from one primary command list to a later one. It lets the consumer record barriers from the producer's real final state, including close-time `keepInitialState` restores. A handoff does not synchronize queues or keep resources alive: the scheduler must establish execution separately, and the caller keeps referenced resources alive until the consumer opens.

## Queue Submission Token

A `QueueSubmissionToken` represents an accepted lane submission and its completion timeline value. A consumer uses it as an explicit dependency: a same-queue dependency is satisfied by queue order, while a distinct queue waits for that timeline value. Rejected submissions do not produce usable tokens.

## Frame Execution Plan

`FrameExecutionPlan` is the renderer's bounded declarative packet graph. It selects packet lanes, predecessor and external-token waits, work-to-packet command-list routing, submission-batch order, and timing participation from the effective AsyncCompute lane, transparency, and lagged-lighting history state. It is not a general-purpose frame graph: `RendererSystem` still records work and owns resource-state handoffs, temporal history, and recovery.

## Render Lane

A render lane is a renderer-facing scheduling choice. Graphics is always available. AsyncCompute is requested by default and resolves to a dedicated compute-only Vulkan family only when suitable hardware exists; otherwise it resolves to Graphics without creating an alias queue. Callers can explicitly disable the request.

## Resource Queue Sharing

Common cross-lane inputs can be created for concurrent Graphics/AsyncCompute sharing when effective queue families differ. The dedicated renderer route keeps its shadow, software-caustic, and surfel outputs exclusive to Compute through deferred lighting; hardware `dispatchRays` caustics run on the Graphics support branch and hand their result to Compute lighting. Concurrent `compositeColor` crosses from Compute to the Graphics presentation pass. Other exclusive cross-lane results use paired release/acquire ownership transfers and accepted submission dependencies.

## Testbed

Testbed is the current executable project in the repository. It is the practical place to see the engine boot, create a world, load cooked assets, render a scene, and expose runtime controls.
