# Rules and error checks

These checks help you find where a problem starts. Use [logs and measurements](Diagnostics-and-Telemetry) to collect the evidence.

## Did the call succeed?

A function that can fail may return `Expected<T, E>`. Check for success before reading the value. On failure, pass the error to the caller or explain what failed.

For example, a file check can succeed and say that a file is absent. That differs from a check that failed because the directory could not be read.

| Result | Meaning |
| --- | --- |
| `Expected<b8, E>` holds `true` | The check ran and the answer is yes. |
| `Expected<b8, E>` holds `false` | The check ran and the answer is no. |
| The result holds an error | The check could not give an answer. |

Use `MakeUnexpected(error)` to return an error. Keep details such as the file path or the device feature that failed. See [values and errors](https://github.com/limztudio/NWBLot/blob/main/docs/expected_results.md).

### Forward an error without losing the cause

Here is a C++ example using [the numeric parser](https://github.com/limztudio/NWBLot/blob/main/global/numeric_text.h). The caller needs a positive count. Invalid text and zero both fail this request.

```cpp
Expected<u64> ParsePositiveCount(const AStringView text)noexcept{
    const auto count = ParseU64(text);
    if(!count)
        return MakeUnexpected(count.error());
    if(*count == 0u)
        return MakeUnexpected(Failure{});
    return *count;
}
```

The parser's failure travels back to the caller. The zero check belongs here because this function knows the count must be positive. Use a domain error type when the caller needs to distinguish several reasons. Log the error where you can name the file, object or operation that failed.

## Who owns the data?

A borrowed view points to data that another object owns. If you pass a view to a task, keep that owner alive until the task finishes. Check what happens when startup fails or a frame ends early.

- For [CPU tasks](CPU-Task-Scheduler), check that the caller waits for work that uses its local data.
- For [GPU tasks](GPU-Task-Graph), list the buffers and images each task reads or writes. Wait for the GPU to finish using a resource before reusing its storage.
- For a [descriptor slot](Bindless-Descriptor-Heap), keep its contents valid while a submitted draw can still read them.

## Do both sides agree on the data?

The CPU and shader must agree on field order, size, and alignment. Share the record in [ADHD](ADHD-Language) when possible. If a shader or material layout changes, build the program and cook its assets together. A successful compile only checks part of this path.

For a missing material, trace the name from the entity to the material file. Check the shader it selects. Then check whether the [asset pipeline](Asset-Pipeline) included that shader in the volume the app opened.

### Check the byte layout

Inspect the bytes the pass actually sends. A raw buffer uses its stated byte stride. For example, with a stride of 32 bytes the third record starts at byte 64. A field 12 bytes into that record starts at byte 76. For a structured or constant buffer, check the compiled layout and the host record together.

| Example | Expected size | What is inside |
| --- | ---: | --- |
| `NwbSurfelConstants` | 80 bytes | Twenty 32-bit fields for the [GI](Global-Illumination) passes, including two touched-bucket slots and two reserved words |
| [Reflection](Reflections) temporal push constants | 48 bytes | Three texture handles, two buffer handles, and seven 32-bit values |
| [Skinning](Mesh-Model-and-Skinning) deformation push constants | 64 bytes | Twelve buffer handles and four 32-bit values |

A size check can pass when two fields have swapped places. Verify individual offsets, the allocation, the upload length and the range the pipeline exposes to the shader. The [payload guide](https://github.com/limztudio/NWBLot/blob/main/docs/gpu_payload_packing.md) lists more examples.

## Did the test exercise the feature?

Read the test output and confirm the scene loaded. Check which device and effect path ran. A window opening proves little about whether a particular shader produced the right image.

Use [Build and verification](Build-and-Verification) for test commands. When a test skips, look for the missing requirement before treating the feature as verified.

### Follow a failed frame

A graph task can be prepared, recorded, submitted and completed at different times. If a later submission fails, earlier work can still be running. Keep the resources that work uses. Check whether the renderer accepted the result before using it again.

For example, the [ray scene](Ray-Tracing) can prepare an update for a moving object. Recording the build alone does not establish that the next frame can use the new geometry. Compare the accepted revision with the current pose before investigating a stale shadow.
