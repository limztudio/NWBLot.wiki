# Build and Verification

NWBLot uses CMake with Ninja Multi-Config and Clang/LLVM. x64 is the supported target architecture; 32-bit is intentionally unsupported.

## Build Configurations

Supported build configurations:

- `dbg`: no optimization and no inlining.
- `opt`: optimized, with only primitive inlining and frame pointers available.
- `fin`: optimized final-style build with inlining and limited debugging.

## Configure Presets

Main configure presets:

- `linux-clang-x64`: full Linux build with Testbed enabled.
- `linux-clang-engine-x64`: Linux engine-only build.
- `linux-clang-testbed-x64`: Linux Testbed-oriented build.
- `windows-clang-x64`: full Windows build with Testbed enabled.
- `windows-clang-engine-x64`: Windows engine-only build.
- `windows-clang-testbed-x64`: Windows Testbed-oriented build.

## Build Presets

Main build presets:

- `linux-clang-dbg`
- `linux-clang-opt`
- `linux-clang-fin`
- `windows-clang-dbg`
- `windows-clang-opt`
- `windows-clang-fin`

Engine-only and Testbed-only variants also exist for each platform/configuration.

## Linux Verification Commands

On Linux in this repository, use the bundled CMake/CTest tools:

```sh
__cmake/tool-venv/bin/cmake --preset linux-clang-x64
__cmake/tool-venv/bin/cmake --build --preset linux-clang-dbg
__cmake/tool-venv/bin/ctest --test-dir __cmake/build/linux-clang-x64 -C dbg --output-on-failure
```

The Testbed build depends on cooked assets. When `nwb_resource_cooker` is available, the Testbed target automatically cooks assets from:

- `impl/assets`
- `Testbed/assets`

The cooked output is written under the runtime `res` directory, and the cooker cache lives under `__build_obj/asset_cache/...`.

## Test Areas

Important test areas:

- `tests/global`: global utilities, filesystem/archive, and low-level helpers.
- `tests/math`: SIMD/scalar math behavior.
- `tests/ecs`: core ECS behavior.
- `tests/scene`: scene/camera components.
- `tests/mesh`: mesh processing and tangent/frame behavior.
- `tests/metascript`: lexer/parser behavior.
- `tests/assets_graphics`: graphics asset cooking and validation.
- `tests/csg`: CSG component/render support.
- `tests/ecs_graphics`: renderer-facing ECS behavior.
- `tests/crash`: crash packaging and GPU crash report behavior.
- `tests/logger_server`: log server crash/report handling.
- `tests/telemetry`: telemetry capture/codec behavior.
- `tests/smoke`: window capture and rendering smoke tests.

## Cook Convergence

Linux convergence and deterministic cook checks are run by isolated two-root resource cooker invocations over `impl/assets` and `Testbed/assets`.

The checks track cook success separately from byte-level determinism. This distinction matters because a cook can succeed while still producing non-identical bytes, and those are different failure modes.

The resource cooker receives:

- `--repo-root`
- one or more `--asset-root`
- `--output-directory`
- optional `--cache-directory`
- optional `--configuration`
- optional `--asset-type`

For the Testbed build, CMake invokes the cooker with both engine assets and project assets:

```sh
nwb_resource_cooker \
  --repo-root <repo> \
  --asset-root impl/assets \
  --asset-root Testbed/assets \
  --output-directory <runtime>/res \
  --cache-directory <repo>/__build_obj/asset_cache/<platform>/<arch>/<domain> \
  --configuration <dbg|opt|fin>
```

Cooked graphics/runtime data is consumed from the mounted volume at runtime. Runtime graphics does not compile shader source directly; shader-language compilation stays in cook targets.
