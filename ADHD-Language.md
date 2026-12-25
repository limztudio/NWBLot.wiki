# ADHD language

ADHD lets you write CPU code and GPU shaders in `.adhd` files. A helper can serve both when it uses types and operations that both support.

[Shared math](#keep-the-same-math-on-the-cpu-and-gpu) · [Parameters](#decide-who-can-change-a-value) · [Compute shader](#give-a-shader-work) · [CPU and GPU tasks](#pass-work-between-processors) · [Tests](#add-a-file-and-check-it)

## Write a shared helper

```cpp
f32 DirectionDot(const VectorSingle lhs, const VectorSingle rhs){
    return Dot(lhs.xyz, rhs.xyz);
}
```

`const` gives the function read access. A local declared with `const` cannot be reassigned. `f32` is a 32-bit floating-point number. `.xyz` selects three values from each vector. For unit vectors, this function returns 1 when they point the same way and 0 when they are at right angles.

| Expression | Values used |
| --- | --- |
| `Dot(lhs.xy, rhs.xy)` | x and y |
| `Dot(lhs.xyz, rhs.xyz)` | x, y, and z |
| `Dot(lhs, rhs)` | All four values, including w |

Use `VectorSingle` for calculations. Use storage types such as `f32x4` for fields and buffer data. Convert when you read or store a value.

```cpp
f32 LengthSquared3(const f32x4 stored){
    const VectorSingle value = VectorSingle(stored);
    return Dot(value.xyz, value.xyz);
}
```

## Keep the same math on the CPU and GPU

A vector has four lanes. The fourth lane can hold a value with a different meaning, such as opacity. For example, let `lhs` be `(1, 0, 0, 1)` and `rhs` be `(0, 1, 0, 1)`. The directions are at right angles. `Dot(lhs.xyz, rhs.xyz)` gives 0. Including both fourth lanes gives 1.

| Operation | Result |
| --- | --- |
| `LengthSq(v.xyz)` | The squared length of the first three lanes. Useful for a distance comparison. |
| `Cross(a.xy, b.xy)` | One number. Its sign tells you which way two 2D directions turn. |
| `Cross(a.xyz, b.xyz)` | A perpendicular vector with zero in the fourth lane. |
| `Normalize(v.xyz)` | A unit direction for a nonzero input. Decide what to do with a zero vector first. |
| `Dot(a.xyz, b.yzx)` | `a.x*b.y + a.y*b.z + a.z*b.x`. The order of the letters matters. |

`Dot` returns one number. Use `VectorSingle(Dot(a.xyz, b.xyz))` if the next operation needs that number in all four lanes.

Use calculation types for local math, parameters and results. For a class field, a container element or a buffer, choose a storage type. `f32x4` has 16-byte alignment. `f32x3u` stores three floats without the extra vector alignment. The final `u` here refers to layout. The values are floating point.

On the CPU, SIMD `IsFinite` checks the selected lanes using integer comparisons against the floating-point exponent mask. A signaling NaN in an active lane fails the check without raising `FE_INVALID`. The [C++ generator](https://github.com/limztudio/NWBLot/blob/main/core/metascript/adhd/codegen/cpp/source_emitter.cpp) enables floating-point environment access in generated SIMD math scopes.

The [software BVH node](https://github.com/limztudio/NWBLot/blob/main/impl/ecs_render/bvh/constants.adhd) pairs three floats with one integer twice. A change to the first field can shift both child indices. Check size and offsets when sharing a record with a shader.

## Decide who can change a value

| Parameter | Use it when |
| --- | --- |
| `const T` | The function reads a value during the call. |
| `mut T` | The function can read and change the caller's variable. |
| `out T` | The function supplies the result. Assign it before reading it. |
| `const borrow T` | The receiver can keep a reference. The original value must live long enough. |

For example, a helper can read a position, update a running bound and return a separate flag. Use `const` for the position, `mut` for the bound and `out` for the flag. For an operation that can fail, use an [expected result](Diagnostics-and-Invariants) and check it before reading the value.

An **arena** owns storage for a group of allocations. Roles such as `[asset]`, `[subsystem]`, `[component]` and `[system]` already tell the compiler about that ownership. Use the role that describes the class. Check the lifetime of any view kept by another object or passed to a task.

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

For 65 words, dispatch three groups of 32. The last group starts at index 64. One thread writes. The other 31 must pass through without touching the buffer.

| Value | Meaning |
| --- | --- |
| `GpuIndex3()` | The thread's x, y and z coordinates in the whole dispatch |
| `GpuLocalIndex3()` | Its coordinates inside one group |
| `GpuGroupId3()` | Which group the thread belongs to |
| `GpuGroupIndex()` | Its linear index inside the group |

## Pass work between processors

Use `parallel_for` for independent CPU iterations. Use `gpu_for` when a compute scope should run a loop. The following excerpt assumes the caller provides a `GpuGraphComputeScope` called `scope` and two vectors with room for four elements. The CPU prepares a count. Each GPU iteration writes a different output element.

```cpp
u32 preparedCount = 0u;
parallel prep{
    preparedCount = 4u;
}
gpu_for step1(scope, u32 i = 0u; i < preparedCount; ++i) : prep {
    hostMid[i] = hostSeed[i] + 5u;
}
wait(step1);
```

The name after `:` makes `step1` depend on `prep`. A second GPU pass can depend directly on `step1`. Put the wait where the CPU needs the result. Keep captured data alive until its users finish. See the [dispatcher tests](https://github.com/limztudio/NWBLot/blob/main/tests/unit/ecs_graphics/gpu_kernel_dispatcher_cases.adhd) for a complete example with indirect dispatch and a CPU task that reads the output.

For a long-lived GPU buffer, use a typed handle such as `GpuBuffer<T>`. A `GpuSpan<T>` also carries a count. A handle selects a resource in the [descriptor heap](Bindless-Descriptor-Heap). The [GPU task graph](GPU-Task-Graph) needs to know which tasks read and write that resource.

## What the compiler handles

The compiler follows the calls made by each shader. It checks that the functions and data they use can run on the GPU. Keep file access, logging, and other CPU services outside shared math.

- A stage with `[numthreads]` gives the compiler enough information to recognize a compute pipeline. The method name alone does not.
- The compiler supplies the inputs that calls such as `GpuIndex()` need.
- Public material blocks can define a material interface. See [Testbed's surface](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/surface.adhd) and [the code that reads its color](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/shaders/material_color.adhd).
- The compiler keeps field order for records used by the GPU. It can arrange independent CPU fields to reduce unused space.

## Where the two targets meet

1. The [parser](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd/parser) reads declarations, expressions and attributes. The [type checker](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd/sema) resolves names, types and calls.
2. The [C++ generator](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd/codegen/cpp) writes the host code. A typed `extern` describes a binding to another API. For a matching C++ name in the sibling header, the compiler can infer the name and header. Use an explicit mapping for a different header or qualified name.
3. The [Slang generator](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd/codegen/slang) emits the shader side. The asset tools compile the shader for Vulkan. A CPU binding alone cannot make a function available to a shader.

The [global and core preludes](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd) expose typed `extern` declarations. Compiler intrinsics use explicit return and argument rules in the [semantic tables](https://github.com/limztudio/NWBLot/blob/main/core/metascript/adhd/sema/builtin_function_tables.h). For a CPU API that takes a callback, declare its supported typed `Func<...>` signature. Use a separate C++ implementation for native-only code.

When a shared helper fails only in a shader, walk the calls from the stage down to the first unsupported operation. Move file access, logging or allocation into the host preparation step. Pass the values the shader needs through a parameter or buffer.

## Add a file and check it

Register the file with `nwb_target_adhd_sources` in the target's CMake file. [Testbed's build file](https://github.com/limztudio/NWBLot/blob/main/CoolStuff/Testbed/CMakeLists.txt) shows how to set the namespace. Edit the `.adhd` source. The build generates C++ headers and translation units for the target. When the target requests `EMIT_SLANG`, it also emits `.adhd.slangi` includes. GPU entry point discovery and asset cooking also work without that option.

Build the compiler and graphics tests from the repository root.

```sh
python -m launcher build nwb_metascript_tests nwb_ecs_graphics_tests --config dbg
```

On Linux, use `python3`. Choose the matching [CTest preset](Build-and-Verification) to run the tests. The graphics suite includes `EcsGraphics.SharedIntegerCpuGpuParity`, which compares CPU and Vulkan results.

See the [language reference](https://github.com/limztudio/NWBLot/blob/main/docs/adhd_language_design.md) for ownership, generic functions, attributes, and C++ bindings. The [compiler source](https://github.com/limztudio/NWBLot/tree/main/core/metascript/adhd) contains the parser, type checks, and code generators.

## Check a CPU and GPU mismatch

Use a short input with a known answer. Include a nonzero fourth lane, a reordered vector and a count that leaves the last group partly full. Compare the inputs first, then the output of the smallest shared helper. If only the last elements fail, check the dispatch count and bounds. If every second record fails, check the byte stride and field offsets.

Use the [hardware test runner](https://github.com/limztudio/NWBLot/blob/main/tests/integration/adhd_gpu_hardware.py) and the [compiler tests](https://github.com/limztudio/NWBLot/tree/main/tests/unit/metascript) to distinguish an error in the generated code from an error in how an application supplies data.
