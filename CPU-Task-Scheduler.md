# CPU task scheduler

A CPU task is a piece of work that the engine can run when its inputs are ready. For example, two tasks can update different groups of objects. A third task can wait for both groups before it builds a list of visible objects.

`Core::Frame` owns one `CpuTaskScheduler`. The project, graphics runtime and ECS worlds share its workers. Each uses a `CpuTaskScope` to keep track of its own work.

## Submit work

1. In C++, choose the scope that owns the data. For project work, use `ProjectRuntimeContext::tasks`. A world has its own scope.
2. Call `submit()` and check the result. A successful call gives you a task handle. A failure gives you a `CpuTaskAdmissionError`.
3. Pass handles as dependencies when a task needs another task's output. Both tasks must use the same scheduler.
4. Wait for the work before releasing its inputs. A task finishes after its callback, its child tasks and the cleanup of captured objects all finish.

In C++, `parallelFor()` divides a range into batches. ADHD uses `parallel`, `parallel_for`, and `wait` for scheduling. Inside `parallel_for`, use `view.eachRange(...)` to split work across entities.

### Example with two producers

In C++, include `<core/task/cpu/scheduler.h>` and link `nwb_cpu_task`. Here `scheduler` is the shared scheduler. Each update writes to its own group. The last task can read both groups.

```cpp
Core::CpuTaskScope work(scheduler);
const Core::CpuTaskHandle inputs[] = {
    work.submitChecked([&] { updateGroup(0); }),
    work.submitChecked([&] { updateGroup(1); }),
};
const auto visible = work.submitChecked([&] { buildVisibleList(); }, {}, inputs, 2u);
scheduler.wait(visible);
```

The checked calls throw if the scheduler rejects a task. Use `submit()` to handle rejection locally. Check the result before you give its handle to another task. If a later submission fails, join any work already accepted before releasing its data.

A handle can cross scopes on the same scheduler. It includes a generation number so it still identifies completed work when the scheduler reuses a slot. A task submitted from a callback normally becomes its child. If a child uses a reference to a local variable in that callback, join the child before the variable goes out of scope.

A C++ task stores its callable in 384 bytes of inline storage. The callable must fit that space and alignment. Moving and destroying it must be safe without throwing. For a large data set, keep the data in an owner and capture a small handle. Keep the owner alive through the join.

### Divide a loop

`work.parallelFor(0u, count, 64u, visit)` calls `visit(index)` once per index in `[0, count)` for a successful run without cancellation. The grain size guides how the scheduler groups indices. Use larger groups for cheap operations. Use smaller groups if some items take much longer than others.

The call joins its work before returning. Check its result. An empty range or an already canceled scope can succeed without calling `visit`. Keep shared output preallocated and give each index a separate slot.

## Choose where and when to run

| Option | How to use it |
| --- | --- |
| Cost | `Heavy` prefers faster cores. `Light` prefers efficient cores. `Any` allows either. Other workers can help when needed. |
| Priority | Choose `Critical`, `Normal` or `Background`. Priority helps select the next task. A running callback keeps its turn. |
| Target | Use `Worker` for general work. `MainThread` must run on the thread that created the scheduler. |

`CpuTaskSchedulerConfig` uses the available logical processors and reserves one by default. Set `reservedThreadCount` to change this allowance. An explicit worker count takes precedence. An external thread can submit work and wait for it. Waiting on that thread does not add another worker.

The frame runs queued main-thread tasks before the project update. With zero native workers, a thread inside a cooperative scheduler wait can execute eligible worker tasks. The scheduler owner can also run eligible tasks in `pumpMainThread()`. Only the owner can run `MainThread` tasks. Blocking on an unrelated event can stall the queue.

## Wait and cancel safely

- Stop other threads from submitting new work before you destroy a scope. `wait()` only covers work the scheduler has accepted.
- Avoid circular waits. A child cannot wait for its parent because the parent needs the child to finish.
- To cancel one scope, call `cancel()` and then `wait()`. Reserve `drain()` for terminal cleanup. It stops new work across the shared scheduler.
- A CPU task can submit commands while the GPU is still busy. Check [GPU completion](GPU-Task-Graph) before freeing graphics resources.

## Trace a delay

For a stalled frame, first check whether the owner is pumping main-thread work. Then look for a dependency that leads back to the waiting task. A producer can also run late if it spends time waiting for its own children. In an [ECS update](Runtime-and-ECS), check which systems write the same component type.

The [CPU task tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/task/cpu) cover dependency order, joins and cancellation. Exercise a new loop with zero workers and with one worker to catch assumptions about spare workers.

Enable CPU timing and give tasks names with `registerProfileLabel()`. Compare time spent waiting in the queue with time spent running. See [Diagnostics and telemetry](Diagnostics-and-Telemetry), the [scheduler API](https://github.com/limztudio/NWBLot/blob/main/core/task/cpu/scheduler.h) and the [scheduling guide](https://github.com/limztudio/NWBLot/blob/main/docs/cpu_task_scheduler.md).
