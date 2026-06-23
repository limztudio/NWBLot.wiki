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

For Windows-linked static libraries that feed engine targets, use `nwb_match_engine_runtime(<target>)` when CRT or `_ITERATOR_DEBUG_LEVEL` mismatches can occur. This applies the engine's custom lowercase configuration mapping (`dbg`, `opt`, `fin`) without forcing the rest of the engine compile policy onto vendor code.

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

Current top-level package directories are:

```text
CLI11
VulkanMemoryAllocator
aftermath
comgr
comgr_utils
curl
cxxopts
dev_driver
googletest
imgui
isa_spec_manager
libmicrohttpd
miniz
nlohmann_json
oneTBB
pevents
pix_events
radeon_gpu_detective
rapidjson
rdf
rmv
system_info_utils
tinyxml2
tsl
ufbx
volk
wmi
zlib
zstd
```

## Related Build Invariants

- The third-party tree is vendored and offline. Build steps should not fetch code from the network.
- Vendor targets should be quiet under the engine warning policy.
- Shared dependencies such as `tinyxml2`, `zstd`, and `nlohmann_json` should be used from one top-level copy.
- Engine and smoke-test behavior should depend on explicit targets and metadata, not on hidden bundled copies.
