# Filesystem

The engine reads assets by name. For example, Testbed asks for `project/scenes/main`. The filesystem finds the bytes for that name in the mounted `graphics` volume. A volume is a group of files that share one name and one set of access rules.

The project can use `ProjectRuntimeContext::filesystem` to read files. For a typed asset such as a model, use the asset manager. It picks the right reader for the asset.

## Choose a mount

`VolumeMountDesc` gives the volume a name, a directory and a use. Set `createIfMissing` if the caller may create a missing volume.

| Use | Typical job |
| --- | --- |
| `RuntimeReadOnly` | Load cooked assets or read the graphics pipeline cache. Writes fail. |
| `RuntimeReadWrite` | Save the pipeline cache. |
| `CookWrite` | Pack assets in a staging directory before publishing them. |

The [loader](Runtime-Boot) uses `VolumeFileSystem` by default. This stores a volume in one or more files called segments. See [Cooked volumes](Cooked-Volumes).

## Read bytes

For a range, call `readFile(path, offset, buffer, capacity)`. Check the result first, then use the number of bytes it returns. For a 100-byte file, the starting offset determines how many of the 20 requested bytes you get.

| Starting offset | Result |
| --- | --- |
| 90 | 10 bytes |
| 100 | Success with zero bytes |
| 101 | Failure |

Use `openFile` for repeated reads. Its cursor advances by the number of bytes read. A failed seek leaves the cursor in place. Stop using a cursor when its filesystem is unmounted, mounted again or destroyed.

If `visitWholeFile` lends you a view of the data, use it only inside the callback. If a view is unavailable, read into a buffer you own.

## Save changes

`writeFile` replaces the whole file. `writeFileDeferred` copies the data but may delay saving the file index. If a batch fails, earlier writes can still be pending.

Check `flush()` or `unmount()` before you report success. A failed unmount leaves the volume open so you can retry. Destroying the object releases resources without saving pending changes.

## Provide your own storage

Set `filesystemFactory` in [ConfigureProjectRuntime](Project-API). Return a fresh, unmounted filesystem for each request. `CreateFilesystem` mounts it and reports any error. Keep services used by the factory alive through graphics shutdown.

See the [filesystem interface](https://github.com/limztudio/NWBLot/blob/main/core/filesystem/filesystem.h) and [custom storage example](https://github.com/limztudio/NWBLot/blob/main/docs/filesystem.md).
