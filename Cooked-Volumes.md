# Cooked Volumes

NWBLot runtime assets are stored in cooked volume segments. The loader mounts the `graphics` volume from the runtime `res` directory and uses it as the binary source for typed assets.

## Why Volumes Exist

Volumes give the engine one runtime loading path for cooked assets:

- shader bytecode
- materials
- textures
- meshes
- skins
- skeletons
- models
- shader archive index records
- generated graphics/cook payloads

The runtime does not scan source asset directories. It reads virtual paths from a mounted volume.

## Build-Time Publication

The resource cooker writes a volume through staged publication:

1. gather cooked asset payloads and cached object payload references into a pack manifest
2. build a staged volume in a staging directory
3. validate manifest identities and write payload data plus metadata
4. flush the staged volume
5. promote staged volume segments into the output directory
6. back up and restore existing segments if promotion fails

This avoids leaving partially written runtime assets in the final `res` directory when a cook fails midway.

## Filesystem Volume Domains

`core/filesystem` keeps the volume layers separate so runtime loading, low-level storage, and publication do not share one oversized interface:

- `volume_types.h` defines the shared mount and build descriptions.
- `volume_session.h` is the asset-facing session API. `load` mounts a runtime read-only volume, while `create`, `pushData`, and `flush` support a cook-write session and validate the virtual-path boundary.
- `volume_file_system.h` is the lower-level segment store. It owns the mounted segment list, metadata index, direct file operations, and compaction.
- `volume_build.h` provides `BuildVolume` for the all-in-memory case: write a supplied file map into an isolated staged volume, flush it, then publish it.
- `volume_staging.h` owns stage-directory cleanup plus staged-segment promotion, backup, and rollback behavior.

The graphics asset cooker uses the session and staging layers directly because a pack manifest can stream both in-memory payloads and validated object-cache payloads without first materializing one generic file map. The loader only needs the `VolumeSession` read path.

## Cook-Write Call Semantics

`VolumeSession` distinguishes immediate metadata publication from deferred metadata publication without deferring ownership of the payload bytes:

- `pushData` writes the payload and flushes the volume metadata for that write.
- `pushDataDeferred` copies the payload into the staged volume during the call, but postpones the metadata flush. Caller-owned or scratch-backed payload buffers therefore only need to remain valid until the call returns.
- `flush` compacts the staged file layout, writes the final metadata index, and trims unused trailing segments. A staged volume is not ready for promotion until this succeeds.

This lets cook workers reuse temporary serialization buffers while still batching metadata work before the staged volume is promoted.

## Pack Manifest And Object Cache

The graphics volume cook separates payload preparation from volume writing with `AssetVolumePackManifest`.

Manifest entries have two source kinds:

- `PayloadBytes`: bytes already held by the cook, with a size/hash identity.
- `ObjectFilePayload`: a content-addressed object file in the cook cache, with the same size/hash identity plus a cook-key hash.

Registry-backed typed assets use the object-cache path. Each serialized asset is written under:

```text
<cache>/<configuration>/objects/<asset-type-hash>/v2_<cook-key>__<payload-hash>__<payload-size>.nwbobj
```

The object file contains a small header followed by the serialized asset payload. The header records the asset type hash, payload size, payload hash, and cook-key hash. Repeated cooks reuse the same object path when the serialized bytes and cook key are unchanged; changed payloads produce a new object path. The volume writer reads the object file back, verifies the identity against the manifest entry, and only then pushes the payload into the staged volume.

Registry object writing runs per registry bucket through the cook worker thread pool. Each bucket produces its own manifest slice, then the volume cook merges the slices while enforcing unique virtual paths.

## Volume Segment Naming

Volume segment file names are derived from:

- volume name
- segment index
- stable hash naming

The loader does not need to know authored asset roots. It only needs the runtime resource mount directory and the volume name `graphics`.

## Runtime Mounting

The loader mounts the volume with:

```text
VolumeSession graphicsVolume(frame.projectObjectArena());
graphicsVolume.load("graphics", resourceMountDirectory);
```

On success, it creates a binary source backed by that session:

```text
readAssetBinary(virtualPath) -> graphicsVolume.loadData(virtualPath)
```

The asset manager then performs typed deserialization on those bytes.

## Virtual Paths

Components and assets store references by typed virtual path. Examples from Testbed include:

- `project/characters/female/model`
- `project/materials/mat_skinned_uv`
- `project/meshes/ground_plane/model`
- `project/materials/mat_white_opaque`

The virtual path is stable across runtime loading. It does not need to match a physical file path one-to-one after cooking.

## Asset Manager Flow

Runtime loading flow:

1. `AssetManager::loadSync(assetType, virtualPath, outAsset)`
2. `IAssetBinarySource::readAssetBinary(virtualPath, bytes)`
3. `VolumeSession::loadData(virtualPath, bytes)`
4. `AssetRegistry::deserializeAsset(assetType, virtualPath, bytes, outAsset)`
5. typed codec constructs and loads the asset

Async loading uses request IDs and `AssetLoadResult`, but the same binary-source and codec path applies.

The mounted volume is therefore only the byte source; type selection and object construction stay in the asset registry and codec layer:

```mermaid
flowchart LR
    Request["Typed asset request<br/>type + virtual path"]
    Manager["AssetManager"]
    Source["IAssetBinarySource"]
    Volume["VolumeSession<br/>graphics volume"]
    Registry["AssetRegistry"]
    Codec["Typed asset codec"]
    Asset["Loaded TypedAsset"]

    Request --> Manager --> Source --> Volume --> Source --> Manager --> Registry --> Codec --> Asset
```

## Cook Cache

The Testbed build writes cooker cache data under:

```text
__build_obj/asset_cache/<platform>/<arch>/<domain>
```

The cache is separate from the runtime `res` output. Runtime only consumes the cooked volume.

The cache can include registry object files. These are cook acceleration artifacts, not a runtime mount format.

## Determinism

Cook determinism matters because the same source roots should produce byte-identical cooked payloads when inputs and configuration are unchanged.

Important deterministic behaviors:

- stable virtual path keys
- stable metadata serialization
- sorted or canonical shader dependency handling
- deterministic shader variant naming
- deterministic typed material layout and packed bytes
- deterministic meshlet stream and skeleton serialization
- staged volume promotion
- stable registry object cache paths for unchanged serialized typed assets

Determinism is verified by the Linux convergence procedure (isolated two-root cooks), not by an automated in-tree byte-diff test. That procedure reports cook success separately from byte-level determinism, because a cook can succeed while still producing non-identical bytes — different failure modes that are easier to diagnose when tracked apart.
