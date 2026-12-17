# Engine concepts

Think of a moving character in a room. The engine needs a model to draw, a place to put it, and a way to update it as time passes.

## What describes the character?

An **asset** is data that the project can reuse. A skinned model refers to a Skin asset, which selects the mesh and skeleton. The mesh gives the character its shape. A model object can select a material, and a renderer component can supply a material for the entity. Materials describe how surfaces react to light.

The build tools **cook** the source files into a **volume**. A volume groups the data the running project needs. The [asset manager](Asset-Flow) looks up that data by name.

## What puts it in the room?

A **world** holds the objects in a running project. Each object has an identity called an **entity**. A **component** holds one part of its data, such as a position or a model reference.

Two characters can share a model and have different positions. To move one of them, change that entity's position. The model stays the same.

A **system** acts on entities with the data it needs. For example, a system can update the pose of each animated character. These three ideas form the [entity component system](Runtime-and-ECS), often called ECS.

## What makes it move?

A **frame** is one pass through the main loop. The engine reads input, updates the world, prepares drawing work, and asks the display to show an image.

- The [CPU scheduler](CPU-Task-Scheduler) runs tasks on processor threads. It can run independent tasks at the same time.
- The [GPU task graph](GPU-Task-Graph) describes which images and buffers each task reads or writes. This tells the engine when one task must wait for another.

## What changes when a character moves?

Suppose two characters use the same model. One walks toward the camera. The other stays still.

| Part | What the engine needs |
| --- | --- |
| [Model](Mesh-Model-and-Skinning) | Both can refer to the same source geometry. |
| Transform | Each character has its own position and orientation. |
| Pose | The walking character can bend its legs. Skinning updates vertex positions from the pose. |
| [Physics](Physics-and-Simulation) | The collision shape lets the character meet the floor. Its shape can be simpler than the visible mesh. |
| [Renderer](Renderer) | The current vertices and transform determine what the camera sees and where the character casts a shadow. |

A character can move as a whole without bending a joint. In that case its local mesh stays the same. The renderer can update the character's place in the [ray tracing scene](Ray-Tracing) without rebuilding the triangles.

## How does a pixel get its color?

A camera sees one side of the character. The renderer records that surface's depth, base color and direction. It checks which lights can reach the surface and adds light that bounced from other objects. A shiny surface can also show the room around it.

The project can draw text and controls over the scene. The last step converts the result to the [display format](HDR10-Presentation). If a color looks wrong only on the display, compare the scene color before this conversion with the final image.

## Where does the code live?

The [project](Project-API) chooses the scene and controls. The [engine](Architecture) provides shared services. Both use [ADHD](ADHD-Language) for code that can run on the CPU or the GPU. The [renderer](Renderer) uses that code to turn a scene into pixels.
