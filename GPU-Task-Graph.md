# GPU Task Graph

`Core::GpuTaskGraph` is the renderer's scheduling and resource-state model. Renderer code declares semantic work and resource use; the graph compiler derives dependencies, physical-queue placement, native packets, barriers, ownership transfers, and submission waits.

## Task Contract

Each task declares:

- a stable semantic identity
- required queue capabilities and permitted queue preferences
- explicit task or external-completion dependencies
- imported textures, buffers, acceleration structures, pipelines, or conservative hazard domains
- read/write access, required resource state, subresource range, and queue-sharing policy
- immutable resource sets for prepared material and trace work
- optional overlap, queue-crossing, and packet-boundary hints
- accepted and discarded outcome callbacks when CPU-visible state depends on submission

Typed imports retain the referenced engine objects through recording. Graph-owned uploads retain immutable CPU data, so asynchronous recording never depends on caller-owned temporary memory.

Prepared draw and trace paths declare the exact bindless resource sets they may access. Graph construction fails when a prepared path cannot provide a complete declaration.

Typed payload tasks use `TaskT::record(const Payload&, CommandList&, const GpuTaskRecordContext&) -> bool` and can optionally implement `accepted(Payload&, const QueueSubmissionToken&)` and `discarded(Payload&)`. One payload lifecycle belongs to one graph-owned recording attempt; a retry begins only after the prior unaccepted attempt has discarded. Callback exceptions are contained at the graph boundary: record/accept failures reject the lifecycle path, while discard failures are reported without allowing cleanup to escape the runtime.

## Compile, Record, Submit

```mermaid
flowchart LR
    Declare["Declare tasks and resource uses"]
    Analyze["Infer hazards and dependencies"]
    Compile["Assign queues, packets, and barriers"]
    Record["Record ready native packets"]
    Submit["Submit with accepted timeline waits"]
    Commit["Commit accepted state or recover"]

    Declare --> Analyze --> Compile --> Record --> Submit --> Commit
```

`GpuTaskGraphCompiler` performs deterministic analysis and produces an immutable compiled graph. It:

1. combines explicit dependencies with resource hazards
2. assigns compatible physical Graphics, Compute, or Transfer queues
3. groups compatible tasks into native packets
4. emits resource-state transitions
5. emits paired release/acquire barriers for exclusive cross-family ownership
6. records the timeline dependencies required between physical queues

Independent packets can record from a ready frontier on worker-affined command-buffer pools. Ready packet selection still follows the deterministic compiled plan, but ordinary packets for independent native queues may enter Vulkan submission concurrently. The graph serializes only the irreversible CPU publication tail—timing-ticket resolution, lifecycle callbacks, completion tokens, and accepted-frontier updates—so graph state remains coherent while native queue work overlaps. Packets with a pre-submit hook or an accepted-frontier join take an exclusive submission boundary. Only accepted submissions produce usable completion tokens and commit application-visible state.

## Planning And Import Guarantees

The compiler keeps all declared and inferred dependency reasons for diagnostics, then uses a stable transitive reduction for scheduling. Redundant edges must not create extra packet dependencies, physical-queue waits, or producer signal frontiers.

Queue placement is deterministic for the current device topology. Capability requirements remain mandatory; direct dependency affinity, queue load, and ownership-transfer cost are scoring inputs rather than alternate synchronization rules. A compiled or recorded graph is bound to one device generation, so a retired or unavailable physical queue cannot be reused after device recreation.

Packetization preserves an explicitly requested merge when it is legal. The optional frontier-scored policy may merge a cheap immediate same-queue successor only when doing so does not hide a cross-queue consumer signal point. This lets a dependent queue begin after its true producer instead of waiting for unrelated same-queue tail work.

Imported exclusive-owner state is validated twice. Compilation verifies that each declared external completion token names the exact source physical queue and reaches the required timeline value. Recording then requires an immutable handoff snapshot that covers the exact texture range, or the full buffer/acceleration-structure backing allocation, with the expected source owner and release destination. A stale, partial, or mismatched handoff fails before native commands are recorded; the graph never guesses an import state from resource creation defaults.

Recording telemetry distinguishes the sum of packet recording spans from ready-frontier wall time. It also records observed packet overlap and worker utilization, so parallel-recording reports are not mistaken for operating-system CPU time.

## Physical Queues And Ownership

Tasks request capabilities; they do not choose a renderer-wide lane.

- Compatible work resolves to the primary Graphics queue when no dedicated queue is available.
- A distinct physical queue always requires the compiled execution dependency.
- A same-family queue change needs a timeline wait but no Vulkan queue-family transfer.
- An exclusive resource crossing queue families receives paired release/acquire barriers.
- A concurrently shared resource keeps its sharing contract and never receives an ownership transfer.
- Windowed presentation terminates on the primary Graphics queue.

`CommandListResourceStateHandoff` is a state seed at graph or compatibility boundaries. It does not synchronize queues or retain resources. Execution ordering comes from accepted queue submission tokens or same-queue order.

The Vulkan backend creates scheduler queues from one validated canonical native-queue registry. Each registered queue has a unique Vulkan family/index and native handle, and every active queue class has an explicit primary route. This keeps physical queue identities, timeline tokens, and presentation routing unambiguous.

External multi-producer texture handoffs are range-exact. Every imported mip/slice range must be covered by the frozen native snapshot with the declared source owner and release destination, and the handoff remains invalid until all terminal producer packets are accepted. Broad, partial, overlapping, or ownership-incompatible sources are rejected instead of being merged speculatively.

A completion binding may describe sources from only one physical producer queue; ranges produced on different queues require distinct completion bindings.

## Renderer Integration

`RendererSystem` builds one deferred graph containing:

- shadow preparation
- per-frame and mesh uploads
- G-buffer, material, and CSG work
- AVBOIT
- shadow visibility
- caustics
- surfel GI
- deferred lighting and composite
- presentation
- optional readback or frame-lagged-history tails
- failure recovery

Packet count and queue placement are compiler results. A dedicated topology can overlap independent work, while a single compatible queue executes the same graph serially.

Presentation contributors append final Graphics work before the terminal presentation task. Timing is packet-owned, so telemetry follows the compiled packet identity and actual queue route.

## Acceptance And Recovery

A graph transaction tracks accepted packets. A pre-submit hook or lifecycle callback that fails cannot publish a token or CPU-visible state; exceptions are converted into the same transactional rejection path. If a later packet rejects after earlier work was accepted, graph-owned recovery restores resources and timestamp state needed for safe reuse. If required recovery cannot be accepted, rendering remains suspended until resource or device recreation.

Compiled and recorded graphs are device-generation-bound. Device recreation invalidates their command buffers, pipelines, state seeds, and completion tokens.

## Built-In Operations

The graph provides owned helpers for buffer copies, texture transfers, uploads, clears, and packet-lifecycle work. These helpers participate in the same hazard, lifetime, queue, and acceptance model as renderer-defined tasks.

Combined depth/stencil uploads select exactly one `Depth` or `Stencil` aspect and use that plane's byte layout. `Automatic` is valid for unambiguous color, depth-only, or stencil-only formats, but is rejected for combined depth/stencil formats. Depth/stencil copies require a Graphics-capable task on the current Vulkan backend.

## Source Map

- `core/graphics/task_graph/task_graph.h`: public graph declaration API
- `core/graphics/task_graph/task_desc.h`: task and resource-use descriptions
- `core/graphics/task_graph/task_contract.h`: typed payload `record`/`accepted`/`discarded` requirements
- `core/graphics/task_graph/compiler*.cpp`: analysis, queue policy, packetization, resource versions, and barriers
- `core/graphics/task_graph/compiled_graph.h`: immutable compile result
- `core/graphics/task_graph/packet_runtime*.cpp` and `packet_runtime_internal.h`: preflight, recording, concurrent submission, transactions, and rejection
- `core/graphics/task_graph/persistent_state.*`: graph state carried across frames
- `core/graphics/vulkan/backend_context_device.cpp`, `device.cpp`, and `device_queue.cpp`: native and physical queue registration
- `impl/ecs_render/renderer_frame_pipeline_graph*.cpp`: renderer graph construction
- `impl/ecs_render/**/task_graph_*.cpp`: subsystem tasks
- `tests/unit/graphics/task_graph_*.cpp`: graph unit coverage
- `tests/unit/ecs_graphics/task_graph_contract_tests.cpp`: renderer ownership contracts

See [Renderer Frame Flow](Renderer-Frame-Flow) for the frame sequence and [Diagnostics and Telemetry](Diagnostics-and-Telemetry) for timing and failure reporting.
