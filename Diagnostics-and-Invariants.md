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

## Who owns the data?

A borrowed view points to data that another object owns. If you pass a view to a task, keep that owner alive until the task finishes. Check what happens when startup fails or a frame ends early.

- For [CPU tasks](CPU-Task-Scheduler), check that the caller waits for work that uses its local data.
- For [GPU tasks](GPU-Task-Graph), list the buffers and images each task reads or writes. Wait for the GPU to finish using a resource before reusing its storage.
- For a [descriptor slot](Bindless-Descriptor-Heap), keep its contents valid while a submitted draw can still read them.

## Do both sides agree on the data?

The CPU and shader must agree on field order, size, and alignment. Share the record in [ADHD](ADHD-Language) when possible. If a shader or material layout changes, build the program and cook its assets together. A successful compile only checks part of this path.

For a missing material, trace the name from the entity to the material file. Check the shader it selects. Then check whether the [asset pipeline](Asset-Pipeline) included that shader in the volume the app opened.

## Did the test exercise the feature?

Read the test output and confirm the scene loaded. Check which device and effect path ran. A window opening proves little about whether a particular shader produced the right image.

Use [Build and verification](Build-and-Verification) for test commands. When a test skips, look for the missing requirement before treating the feature as verified.
