# Third-party packages

NWBLot keeps copies of the libraries it builds in [3rd_parties](https://github.com/limztudio/NWBLot/tree/main/3rd_parties). The build uses those files directly. Your machine still needs the [build tools and platform libraries](Build-and-Verification).

## Find a package

| Task | Packages to look at |
| --- | --- |
| Load Vulkan functions and manage GPU memory | `volk`, `vulkan_headers`, `VulkanMemoryAllocator` |
| Compile and check shaders | `slang`, `spirv_headers`, `spirv_tools` |
| Read model files and convert textures | `ufbx`, `basis_universal` |
| Draw and shape text | `freetype`, `harfbuzz` |
| Read C++ declarations | `libclang`, `llvm` |
| Run unit tests | `googletest` |

Open the package's `nwb_update.txt` to check its version, source, and local build notes. For example, see [the Volk package record](https://github.com/limztudio/NWBLot/blob/main/3rd_parties/volk/nwb_update.txt).

## Add or refresh a library

1. Check whether another package already provides the same library. Use a single shared copy for all consumers.
2. Keep the library in its own folder directly under `3rd_parties/`. Preserve its license and required notices.
3. Record its name, version, source, and update time in `nwb_update.txt`. Explain any local build changes that a maintainer needs to keep.
4. Register the library in [the package build file](https://github.com/limztudio/NWBLot/blob/main/3rd_parties/CMakeLists.txt). Put the libraries it needs first. Link the consuming target to the package's CMake target.
5. Keep compiler flags and include paths local to the target that needs them. Check that the library and the application use matching runtime settings.

## Check the result

Build a target that uses the library. For example, run the [texture converter](Texture-Conversion) when you change its decoder. Check the output with a small asset you know well.

For platform-specific code, check which source files the build selects. A Windows ARM64 build needs native ARM64 code or a portable implementation. Keep x64 assembly out of that target.

Run the relevant [tests](Build-and-Verification) and check that the build can find the package without downloading extra source.
