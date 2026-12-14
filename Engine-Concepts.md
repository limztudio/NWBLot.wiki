# Engine concepts

Think of a moving character in a room. The engine needs a model to draw, a place to put it, and a way to update it as time passes.

## What describes the character?

An **asset** is data that the project can reuse. A model can refer to a mesh, a skeleton, and materials. The mesh gives the character its shape. Materials tell the renderer how its surfaces react to light.

The build tools **cook** the source files into a **volume**. A volume groups the data the running project needs. The [asset manager](Asset-Flow) looks up that data by name.

## What puts it in the room?

A **world** holds the objects in a running project. Each object has an identity called an **entity**. A **component** holds one part of its data, such as a position or a model reference.

Two characters can share a model and have different positions. To move one of them, change that entity's position. The model stays the same.

A **system** acts on entities with the data it needs. For example, a system can update the pose of each animated character. These three ideas form the [entity component system](Runtime-and-ECS), often called ECS.

## What makes it move?

A **frame** is one pass through the main loop. The engine reads input, updates the world, prepares drawing work, and asks the display to show an image.

- The [CPU scheduler](CPU-Task-Scheduler) runs tasks on processor threads. It can run independent tasks at the same time.
- The [GPU task graph](GPU-Task-Graph) describes which images and buffers each task reads or writes. This tells the engine when one task must wait for another.

## Where does the code live?

The [project](Project-API) chooses the scene and controls. The [engine](Architecture) provides shared services. Both use [ADHD](ADHD-Language) for code that can run on the CPU or the GPU. The [renderer](Renderer) uses that code to turn a scene into pixels.
