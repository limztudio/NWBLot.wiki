# ADHD language

ADHD lets you write CPU code and GPU shaders in `.adhd` files. A helper can serve both when it uses types and operations that both support.

## Write a shared helper

```cpp
f32 DirectionDot(in VectorSingle lhs, in VectorSingle rhs){
    return Dot(lhs.xyz, rhs.xyz);
}
```

`in` gives the function read access. `f32` is a 32-bit floating-point number. `.xyz` selects three values from each vector. For unit vectors, this function returns 1 when they point the same way and 0 when they are at right angles.

| Expression | Values used |
| --- | --- |
| `Dot(lhs.xy, rhs.xy)` | x and y |
| `Dot(lhs.xyz, rhs.xyz)` | x, y, and z |
| `Dot(lhs, rhs)` | All four values, including w |

Use `VectorSingle` for calculations. Use storage types such as `f32x4` for fields and buffer data. Convert when you read or store a value.

```cpp
f32 LengthSquared3(in f32x4 stored){
    const VectorSingle value = VectorSingle(stored);
    return Dot(value.xyz, value.xyz);
}
```

## Give a shader work

A compute shader runs many copies of one function. This example puts 32 threads in each group. Each thread clears one word. The last group may have more threads than words, so check the index before writing.

```cpp
class ClearWords{
    [numthreads(32)]
    public void compute(mut GpuSpan<u32> words){
        const u32 index = GpuIndex();
        if(index < words.size())
            words[index] = 0u;
    }
}
```

`mut` allows a write. `GpuIndex()` gives the thread's position in this one-dimensional dispatch. The CPU still has to provide the buffer and start the work. See [GPU task graph](GPU-Task-Graph).

## What the compiler handles

The compiler follows the calls made by each shader. It checks that the functions and data they use can run on the GPU. Keep file access, logging, and other CPU services outside shared math.

- A stage with `[numthreads]` gives the compiler enough information to recognize a compute pipeline. The method name alone does not.
- The compiler supplies the inputs that calls such as `GpuIndex()` need.
- Public material blocks can define a material interface. See [Testbed's surface](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/shaders/surface.adhd) and [the code that reads its color](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/assets/shaders/material_color.adhd).
- The compiler keeps field order for records used by the GPU. It can arrange independent CPU fields to reduce unused space.

## Add a file and check it

Register the file with `nwb_target_adhd_sources` in the target's CMake file. [Testbed's build file](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/CMakeLists.txt) shows how to set the namespace. Edit the `.adhd` source. The build creates `.adhd.h` and `.adhd.cpp` for C++ and a `.adhd.slangi` include when the file has GPU code.

Build the compiler and graphics tests from the repository root.

```sh
python -m launcher build nwb_metascript_tests nwb_ecs_graphics_tests --config dbg
```

On Linux, use `python3`. Choose the matching [CTest preset](Build-and-Verification) to run the tests. The graphics suite includes `EcsGraphics.SharedIntegerCpuGpuParity`, which compares CPU and Vulkan results.

See the [language reference](https://github.com/limztudio/NWBLot/blob/main/docs/adhd_language_design.md) for ownership, generic functions, attributes, and C++ bindings. The [compiler source](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd) contains the parser, type checks, and code generators.
