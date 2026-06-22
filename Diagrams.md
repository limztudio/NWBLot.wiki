# Diagrams

This page collects the main NWBLot flows in one place. The same ideas are explained in prose on the walkthrough and subsystem pages, but these charts are useful when you want the shape of the system before reading details.

## Whole Engine Flow

```mermaid
flowchart LR
    Source["Author source assets<br/>.nwb / .slang / .slangi / .bind"]
    Cook["Cook assets<br/>validate, compile, pack"]
    Volume["Publish cooked graphics volume<br/>res/graphics"]
    Load["Runtime load<br/>loader + AssetManager"]
    World["Project ECS world<br/>entities, components, systems"]
    Render["RendererSystem<br/>passes and GPU resources"]
    Present["Vulkan backend<br/>submit and present"]

    Source --> Cook --> Volume --> Load --> World --> Render --> Present
```

The most important direction is left to right. Runtime systems consume cooked data; they should not silently go back to authored source files for shader compilation, material parsing, or asset schema validation.

## Asset Cook And Runtime Load

```mermaid
flowchart TD
    Roots["Asset roots<br/>impl/assets<br/>Testbed/assets<br/>tests/smoke/assets"]
    Discover["resource_cooker discovers assets"]
    TypeCookers["Registered cookers<br/>shader, material, mesh, skeleton, model, CSG, volume"]
    Validate["Parse and validate<br/>metadata, dependencies, interfaces"]
    CompilePack["Compile and pack<br/>SPIR-V, typed material bytes, meshlets, model data"]
    Payloads["Per-type cooked payloads"]
    GraphicsVolume["graphics volume<br/>staged publish"]
    LoaderMount["loader mounts res/graphics"]
    BinarySource["VolumeAssetBinarySource"]
    AssetManager["AssetManager + AssetRegistry"]
    TypedAsset["Typed runtime asset"]

    Roots --> Discover --> TypeCookers --> Validate --> CompilePack --> Payloads --> GraphicsVolume
    GraphicsVolume --> LoaderMount --> BinarySource --> AssetManager --> TypedAsset
```

Cook failure and runtime load failure are different problems. A cook failure means authored content did not satisfy the asset contract. A runtime load failure means mounted cooked data, type registration, or binary deserialization did not line up with what the runtime requested.

## Runtime Startup

```mermaid
flowchart TD
    Crash["Install crash capture"]
    Options["Parse loader options"]
    Logging["Initialize logging"]
    Frame["Create and initialize Core::Frame"]
    Graphics["Initialize window, graphics, input, jobs, telemetry"]
    Mount["Resolve res directory<br/>mount graphics volume"]
    Codecs["Register asset codecs"]
    Assets["Create AssetManager"]
    Shaders["Load shader archive records"]
    Context["Build ProjectRuntimeContext"]
    Project["Create project callbacks<br/>call onStartup"]
    Loop["Show frame<br/>enter frame loop"]

    Crash --> Options --> Logging --> Frame --> Graphics --> Mount --> Codecs --> Assets --> Shaders --> Context --> Project --> Loop
```

Crash capture comes first so early failures still produce useful diagnostic packages. Project code starts after shared services, mounted resources, shader archive lookup, and asset loading are ready.

## One Frame

```mermaid
flowchart TD
    Platform["Platform and window state"]
    Input["Input dispatch"]
    ProjectUpdate["Project update callback"]
    WorldTick["Project-owned ECS world tick"]
    Skinning["MeshSkinningSystem render pass"]
    RendererPrepare["RendererSystem validate + prepare"]
    RendererRender["RendererSystem render"]
    UI["UiSystem render pass"]
    Present["Swapchain present"]
    Telemetry["Timing, telemetry, frame graph"]

    Platform --> Input --> ProjectUpdate --> WorldTick --> Skinning --> RendererPrepare --> RendererRender --> UI --> Present --> Telemetry
```

The frame owns the loop, but the project owns the ECS world. The project ticks the world from its update callback, while registered render passes participate in frame-owned prepare/render order.

## Renderer Command Flow

```mermaid
flowchart TD
    Validate["validateResources<br/>targets, pipelines, CSG/AVBOIT resources"]
    Prepare["prepareResources<br/>draw state, CSG state, shadow prep"]
    Open["Open prepared command list"]
    Scene["Upload mesh view and scene shading buffers"]
    DrawGather["Gather material pass draw items"]
    CsgCheck{"CSG work?"}
    Regular["Render regular opaque draws"]
    Receiver["Render CSG receiver surfaces"]
    Intervals["Peel intervals<br/>build spans<br/>combine intervals"]
    Caps["Render CSG draws and caps"]
    Shadows["Render or clear shadow visibility"]
    Lighting["Deferred lighting"]
    TransparentCheck{"Transparent work?"}
    Avboit["AVBOIT occupancy<br/>depth warp<br/>extinction<br/>integration<br/>accumulate"]
    Composite["Deferred composite to presentation framebuffer"]
    Execute["Close and execute command list"]

    Validate --> Prepare --> Open --> Scene --> DrawGather --> CsgCheck
    CsgCheck -->|no| Regular
    CsgCheck -->|yes| Receiver --> Intervals --> Caps --> Regular
    Regular --> Shadows --> Lighting --> TransparentCheck
    TransparentCheck -->|yes| Avboit --> Composite
    TransparentCheck -->|no| Composite
    Composite --> Execute
```

The renderer keeps opaque, CSG, transparent, shadow, lighting, and composite work in one material-driven frame path.

## Shader And Material Binding

```mermaid
flowchart LR
    Slang["Shader source<br/>.slang / .slangi"]
    ShaderMeta["Shader metadata<br/>.nwb"]
    Bind["Material interface<br/>.bind"]
    MaterialMeta["Material metadata<br/>.nwb"]
    ShaderCook["Shader cooker<br/>variants + SPIR-V"]
    BindCook["Material bind cooker<br/>typed layout"]
    MaterialCook["Material cooker<br/>typed bytes + shader refs"]
    Archive["Shader archive index"]
    MaterialAsset["Material asset"]
    LoaderResolver["Loader shader resolver"]
    Renderer["RendererMaterialSystem"]
    Binding6["Typed material binding<br/>binding 6"]

    Slang --> ShaderCook
    ShaderMeta --> ShaderCook
    ShaderCook --> Archive --> LoaderResolver --> Renderer
    Bind --> BindCook --> MaterialCook
    MaterialMeta --> MaterialCook --> MaterialAsset --> Renderer --> Binding6
```

The current material path is typed-only at binding `6`. The renderer expects generated typed `.bind` helpers and matching material/shader interface names.

## CSG And Transparency

```mermaid
flowchart TD
    Components["ECS components<br/>receivers + cutters + transparent materials"]
    FrameState["Build CSG frame state<br/>receiver groups and cutter ranges"]
    Opaque{"Opaque CSG work?"}
    Transparent{"Transparent CSG or transparent materials?"}
    OpaqueIntervals["Opaque interval peels<br/>receiver spans<br/>interval combine"]
    OpaqueCaps["Opaque CSG draws and caps"]
    AvboitTargets["Prepare or clear AVBOIT targets"]
    Occupancy["Transparent occupancy pass"]
    DepthWarp["Depth warp dispatch"]
    Extinction["Extinction material pass"]
    Integration["Integration dispatch"]
    Accumulate["Transparent accumulate pass"]
    Composite["Composite with deferred output"]

    Components --> FrameState --> Opaque
    FrameState --> Transparent
    Opaque -->|yes| OpaqueIntervals --> OpaqueCaps --> Composite
    Opaque -->|no| Composite
    Transparent -->|yes| AvboitTargets --> Occupancy --> DepthWarp --> Extinction --> Integration --> Accumulate --> Composite
    Transparent -->|no| Composite
```

CSG and transparency are not separate untyped renderers. They share camera, light, material, shader archive, and typed asset infrastructure with the rest of the renderer.

## Linux Verification

```mermaid
flowchart TD
    Configure["Configure<br/>linux-clang-x64"]
    BuildDbg["Build<br/>linux-clang-dbg"]
    Tests["CTest dbg<br/>--output-on-failure"]
    CookA["Isolated cook A<br/>impl/assets + Testbed/assets"]
    CookB["Isolated cook B<br/>impl/assets + Testbed/assets"]
    Success["Track cook success"]
    Bytes["Compare output bytes"]
    Result["Report separately<br/>cook failed vs non-deterministic bytes"]

    Configure --> BuildDbg --> Tests
    Tests --> CookA --> Success
    Tests --> CookB --> Success
    CookA --> Bytes
    CookB --> Bytes
    Success --> Result
    Bytes --> Result
```

Cook convergence tracks success separately from byte-level determinism. That separation makes it clear whether a change broke cooking itself or only made independently cooked output differ.
