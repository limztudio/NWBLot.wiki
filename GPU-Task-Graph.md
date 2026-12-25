# GPU task graph

A GPU task graph tells the engine which jobs can run together and which must wait. For example, lighting needs the result of the shadow pass. A texture upload for another object may be able to run at the same time.

A **task** is one piece of work. A **queue** is where the GPU receives commands. The scheduler can group several compatible tasks into one submission called a **packet**.

## Add a task

1. Give the task a name that will make sense in a GPU trace.
2. Import the buffers, images and other resources it uses. Include resources the shader finds through the [bindless heap](Bindless-Descriptor-Heap).
3. Mark each use as a read, a write or both. Specify the state the resource needs and the part the task touches.
4. Declare extra dependencies that the scheduler cannot infer from resource use. Include any work outside the graph that must finish first.
5. Supply the data needed to record the commands. Keep it valid through recording. Use graph-owned uploads for data that the caller might change or release.
6. If CPU state depends on the outcome, define what happens when the engine accepts or discards the work.

Built-in copies, uploads and clears declare their command needs. A custom recording task declares `s_CommandRequirements` or provides `CommandRequirements(payload)` if its needs depend on the input.

### Pick an operation

| Job | Graph call | What to check |
| --- | --- | --- |
| Send CPU data to a buffer | `addUploadBufferTask` | Own a copy of the bytes until recording is safe. |
| Copy between buffers | `addCopyBufferTask` | Declare the source and destination ranges. |
| Read a texture on the CPU | `addReadbackTextureTask` | Wait for GPU completion before using the returned data. |
| Build ray tracing structures | `addBuildBlasTask` and `addBuildTlasTask` | Order geometry writes before the build and the build before the trace. |
| Use work from outside this graph | `importExternalCompletion` | Supply a GPU submission token, host-signal token, or CPU task handle. For a CPU handle, select whether it gates recording or execution. Ownership handoffs require a matching source-queue submission token. |

An import or task call can fail. Check the returned `Expected` before using its ID. Use the typed imports to keep the resource objects alive during recording. For a shader that chooses an image by index, include every image that index can select in its declared resource set.

### Write a recording callback

`addPayloadTask` moves the data for one task into the graph. `addPreparedPayloadTask` also moves the supplied payload. Keep anything it borrows alive through the callbacks that use it. A member payload supplies `commandRequirements() const` and `record(CommandList&, const GpuTaskRecordContext&) const`. The record method returns success or failure.

The [C++ task contract](https://github.com/limztudio/NWBLot/blob/main/core/task/gpu/task_contract.h) also supports a static `Record(const Payload&, const GpuTaskRecordContext&, CommandList&)`. Its last two arguments are in the opposite order from the member method.

Use `accepted(token)` to publish a submitted version of a resource. Use `discarded()` to release a pending version that never reached the queue. A successful recording alone cannot tell you which version the next frame should use.

## Example of a partial buffer write

This C++ declaration tells the scheduler that the task writes 128 bytes starting at byte 256.

```cpp
const GpuTaskResourceUse use{
    .resource = bufferResource,
    .range = GpuTaskResourceRange{ .bufferRange = BufferRange(256u, 128u) },
    .requiredState = ResourceStates::UnorderedAccess,
    .access = GpuTaskResourceAccess::Write,
};
```

A task that reads byte 300 must wait for this write. A task that only reads bytes 0 through 255 needs no wait for this range. Other dependencies still apply. Leave out the range if the task can use the whole buffer.

## How the scheduler runs the graph

`GpuTaskScheduler::scheduleGraph` checks dependencies and chooses queues that can run the commands. A device with one suitable graphics queue can run all compatible work there.

The compiler groups tasks into packets and adds barriers. A barrier makes earlier writes visible to later work. When dependent tasks use different queues, the consumer waits for the producer. An exclusive resource that moves between queue families also needs a release and an acquire. A resource shared across those families still needs the wait.

Recording can run on several CPU workers. Once recording starts, keep the graph and its declared resource sets fixed.

### Follow a handoff

Suppose a transfer queue uploads a mesh and a graphics queue draws it. On one physical queue, command order and the planned barriers can cover the dependency. On separate queues, the draw needs a wait. When an exclusive buffer crosses queue families, the transfer queue releases its range and the graphics queue acquires it. The acquire must match the released interval. If two consumers need separate parts, release separate ranges.

The scheduler tracks actual accepted resource states and ownership across frames. On a later submission to the same physical queue, an already accepted all-commands wait can cover an equal or lower value on the same device-owned producer timeline. The graph retains the dependency for validation and lifetime tracking. Inspect `inheritedTimelineWaitElisionCount` separately from duplicate-wait merges when reading submission statistics. Binary and external waits remain explicit.

Check the import, the range and the last accepted use when a problem appears only on the second frame. For a GPU physics example, see [Physics and simulation](Physics-and-Simulation).

## Handle failure

A submission can fail after the GPU has accepted earlier packets. Earlier work may still be running. Keep its resources alive and let recovery wait for those packets. Discard work that never reached the queue. After device recreation, rebuild the graph and its device resources.

`tryReset()` can refuse while compilation, recording, submission or discard callbacks still use the graph. Finish the attempt before changing its declarations or retrying it. For a standalone graph, call `graphics.standaloneGraph().submitStandaloneTaskGraph(declare, requiredTerminalQueue)`. Check the [submission result](https://github.com/limztudio/NWBLot/blob/main/core/graphics/runtime/standalone_service.h) before using its `QueueSubmissionToken`. The token identifies accepted work. GPU completion is the point at which it is safe to reuse storage that work still needs.

To test a new pass, check a single-queue plan and a plan with separate transfer and graphics queues. Then force a rejection before submission. Verify that the pending data is released and the visible version stays unchanged. Use the [CPU task scheduler](CPU-Task-Scheduler) to investigate recording delays separately from GPU waits.

See the [GPU task guide](https://github.com/limztudio/NWBLot/blob/main/core/task/gpu/README.md), [task API](https://github.com/limztudio/NWBLot/blob/main/core/task/gpu/task_graph.h) and [unit tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/task/gpu). For a full example, follow [Renderer Frame Flow](Renderer-Frame-Flow).
