# NWBLot

NWBLot is a 3D engine for Windows and Linux. It uses Vulkan to draw each frame. You can write game logic and GPU shaders in [ADHD](ADHD-Language).

## Run the sample

Install the [build tools](Build-and-Verification) first. Open a terminal in the repository root and run this command. On Linux, use `python3` in place of `python`.

```sh
python -m launcher testbed --config dbg
```

The launcher builds the engine, prepares the assets, and opens [Testbed](Testbed). Hold the right mouse button and move the mouse to look around. Use **W**, **A**, **S**, and **D** to move.

## What do you want to do?

| Task | Start with |
| --- | --- |
| Learn how the engine works | [Start here](Start-Here) · [Engine concepts](Engine-Concepts) · [Glossary](Glossary) |
| Find a file or follow a call | [Code reading guide](Code-Reading-Guide) · [Architecture](Architecture) |
| Build a scene | [Project API](Project-API) · [Runtime and ECS](Runtime-and-ECS) · [Physics](Physics-and-Simulation) |
| Add a model or texture | [Asset flow](Asset-Flow) · [FBX conversion](FBX-to-NWB-Conversion) · [Texture conversion](Texture-Conversion) |
| Write code for the CPU and GPU | [ADHD language](ADHD-Language) · [Shaders and materials](Shader-and-Material-System) |
| Follow a frame to the screen | [Frame life cycle](Frame-Life-Cycle) · [Renderer](Renderer) · [GPU task graph](GPU-Task-Graph) |
| Check a graphics problem | [GPU support](Platform-and-GPU-Support) · [Device selection](Graphics-Device-Selection) · [Diagnostics](Diagnostics-and-Telemetry) |

[Open the source repository](https://github.com/limztudio/NWBLot)
