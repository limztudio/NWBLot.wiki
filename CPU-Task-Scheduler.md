# CPU task scheduler

A CPU task is a piece of work that the engine can run when its inputs are ready. For example, two tasks can update different groups of objects. A third task can wait for both groups before it builds a list of visible objects.

`Core::Frame` owns one `CpuTaskScheduler`. The project, graphics runtime and ECS worlds share its workers. Each uses a `CpuTaskScope` to keep track of its own work.

## Submit work

1. Choose the scope that owns the data. For project work, use `ProjectRuntimeContext::tasks`. A world has its own scope.
2. Call `submit()` and check the result. A successful call gives you a task handle. A failure gives you a `CpuTaskAdmissionError`.
3. Pass handles as dependencies when a task needs another task's output. Both tasks must use the same scheduler.
4. Wait for the work before releasing its inputs. A task finishes after its callback, its child tasks and the cleanup of captured objects all finish.

For many small items, use `parallelFor()` to divide a range into batches. In ADHD, use `parallel_for` with `View::eachRange` to split work across entities.

## Choose where and when to run

| Option | How to use it |
| --- | --- |
| Cost | `Heavy` prefers faster cores. `Light` prefers efficient cores. `Any` allows either. Other workers can help when needed. |
| Priority | Choose `Critical`, `Normal` or `Background`. Priority helps select the next task. A running callback keeps its turn. |
| Target | Use `Worker` for general work. `MainThread` must run on the thread that created the scheduler. |

The frame runs queued main-thread tasks before the project update. If you configure zero workers, the owner must run tasks through a scheduler wait or `pumpMainThread()`. Blocking on an unrelated event can stall the queue.

## Wait and cancel safely

- Stop other threads from submitting new work before you destroy a scope. `wait()` only covers work the scheduler has accepted.
- Avoid circular waits. A child cannot wait for its parent because the parent needs the child to finish.
- To cancel one scope, call `cancel()` and then `wait()`. Reserve `drain()` for terminal cleanup. It stops new work across the shared scheduler.
- A CPU task can submit commands while the GPU is still busy. Check [GPU completion](GPU-Task-Graph) before freeing graphics resources.

## Trace a delay

Enable CPU timing and give tasks names with `registerProfileLabel()`. Compare time spent waiting in the queue with time spent running. See [Diagnostics and telemetry](Diagnostics-and-Telemetry), the [scheduler API](https://github.com/limztudio/NWBLot/blob/main/core/task/cpu/scheduler.h) and the [scheduling guide](https://github.com/limztudio/NWBLot/blob/main/docs/cpu_task_scheduler.md).
