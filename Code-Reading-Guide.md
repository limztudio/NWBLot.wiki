# Code Reading Guide

This page gives a practical order for reading the repository. It is not the only path, but it avoids starting in the deepest renderer or Vulkan code before the runtime shape is clear.

## 1. Start With The Runtime Shell

Read:

- `loader/main.cpp`
- `loader/project_entry.h`
- `loader/project_entry.cpp`

These files show the shared startup path. Look for:

- crash capture setup
- logging setup
- frame creation
- resource mount directory selection
- cooked `graphics` volume mounting
- asset codec registration
- shader archive loading
- `ProjectRuntimeContext` construction
- project callback creation
- frame loop entry

This explains what services exist before project code runs.

## 2. Read The Current Project Entry

Read:

- `CoolStuff/Testbed/entry.cpp`
- `CoolStuff/Testbed/project.h`
- `CoolStuff/Testbed/runtime.cpp`

These files show how an engine client uses the loader. Look for:

- `CreateProjectEntryCallbacks`
- `CreateInitialProjectWorld`
- `DestroyInitialProjectWorld`
- Testbed world creation
- renderer system registration
- startup scene setup
- project update and shutdown behavior

This explains how NWBLot becomes an actual running project instead of only engine infrastructure.

## 3. Read The Frame Owner

Read:

- `core/frame/module.h`
- `core/frame/module.cpp`
- `core/frame/linux.cpp` or `core/frame/win32.cpp`

These files show who drives update and rendering. Look for:

- frame startup and cleanup
- platform main loop
- project update callback
- render pass execution
- input and window integration
- telemetry and frame graph hooks
- quit request handling

This explains why project code does not own the platform loop directly.

## 4. Read Asset Loading Before Asset Cooking

Read runtime asset infrastructure first:

- `core/assets/manager.h`
- `core/assets/manager.cpp`
- `core/assets/registry.h`
- `core/assets/registry.cpp`
- `core/assets/ref.h`
- `core/assets/module.h`
- `core/assets/auto_registration.h`
- `core/assets/auto_registration.cpp`

The generic cooker support is alongside those runtime pieces:

- `core/assets/bunch/cook.cpp`
- `core/assets/volume/cooker.cpp`
- `core/assets/volume/pack_manifest.cpp`
- `core/assets/volume/cooked_object_cache.cpp`

Then read concrete asset modules:

- `impl/assets_shader`
- `impl/assets_material`
- `impl/assets_texture`
- mesh/model/skinning asset modules under `impl`

After that, read the cooker:

- `resource_cooker/main.cpp`
- `resource_cooker/module.h`
- `resource_cooker/module.cpp`
- `resource_cooker/command_line.h`
- `resource_cooker/command_line.cpp`

This order helps because runtime loading explains what cooked payloads must provide. The resource-cooker module owns process setup and registry initialization; its command-line files own option parsing and usage output.

### Read The Volume Boundary Separately

When changing cooked-volume storage or publication, read these files after the asset cooker:

- `core/filesystem/volume_types.h`
- `core/filesystem/volume_session.h`
- `core/filesystem/volume_file_system.h`
- `core/filesystem/volume_build.cpp`
- `core/filesystem/volume_staging.cpp`

Follow `VolumeSession` for loader and cooker call sites. Read `VolumeFileSystem` when the change concerns segment storage, metadata, direct virtual-file operations, or compaction; read the build and staging files when it concerns isolated publication, backup, or rollback. `core/filesystem/module.h` is the convenience aggregate include, not the implementation home.

## 5. Read ECS Mechanics

Read the generic ECS code under `core/ecs`.

Focus on:

- world ownership
- entity/component lifetime
- system registration
- queries and component access
- message buffers
- task scheduling integration

Then read implementation systems under `impl` that use ECS for scene, model, skinning, rendering, CSG, and UI behavior.

## 6. Read The Renderer System Before Vulkan Internals

Start with:

- `impl/ecs_render/kernel/system.h`
- `impl/ecs_render/kernel/system.cpp`

Then move through renderer subsystem files:

- material loading and typed material upload
- mesh resource loading
- deferred targets and lighting
- CSG resources and interval passes
- AVBOIT targets and passes
- ray tracing and software BVH shadows
- frame graph export

The renderer implementation is split by domain under `impl/ecs_render`. For material pass changes, start with `material/material_pass.cpp`, `material/material_pass_resources.cpp`, `material/material_pass_draw.cpp`, `material/material_pipeline.cpp`, `material/material_instance.cpp`, and `mesh/mesh_bindings.cpp`. For ray tracing, shadows, caustics, software BVH, and surfel GI, use `raytrace/raytracing_system.cpp` as the coordinator and then read the `raytrace/rt_*.cpp` files for each feature path.

Only after that, read the backend:

- `core/graphics/module.h`
- `core/graphics/module.cpp`
- `core/graphics/backend_contract.h`
- `core/graphics/vulkan`
- `core/graphics/vulkan/swapchain_presentation.h`

The renderer system explains what the backend is being asked to do. Vulkan internals make more sense after that.

## 7. Read Shared Shader ABI Files With The C++ Code

Some shader constants are shared between C++ and Slang. Read these as part of renderer work:

- shared headers under `impl/assets/graphics`
- mesh binding and runtime constant headers
- scene, shadow, BVH, AVBOIT, CSG, and ImGui binding slot headers

For material cook changes, read `impl/assets_material/cook.cpp` first, then the focused helpers: `bind_parse.cpp`, `bind_typed_layout.cpp`, `material_parse.cpp`, `material_generated_shaders.cpp`, `material_bind_codegen.cpp`, and `material_dispatch_codegen.cpp`.

These files keep CPU and GPU code aligned. Avoid treating shader constants as isolated shader-only details.

## 8. Use Tests As Behavior Documentation

The tests often explain intended behavior more directly than subsystem code.

Useful groups:

- asset cook and deterministic cook tests
- material bind and material payload tests
- renderer smoke tests
- `tests/unit/graphics/swapchain_presentation_tests.cpp` for HDR10/SDR surface selection
- transparency and CSG regression tests
- crash package tests
- Testbed window capture smoke test

When changing a subsystem, read the tests that protect its invariants before editing the implementation.

## Suggested First Pass

For a first complete pass through the engine, read in this order:

1. `loader/main.cpp`
2. `loader/project_entry.h`
3. `CoolStuff/Testbed/entry.cpp`
4. `CoolStuff/Testbed/runtime.cpp`
5. `core/frame/module.cpp`
6. `core/assets/manager.cpp`
7. `resource_cooker/module.cpp`
8. `core/ecs`
9. `impl/ecs_render/kernel/system.cpp`
10. `core/graphics/vulkan/device.cpp`

That path starts from visible runtime behavior and only later enters low-level details.
