# Third-Party Packages

NWBLot vendors third-party code under `3rd_parties/` as flat, offline packages. The repository build owns integration: packages are registered from `3rd_parties/CMakeLists.txt`, bundled dependencies are lifted out to shared top-level packages, and vendored CMake files are edited when needed to match the engine toolchain.

## Layout Rules

- One package lives in one direct child directory under `3rd_parties/`.
- A package must not keep another package nested under paths such as `external/`, `imported/`, `third_party/`, or `single_include/`.
- Bundled dependencies are lifted into their own top-level package directories and consumed from there.
- Duplicate copies of the same dependency are collapsed to one package. If the copies are different versions, keep the newest one and update consumers to build against it.
- Project-specific workarounds should not hide vendoring problems elsewhere in the tree. Fix the vendored package layout, metadata, or CMake wiring at the package boundary.

This keeps the dependency set visible and makes one package update apply to every consumer.

## Update Metadata

Every top-level package carries `nwb_update.txt`. Required fields are:

- `package`: package name, matching the directory name.
- `version`: release, tag, or commit that was vendored.
- `updated_utc`: vendoring date/time in UTC.
- `source`: upstream source URL or address.

Optional `notes` should record mechanical details needed for a future re-fetch, such as pruned files, lifted dependencies, patched headers, or rewritten CMake.

Update `nwb_update.txt` whenever a vendored package is refreshed or locally modified.

## CMake Wiring

`3rd_parties/CMakeLists.txt` registers packages in dependency order with `add_subdirectory(<name>)`. For flattened packages, dependencies must appear before consumers. The current main-branch wiring includes the Radeon GPU Detective stack after its flattened dependencies:

- `zstd`
- `rdf`
- `comgr`
- `system_info_utils`
- `isa_spec_manager`
- `comgr_utils`
- `dev_driver`
- `pevents`
- `pix_events`
- `rmv`
- `radeon_gpu_detective`

Vendored CMake files may be rewritten. Expected changes include:

- removing upstream `FetchContent` or download steps
- fixing include paths for the flattened layout
- disabling vendor warning noise with `nwb_disable_vendor_warnings(<target>)`
- forcing static library builds when runtime DLL deployment is not intended
- linking against shared top-level dependency targets instead of compiling duplicate sources

Every static C/C++ vendor library linked into an engine target must use `nwb_match_engine_runtime(<target>)`. The helper applies the engine's custom lowercase configuration mapping (`dbg`, `opt`, `fin`): it selects the matching CRT on Windows and supplies the matching `_DEBUG`/`NDEBUG` definition without forcing the rest of the engine compile policy (such as warning, RTTI, or exception flags) onto vendor code. It is target-guarded so platform-specific vendors can remain in the common registration list safely.

Vulkan-Headers is a separate header-only package, registered before `volk` and exposed as `nwb::vulkan_headers`. The supported Vulkan SDK 1.4.350.1 header subset now lives in `3rd_parties/vulkan_headers`; it contains the `vulkan/` platform/core headers and `vk_video/` codec headers needed by the Windows and Linux (Xlib/Wayland) builds. `nwb::volk` contains only the Volk loader sources and links `nwb::vulkan_headers` publicly, so downstream loader users receive the same canonical headers without retaining a second bundled copy.

The engine-facing static targets currently covered by this policy are:

- `gtest`
- `nwb_vendor_imgui`
- `nwb_vendor_volk`
- `nwb_vendor_ufbx`
- `nwb_vendor_curl`
- `nwb_vendor_microhttpd`
- `nwb_vendor_miniz`

The RGD stack currently aligns these static targets with the engine runtime settings:

- `amdrdf`
- `zstd`
- `system_info`
- `isa_decoder`
- `ComgrUtils`
- `pix_events_decoder`
- `RmvParser`
- `RmvBackend`
- `rgd_backend`

## Current Package Set

Current top-level package directories and versions from `nwb_update.txt` on `main`:

| Package | Version | Updated |
| --- | --- | --- |
| `CLI11` | `2.7.2 (tag v2.7.2, commit 919ce47dad39520a6e9a695d3e2d222c6920a445)` | `2026-08-04T16:18:30Z` |
| `VulkanMemoryAllocator` | `3.4.0` | `2026-06-20T15:40:47Z` |
| `aftermath` | `2026.3.0.26197 (GFSDK_Aftermath_Version_API 0x21B, API 2.27)` | `2026-08-04T16:18:30Z` |
| `basis_universal` | `2.50 (commit 9bebe16726b3a61c8c213eeee3b7cffb462ef34e)` | `2026-08-11T16:09:16Z` |
| `comgr` | `AMD_COMGR_INTERFACE_VERSION 3.0 (COMGR windows build 93)` | `2026-06-23T16:02:45Z` |
| `comgr_utils` | `rdts-2026-06-11 (commit c99b131128d50bca3d76f0a4cde7993cfc947741)` | `2026-06-23T16:02:45Z` |
| `curl` | `8.21.0` | `2026-07-14T16:03:35Z` |
| `cxxopts` | `3.3.1` | `2026-06-23T16:02:45Z` |
| `dev_driver` | `AMD GPUOpen DevDriver (rgdevents.h from RGD v1.6.3)` | `2026-06-23T16:02:45Z` |
| `googletest` | `1.17.0` | `2026-06-23T16:02:45Z` |
| `imgui` | `1.92.9b (tag v1.92.9b, commit f1cc2ae15e53a861a874c3034aae6798fde194ab)` | `2026-08-04T16:18:30Z` |
| `isa_spec_manager` | `1.2.0` | `2026-06-23T16:02:45Z` |
| `libmicrohttpd` | `1.0.9` | `2026-08-04T16:18:30Z` |
| `miniz` | `3.1.2 (MZ_VERSION macro 11.3.2)` | `2026-07-14T16:03:35Z` |
| `nlohmann_json` | `3.12.0` | `2026-07-14T16:03:35Z` |
| `oneTBB` | `2023.1.0 (tag v2023.1.0, commit 3046c8b0c29df995980003ea24f4d78c80ec0c8d)` | `2026-08-04T16:18:30Z` |
| `pevents` | `1.22.11` | `2026-06-23T16:02:45Z` |
| `pix_events` | `commit b0caa735f8510f4ff60c29ef1c88101620defc5e (PIX3BLOB v2)` | `2026-08-04T16:18:30Z` |
| `qoi` | `Basis Universal snapshot 9bebe16726b3a61c8c213eeee3b7cffb462ef34e` | `2026-08-01T14:10:30Z` |
| `radeon_gpu_detective` | `1.6.3.0` | `2026-07-14T16:03:35Z` |
| `rapidjson` | `1.1.0 (bundled system_info_utils snapshot)` | `2026-06-20T15:40:47Z` |
| `rdf` | `1.4.2 (RDF_INTERFACE_VERSION 1.4)` | `2026-06-20T15:40:47Z` |
| `rmv` | `1.15` | `2026-06-23T16:02:45Z` |
| `system_info_utils` | `2.3` | `2026-06-23T16:02:45Z` |
| `tinydds` | `Basis Universal snapshot 9bebe16726b3a61c8c213eeee3b7cffb462ef34e` | `2026-08-01T14:10:30Z` |
| `tinyexr` | `Basis Universal snapshot 9bebe16726b3a61c8c213eeee3b7cffb462ef34e` | `2026-08-01T14:10:30Z` |
| `tinyxml2` | `11.0.0` | `2026-06-23T16:02:45Z` |
| `tsl` | `robin-map 1.4.1` | `2026-07-14T16:03:35Z` |
| `ufbx` | `0.23.0` | `2026-07-14T16:03:35Z` |
| `vulkan_headers` | `vulkan-sdk-1.4.350.1 (VK_HEADER_VERSION 350; Vulkan 1.4.350)` | `2026-08-11T16:09:16Z` |
| `volk` | `1.4.350 (VOLK_HEADER_VERSION 350)` | `2026-08-11T16:09:16Z` |
| `wmi` | `1.0` | `2026-06-23T16:02:45Z` |
| `zlib` | `1.3.2.1-motley (commit e3dc0a85b7032e98380dec011bc8f2c2ee0d8fca)` | `2026-06-20T15:40:47Z` |
| `zstd` | `1.5.7` | `2026-06-23T16:02:45Z` |

The August 2026 main-branch vendor refresh updated CLI11, NVIDIA Nsight Aftermath, Dear ImGui, GNU libmicrohttpd, oneTBB, and PixEvents; the table above is generated from each package's `nwb_update.txt` metadata. The earlier `miniz` refresh remains at `3.1.2`: upstream 3.1.x is integrated as `miniz.c` plus the split `miniz_tdef`, `miniz_tinfl`, and `miniz_zip` sources/headers, with a local CMake template generating the static-build `miniz_export.h` into the binary tree. The earlier `curl` and `ufbx` refresh also remains in place: `curl` is a public-headers-plus-`lib/` import from the official release tarball, with generated autoconf `Makefile.in` files pruned and NWB-owned CMake integration kept local.

The current texture-converter refresh adds Basis Universal 2.50 as an offline static wrapper around only the encoder/transcoder sources required by `tex_conv`. Its bundled QOI, tinydds, and TinyEXR snapshots are lifted into the top-level package set, while the wrapper reuses the shared `miniz` and `zstd` packages. Optional OpenCL, ASTCENC, and Android ASTC-decompressor paths are disabled so the build remains offline and scoped to the converter. The NWB wrapper also applies its local C++20 compatibility patch for `basisu_astc_ldr_fencode.h`.

## Related Build Invariants

- The third-party tree is vendored and offline. Build steps should not fetch code from the network.
- Vendor targets should be quiet under the engine warning policy.
- Static C/C++ vendor targets linked into engine binaries must match the engine runtime and debug-macro configuration through `nwb_match_engine_runtime`.
- Shared dependencies such as `tinyxml2`, `zstd`, and `nlohmann_json` should be used from one top-level copy.
- Engine and smoke-test behavior should depend on explicit targets and metadata, not on hidden bundled copies.
