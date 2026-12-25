# Filesystem

The engine reads assets by name. For example, Testbed asks for `project/scenes/main`. The filesystem finds the bytes for that name in the mounted `graphics` volume. A volume is a group of files that share one name and one set of access rules.

A subsystem can borrow the mounted filesystem through its `RuntimeContext`. For a typed asset such as a model, use the asset manager. It picks the right reader for the asset.

## Choose a mount

`VolumeMountDesc` gives the volume a name, a directory and a use. Set `createIfMissing` if the caller may create a missing volume.

| Use | Typical job |
| --- | --- |
| `RuntimeReadOnly` | Load cooked assets or read the graphics pipeline cache. Writes fail. |
| `RuntimeReadWrite` | Save the pipeline cache. |
| `CookWrite` | Pack assets in a staging directory before publishing them. |

Testbed links the volume provider. The [loader](Runtime-Boot) uses the provider registered by the running executable. The volume provider stores a volume in one or more files called segments. See [Cooked volumes](Cooked-Volumes).

## Read bytes

For a range, call `readFile(path, offset, capacity, buffer)`. Check the result first, then use the number of bytes it returns. For a 100-byte file, the starting offset determines how many of the 20 requested bytes you get.

| Starting offset | Result |
| --- | --- |
| 90 | 10 bytes |
| 100 | Success with zero bytes |
| 101 | Failure |

The ranged overload takes the size before the destination. The cursor overload takes the destination before the size. The full-file container helper delegates to `readWholeFile`. This C++ helper reads a complete header. A short read fails this check even if the storage call succeeded.

```cpp
bool readHeader(const Core::Filesystem::IFilesystem& files, const Name& path) {
    u8 header[16]{};
    const auto bytes = files.readFile(path, 0u, sizeof(header), header);
    return bytes && *bytes == sizeof(header);
}
```

For a whole file, `readFile(path, byteContainer)` sizes the container and checks the count. A failure clears it. `fileSize(path)` can succeed with a size of zero.

Use `openFile` for repeated reads. Its cursor advances by the number of bytes read. A failed seek leaves the cursor in place. Stop using a cursor when its filesystem is unmounted, mounted again or destroyed.

For cursor reads, use `readFile(cursor, buffer, capacity)`. A seek can start from `Begin`, `Current` or `End`. The result must fall between zero and the end of the file, inclusive. Give each reader its own cursor or lock a shared one. `closeFile` clears it.

If `visitWholeFile` lends you a view of the data, use it only inside the callback. If a view is unavailable, read into a buffer you own.

An empty result from `visitWholeFile` means the backend cannot lend a view. A result that contains `false` means the read or visitor failed. A read-only volume can lend a view of a file that fits in one mapped segment.

## Save changes

`writeFile` replaces the whole file. `writeFileDeferred` copies the data but may delay saving the file index. If a batch fails, earlier writes can still be pending.

Check `flush()` or `unmount()` before you report success. A failed unmount leaves the volume open so you can retry. Destroying the object releases resources without saving pending changes.

You can reuse the source bytes after a write returns. To store an empty file, pass a null pointer and a byte count of zero. `writeFilesDeferred(Span<const DeferredWriteItem>)` can save several files under one lock. If the batch fails, check what was written before deciding whether to publish it.

Give each writable volume a single owner. Two processes or two filesystem objects have separate locks. Use an empty staging directory for a [cook](Asset-Pipeline) and publish it only after finalization succeeds. `createIfMissing` allows a missing volume to be created. The default provider can recreate an invalid disposable graphics cache.

## Provide your own storage

Register the runtime factories with `registration FilesystemProvider(...)` in the project’s linked filesystem package. Return a fresh, unmounted filesystem for each request. `CreateFilesystem` mounts it and reports errors. The registration can also supply a separate pipeline-cache factory and existence probe. Keep any services used by the factories alive through graphics shutdown.

The factory receives an arena and a `VolumeMountDesc`. Branch on `volumeName` and `usage`. For example, a custom backend can serve `graphics` from a patch store and use the local volume backend for a writable pipeline cache. A failed factory call or null result fails the mount. The loader will not silently select a second backend.

Use the builder's `Name` keys to find assets. Optimized builds may omit the original text. A remote backend needs its own map from key to location. Reads must return complete results synchronously and support independent callers. If your backend reads size and data separately, prevent replacement between the two calls.

Test empty files, short reads, an invalid seek, a rejected read-only write, and a failed flush followed by a retry. The [storage tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/filesystem) and [filesystem factory](https://github.com/limztudio/NWBLot/blob/main/core/filesystem/factory.cpp) show the boundaries to check.

See the [filesystem interface](https://github.com/limztudio/NWBLot/blob/main/core/filesystem/filesystem.h) and [custom storage example](https://github.com/limztudio/NWBLot/blob/main/docs/filesystem.md).
