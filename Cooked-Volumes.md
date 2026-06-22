# Cooked Volumes

NWBLot runtime assets are stored in cooked volume segments. The loader mounts the `graphics` volume from the runtime `res` directory and uses it as the binary source for typed assets.

## Why Volumes Exist

Volumes give the engine one runtime loading path for cooked assets:

- shader bytecode
- materials
- meshes
- skins
- skeletons
- models
- shader archive index records
- generated graphics/cook payloads

The runtime does not scan source asset directories. It reads virtual paths from a mounted volume.

## Build-Time Publication

The resource cooker writes a volume through staged publication:

1. gather cooked asset payloads
2. build a staged volume in a staging directory
3. write payload data and metadata
4. flush the staged volume
5. promote staged volume segments into the output directory
6. back up and restore existing segments if promotion fails

This avoids leaving partially written runtime assets in the final `res` directory when a cook fails midway.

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

Determinism is verified by the Linux convergence procedure (isolated two-root cooks), not by an automated in-tree byte-diff test. That procedure reports cook success separately from byte-level determinism, because a cook can succeed while still producing non-identical bytes — different failure modes that are easier to diagnose when tracked apart.
