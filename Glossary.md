# Glossary

## Code and projects

| Term | Meaning |
| --- | --- |
| [ADHD](ADHD-Language) | The language NWBLot uses for project code, engine code, and shaders. Its files end in `.adhd`. |
| CPU | The processor that runs the application and prepares work for the GPU. |
| GPU | The processor that runs shaders and draws images. |
| [Loader](Runtime-Boot) | The shared entry point that opens the selected project and runs its scene. |
| [Testbed](Testbed) | A sample project with a scene, controls, physics, and a user interface. |
| [World](Runtime-and-ECS) | The objects and systems in a running scene. |
| ECS | Entity component system. An entity identifies an object. Components hold its data. Systems work on that data. |

## Files and data

| Term | Meaning |
| --- | --- |
| [Asset](Asset-Types) | Data that a project can load, such as a model, a texture, or a scene. |
| `.nwb` | A source file that describes an asset and can point to other assets. |
| `.tex` | A file of texture data. Its matching `.nwb` file describes the image. |
| [Cooking](Asset-Pipeline) | Converting source files into data the engine can load. |
| [Volume](Cooked-Volumes) | A package of cooked data. |
| [Virtual path](Filesystem) | An asset name such as `project/scenes/main`. The asset manager uses the name and expected type to load data through the mounted filesystem. |
| Buffer | A block of data, such as a list of positions or indices. |

## Drawing a frame

| Term | Meaning |
| --- | --- |
| [Subsystem](Project-API) | A registered scene service with initialization, update, and deinitialization hooks. |
| [Frame](Frame-Life-Cycle) | One pass through the loop that updates the project and prepares an image. |
| [Mesh](Mesh-Model-and-Skinning) | Points and triangles that describe a shape. |
| [Material](Shader-and-Material-System) | Data and rules that describe how a surface looks. |
| Shader | A program the GPU runs to draw or compute something. |
| [Pass](Renderer-Frame-Flow) | One step in drawing a frame. A shadow pass is one example. |
| [Task graph](GPU-Task-Graph) | Tasks and the links that tell the engine which work must finish first. |
| [Descriptor](Bindless-Descriptor-Heap) | A record that tells a shader how to reach a resource. |
| [CSG](CSG-and-Transparency) | Constructive solid geometry. A cutter can remove part of an object. |
| G-buffer | Images that store surface data, such as depth and color, for the lighting pass. |
| Normal | A direction perpendicular to a surface. It helps determine which way light bounces. |
| [HDR10](HDR10-Presentation) | A display format for a wide range of brightness and color. |
| FPS | Frames per second. For a display test, count successful presentations and divide by elapsed seconds. |

## Light and geometry

| Term | Meaning |
| --- | --- |
| [Ray tracing (RT)](Ray-Tracing) | Starting at a point and looking along a direction to find what the ray hits. |
| [BVH](BVH) | Bounding volume hierarchy. A tree of boxes around objects or triangles. A ray can skip a whole group if it misses the box. |
| AABB | A box with sides parallel to the coordinate axes. Two opposite corners give its bounds. |
| BLAS and TLAS | The bottom level organizes geometry in a mesh. The top level places mesh instances in the scene. |
| [Shadow](Shadows) | A drop in direct light because something blocks all or part of the source. |
| Penumbra | The soft edge of a shadow where only part of a wide light is visible. |
| [Global illumination (GI)](Global-Illumination) | Light that can reach a point after bouncing from another surface. |
| Surfel | A small surface sample. The GI pass stores light there for other pixels and later frames to use. |
| [Caustic](Caustics) | A bright pattern where paths from a light gather, such as under a glass ball. |
| [Reflection](Reflections) | Light that bounces away from a surface. A smooth surface can show a sharp image. |
| [Refraction](Refraction) | A change in the direction of light when it crosses a boundary such as air and glass. |
| Index of refraction (IOR) | A material value that helps determine how much a ray bends at a boundary. |
| Screen space | The part of the scene represented by pixels in the current view. |
| Temporal filtering | Combining samples across frames. The filter has to check whether the older sample still represents the same surface. |
