# NWBLot

NWBLot is a 3D engine for Windows and Linux. It uses Vulkan to draw each frame. You can write game logic and GPU shaders in [ADHD](ADHD-Language).

## Run the sample

Install the [build tools](Build-and-Verification) first. Open a terminal in the repository root and run this command. On Linux, use `python3` in place of `python`.

```sh
python -m launcher testbed --config dbg
```

The launcher builds the engine, prepares the assets, and opens [Testbed](Testbed). Hold the right mouse button and move the mouse to look around. Use **W**, **A**, **S**, and **D** to move.

## See how light reaches the camera

Imagine a glass ball above a white floor beside a red wall. The dark area under the ball, the bright patch beside it and the image inside the ball come from different calculations. [Follow the glass ball through a frame](Renderer#follow-a-glass-ball) or start with one question.

| What do you see? | How it works |
| --- | --- |
| The floor is darker under the ball. | [Shadows and soft edges](Shadows) measure how much of a light the floor can see. |
| The wall gives the floor a faint red tint. | [Global illumination (GI)](Global-Illumination) gathers light that bounces between surfaces. |
| A bright patch appears on the floor. | [Caustics](Caustics) follow light as it bends through glass and gathers on a surface. |
| You see a window reflected on the ball. | [Reflections](Reflections) follow the view that bounces off the surface. |
| The floor looks bent through the ball. | [Refraction](Refraction) follows the view through the glass. |
| A hole changes the outline and the shadow. | [CSG and transparency](CSG-and-Transparency) explain cuts, open space and overlapping layers. |

[Ray tracing (RT)](Ray-Tracing) finds what a ray hits. The [bounding volume hierarchy (BVH)](BVH) lets a shader skip whole groups of triangles. [Compare hardware and software paths](Renderer-Feature-Paths) to see which effects use each method.

## What do you want to do?

| Task | Start with |
| --- | --- |
| Learn how the engine works | [Start here](Start-Here) · [Engine concepts](Engine-Concepts) · [Glossary](Glossary) |
| Find a file or follow a call | [Code reading guide](Code-Reading-Guide) · [Architecture](Architecture) |
| Build a scene | [Project API](Project-API) · [Runtime and ECS](Runtime-and-ECS) · [Physics](Physics-and-Simulation) |
| Add a model or texture | [Asset flow](Asset-Flow) · [FBX conversion](FBX-to-NWB-Conversion) · [Texture conversion](Texture-Conversion) |
| Write code for the CPU and GPU | [ADHD language](ADHD-Language) · [Shaders and materials](Shader-and-Material-System) |
| Follow a frame to the screen | [Frame life cycle](Frame-Life-Cycle) · [Renderer](Renderer) · [GPU task graph](GPU-Task-Graph) |
| Compare the same scene on two ray paths | [Rendering stress test](Rendering-Stress-Test) · [Software ray tests](Build-and-Verification#test-software-ray-tracing) |
| Check a graphics problem | [GPU support](Platform-and-GPU-Support) · [Device selection](Graphics-Device-Selection) · [Diagnostics](Diagnostics-and-Telemetry) |

[Open the source repository](https://github.com/limztudio/NWBLot)
