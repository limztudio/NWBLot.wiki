# GPU Task Graph

The renderer now uses `Core::GpuTaskGraph` as its bounded production scheduling architecture. It replaced the renderer-owned `FrameExecutionPlan` family: renderer code declares semantic work and resource requirements, while the graph compiler derives dependencies, physical-queue placement, native submission packets, and packet-boundary barriers.

The migration is accepted as the current renderer architecture. The broader redesign audit is a conditional closeout, not strict final architecture acceptance: five gaps remain around end-to-end physical-queue policy, complete graph ownership, recording/recovery coverage, parallel-recording scope, and parity/performance evidence. See the [acceptance audit](https://github.com/limztudio/NWBLot/blob/main/docs/gpu_task_graph_redesign_acceptance.md) for the precise boundary.

## What A Task Declares

Each task has a stable identity and can declare:

- required queue capabilities and a preference/fallback policy;
- explicit task and external-completion dependencies;
- typed texture, buffer, acceleration-structure, pipeline, or conservative hazard-domain imports;
- resource reads/writes, required states, and queue-sharing policy;
- frozen exact resource sets for prepared material and trace work where the renderer must prove its geometry and sampled-image access;
- scheduling hints such as overlap preference, queue-crossing avoidance, and an explicit submission boundary.

Typed imports retain the engine resources and pipelines through native recording. Graph-owned copy, upload, and clear helpers retain immutable CPU upload blobs before recording, so caller-owned setup data cannot be mutated out from under an asynchronous packet. Prepared raster-material paths fail graph construction when they cannot declare their frozen geometry and sampled-image sets, rather than recording untracked bindless accesses.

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

`GpuNativePacketRecorder` records ordinary native command-list work. Independent packets may opt into ready-frontier recording in parallel; eligible workers use isolated state snapshots and worker-affined command-buffer leases from per-queue pool shards. Submission remains in deterministic compiler order. `GpuTaskGraphSubmitter` converts packet and external-completion dependencies into queue timeline waits. `GpuGraphSubmissionTransaction` tracks only accepted packets; callbacks commit CPU-visible state only after the relevant packet is accepted, while rejected work is discarded and can route recovery through a graph-owned tail.

## Queues And Ownership

Tasks request capabilities rather than a renderer-wide lane. The compiler can route suitable work to Graphics, Compute, or Transfer queues and falls back only when the task permits it. Queue assignment uses actual physical-queue identity:

- A device can register auxiliary physical queues for active Graphics, dedicated Compute, and dedicated Transfer families. Only tasks that explicitly opt in can use same-class balancing; same-family movement still needs an exact timeline dependency, but not a Vulkan queue-family ownership transfer.
- A cross-family same-class route also needs explicit opt-in and a compatible resource-sharing contract. For exclusive resources the graph generates the execution wait and paired ownership handoff.
- Concurrently shared resources remain concurrent. The graph preserves their sharing contract instead of inventing an ownership transfer.
- Windowed presentation is deliberately primary-Graphics-only. An auxiliary queue cannot become the presentation terminal until a future swap-chain sharing contract explicitly permits it.

The older `RenderLane` API remains as an RHI compatibility facade for non-graph callers; it is not the renderer's scheduling model.

The current bounded same-class adopters are large setup uploads, multi-subresource texture batches, ImGui uploads, and the graph-owned Shadow Visibility, Software Caustics, Surfel GI, Hardware Caustics, and split AVBOIT chains. Where their resource contracts permit it, the first three can use a cross-family producer while preserving their primary-queue completion boundary. Shadow Visibility, Software Caustics, Surfel GI, and Hardware Caustics opt into the device-wide cross-family route through their direct successors. AVBOIT's Compute-only Depth-Warp and Integration packets also opt in; its Graphics raster and interleaving packets remain primary-Graphics. Concurrently shared resources retain their declared sharing families, while the compiler emits paired ownership transfers for exclusive crossings.

## Renderer Integration

`RendererSystem` builds one shared deferred graph covering shadow preparation, the deferred prefix, material/CSG work, AVBOIT, shadow visibility, caustics, surfel GI, deferred lighting, composite, presentation, optional history/readback tails, and failure recovery. The exact packet count and queue route come from the compiled graph, not a fixed renderer packet ladder.

Where the hardware has no dedicated Compute or Transfer queue, compatible work can resolve to the primary Graphics queue. With dedicated queues, the compiler preserves declared dependencies while allowing independent work to overlap. Presentation contributors can append the final Graphics overlay/presentation work through the graph before the terminal presentation packet is compiled.

Normal graph-owned state, timing, acceptance, and recovery paths resolve from semantic task identities instead of renderer-maintained packet tables. Compiler packet identity remains for narrow compatibility boundaries and the exact presentation signal.

### Native Compatibility Boundaries

Normal prepared-frame resource updates and state retirement are graph-owned, including deferred scene and bindless-selector state, AVBOIT material/CSG streams, and ray-effect material-context, caustic-emission, surfel-constant, and shadow-batch setup. Direct native work is limited to a reviewed compatibility allowlist:

- six stale hybrid HW-to-SW material/scene rebuild-or-restore writes;
- one adaptive-shadow diagnostic readback copy when no frozen graph primitive plan is available; and
- one last-resort ImGui direct raster submission after both standalone graph attempts reject.

Renderer contract tests lock this boundary, so a new normal-path native writer must be graph-owned or explicitly reviewed.

## Recording And Capture

Native recording is the ordinary runtime path. Command IR capture, validation, replay, and the direct-Vulkan `CopyBuffer` lowerer are opt-in developer tooling; they do not replace normal renderer recording.

Recorded graph and transaction state is device-generation-bound. A device reset releases old packet resources and requires a fresh compile/record cycle before submission on the replacement device.

## Validation

The focused `nwb_graphics_task_graph_tests` suite covers graph analysis, queue assignment, packetization, barriers, recording frontiers, generation safety, recovery, and same-class routing. The Vulkan descriptor-buffer smoke suite covers real packet recording/submission, including topology-gated same-class and Compute/Transfer paths. The `command-ir` and `transfer-queue` A/B launchers exercise optional tooling and real dedicated-Transfer behavior separately.

### Dedicated-Transfer Evidence Status

Dedicated-Transfer setup-upload performance remains an evidence waiver, not a passed performance claim. On the available AMD BC-250 (RADV GFX1013), `python launcher.py transfer-queue` completed its Graphics control and then returned the intentional `77 dedicated_transfer_family_unavailable` skip because the adapter has no distinct Transfer-only family. Public setup uploads retain their automatic valid Graphics/Compute fallback; that fallback is not presented as Transfer evidence and does not change the default routing policy.

To close the waiver, run the buffer and texture variants on one adapter with a distinct Transfer-only family, compare explicit-Graphics with automatic Transfer-preferred routing, verify the producer/readiness topology, and retain validation, JSON/trace, and external GPU-profiler copy-engine/bandwidth evidence.

## Current Acceptance Boundary

The graph is the production scheduling architecture, but the audit is not a claim of finished redesign work. Normal prepared-frame graph ownership is bounded and enforced; the named compatibility and availability fallbacks remain deliberately outside that route. Strict final acceptance still requires resolving the remaining physical-queue policy and target-scene evidence, completing the reviewed higher-level recording/recovery boundary work, widening the validated parallel-recording scope, and collecting immutable parity and performance evidence.

See [Build and Verification](Build-and-Verification) for commands, [Renderer Frame Flow](Renderer-Frame-Flow) for frame behavior, and [Diagnostics and Telemetry](Diagnostics-and-Telemetry) for packet timing.
