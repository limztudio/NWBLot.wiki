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

## Handle failure

A submission can fail after the GPU has accepted earlier packets. Earlier work may still be running. Keep its resources alive and let recovery wait for those packets. Discard work that never reached the queue. After device recreation, rebuild the graph and its device resources.

See the [GPU task guide](https://github.com/limztudio/NWBLot/blob/main/core/task/gpu/README.md), [task API](https://github.com/limztudio/NWBLot/blob/main/core/task/gpu/task_graph.h) and [unit tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/task/gpu). For a full example, follow [Renderer Frame Flow](Renderer-Frame-Flow).
