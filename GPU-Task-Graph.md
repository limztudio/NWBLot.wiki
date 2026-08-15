# GPU Task Graph

The renderer now uses `Core::GpuTaskGraph` as its bounded production scheduling architecture. It replaced the renderer-owned `FrameExecutionPlan` family: renderer code declares semantic work and resource requirements, while the graph compiler derives dependencies, physical-queue placement, native submission packets, and packet-boundary barriers.

The migration is accepted as the current renderer architecture. The broader redesign audit remains a conditional closeout because five recorded gaps—including complete graph ownership, broader recording/recovery proof, and target-hardware/performance evidence—are intentionally still open; see the [acceptance audit](https://github.com/limztudio/NWBLot/blob/main/docs/gpu_task_graph_redesign_acceptance.md) for the precise boundary.

## What A Task Declares

Each task has a stable identity and can declare:

- required queue capabilities and a preference/fallback policy;
- explicit task and external-completion dependencies;
- typed texture, buffer, acceleration-structure, pipeline, or conservative hazard-domain imports;
- resource reads/writes, required states, and queue-sharing policy;
- scheduling hints such as overlap preference, queue-crossing avoidance, and an explicit submission boundary.

Typed imports retain the engine resources and pipelines through native recording. Graph-owned copy, upload, and clear helpers retain immutable CPU upload blobs before recording, so caller-owned setup data cannot be mutated out from under an asynchronous packet.

## Compile, Record, Submit

The graph is deliberately split into stages:

~~~mermaid
flowchart LR
    Declare["Declare semantic tasks<br/>and resource uses"]
    Analyze["Analyze explicit and<br/>inferred hazards"]
    Compile["Assign physical queues<br/>form packets and barriers"]
    Record["Record native packets<br/>by ready frontier"]
    Submit["Submit in compiler order<br/>with accepted waits"]
    Outcome["Accept callbacks<br/>or discard and recover"]

    Declare --> Analyze --> Compile --> Record --> Submit --> Outcome
~~~

`GpuTaskGraphCompiler` analyzes explicit dependencies and resource hazards, then assigns compatible **physical** queues deterministically. It forms compatible tasks into packets, emits state transitions and cross-family ownership transfers at packet boundaries, and exposes compiler-derived packet ranges for integrations that need intentional late tails.

`GpuNativePacketRecorder` records ordinary native command-list work. Independent packets may opt into ready-frontier recording in parallel, but submission remains in deterministic compiler order. `GpuTaskGraphSubmitter` converts packet and external-completion dependencies into queue timeline waits. `GpuGraphSubmissionTransaction` tracks only accepted packets; callbacks commit CPU-visible state only after the relevant packet is accepted, while rejected work is discarded and can route recovery through a graph-owned tail.

## Queues And Ownership

Tasks request capabilities rather than a renderer-wide lane. The compiler can route suitable work to Graphics, Compute, or Transfer queues and falls back only when the task permits it. Queue assignment uses actual physical-queue identity:

- A device may expose an auxiliary Graphics queue. Only tasks that explicitly opt in can use same-class balancing; same-family movement still needs a timeline dependency, but not a Vulkan queue-family ownership transfer.
- Across distinct queue families, the graph generates the execution wait and paired ownership handoff for exclusive resources.
- Concurrently shared resources remain concurrent. The graph preserves their sharing contract instead of inventing an ownership transfer.

The older `RenderLane` API remains as an RHI compatibility facade for non-graph callers; it is not the renderer's scheduling model.

## Renderer Integration

`RendererSystem` builds one shared deferred graph covering shadow preparation, the deferred prefix, material/CSG work, AVBOIT, shadow visibility, caustics, surfel GI, deferred lighting, composite, presentation, optional history/readback tails, and failure recovery. The exact packet count and queue route come from the compiled graph, not a fixed renderer packet ladder.

Where the hardware has no dedicated Compute or Transfer queue, compatible work can resolve to the primary Graphics queue. With dedicated queues, the compiler preserves declared dependencies while allowing independent work to overlap. Presentation contributors can append the final Graphics overlay/presentation work through the graph before the terminal presentation packet is compiled.

Normal renderer resource transitions and standard buffer/texture uploads are graph-owned. Narrow direct-native paths remain only for compatibility callers or operations that do not yet have a declaration-safe task.

## Recording And Capture

Native recording is the ordinary runtime path. Command IR capture, validation, replay, and the direct-Vulkan `CopyBuffer` lowerer are opt-in developer tooling; they do not replace normal renderer recording.

Recorded graph and transaction state is device-generation-bound. A device reset releases old packet resources and requires a fresh compile/record cycle before submission on the replacement device.

## Validation

The focused `nwb_graphics_task_graph_tests` suite covers graph analysis, queue assignment, packetization, barriers, recording frontiers, generation safety, recovery, and same-class routing. The Vulkan descriptor-buffer smoke suite covers real packet recording/submission and topology-gated Compute/Transfer paths. The `command-ir` and `transfer-queue` A/B launchers exercise optional tooling and real dedicated-Transfer behavior separately.

See [Build and Verification](Build-and-Verification) for commands, [Renderer Frame Flow](Renderer-Frame-Flow) for frame behavior, and [Diagnostics and Telemetry](Diagnostics-and-Telemetry) for packet timing.
