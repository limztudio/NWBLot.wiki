# ADHD Language (`.adhd`)

`.adhd` is NWBLot's engine language for writing data classes, ECS components, asset schemas, binary payloads, enums, flags, interfaces, constants, and helper functions.

Instead of hand-writing repetitive C++ boilerplate for memory arenas, struct padding, binary serialization, reflection tables, and `.nwb` asset parsing, you write a clean `.adhd` file. During the build, `adhd_compiler` (`core/metascript/adhd/` and `pipeline/adhd_compiler/`) compiles each `foo.adhd` file into generated `foo.adhd.h` and `foo.adhd.cpp` C++ files.

---

## Why NWBLot Uses `.adhd`

In a large C++ engine, plain structs and helper functions often repeat the same manual work:

- wiring `Core::Alloc::CustomArena` or `ScratchArena` into every container
- ordering class fields by hand to avoid wasted padding bytes
- writing binary serialize/deserialize functions for cooked assets
- writing `.nwb` metadata parsers and `AssetRef<T>` dependency collectors
- maintaining reflection tables for enums, fields, and methods

`.adhd` automates all of those tasks while enforcing strict safety rules at compile time.

```mermaid
flowchart LR
    Source["Authored .adhd file"]
    Compiler["adhd_compiler<br/>core/metascript/adhd"]
    Header["Generated .adhd.h<br/>classes, enums, flags, reflection"]
    Cpp["Generated .adhd.cpp<br/>methods, serializers, .nwb parsers"]
    Target["Linked C++ target"]

    Source --> Compiler
    Compiler --> Header --> Target
    Compiler --> Cpp --> Target
```

---

## What the `.adhd` Compiler Decides Automatically

The `.adhd` compiler owns several low-level decisions so authors do not have to manage them by hand:

1. **Automatic Inlining (No `[inline]` or `[noinline]`)**:
   - The `.adhd` compiler automatically decides whether a function or method should be emitted inline in the `.adhd.h` header or out-of-line in the `.adhd.cpp` source (`ShouldAutoInlineCallable`).
   - **Users never write `[inline]`, `[noinline]`, `inline`, or `noinline` in `.adhd` files.** Writing any of them is a compile-time error.
2. **Automatic Memory Arenas**:
   - Arena-backed fields use their root or mother arena. Standalone `[arena]` roots and components own a `GlobalArena`; assets and subsystems use an asset arena, and systems borrow their mother arena.
   - Owning containers declared as local variables inside a function are automatically bound to a function-local `ScratchArena`.
3. **Automatic Field Layout Reordering**:
   - For a normal `class`, the compiler automatically reorders fields from largest alignment to smallest (`32B -> 16B -> 8B -> 4B -> 2B -> 1B`) to reduce padding.
   - Use `[serialize]` when a class needs a stable authored field order, such as for a binary payload. The compiler uses 1-byte packing only when its fields do not contain over-aligned built-in types.
4. **Automatic Last-Use Move**:
   - You never write `Move(...)` in `.adhd`. The compiler may emit `Move(...)` at a value's last use when its analysis permits it. Calls without a known signature are handled conservatively.

---

## File Shape and Section Order

Every `.adhd` file uses lowercase `snake_case.adhd`, UTF-8 encoding with `CRLF` line endings, 4-space indentation, K&R braces (`class Foo{`), and 128-slash section separators (`////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////`).

Keep file sections in this top-to-bottom order:

1. `.adhd` `#include` directives (`#include <...>` or `#include "..."` for other `.adhd` files)
2. Top-level `[header] native{ ... }` block for C++ headers and declarations; place `[source] native{ ... }` definitions near the bottom
3. File-scope `const` constants (`const u32 s_MaxCount = 64u;`) and `type` aliases (`type EntityId = u64;`)
4. `enum<SizeType>` and `flag<SizeType>` declarations
5. `interface` declarations
6. `class` declarations
7. Top-level free functions and out-of-line `ClassName::methodName` definitions

### Example `.adhd` File

```cpp
// limztudio@gmail.com
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////


#include <impl/ecs_ui/toolkit/id.adhd>


////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////


const f32 s_DefaultPadding = 4.0f;

type WidgetIndex = u32;

[reflect]
enum<u8> AlignmentMode{
    Leading = 0,
    Center = 1,
    Trailing = 2,
    kCount
}

flag<u32> WidgetStateFlags{
    None = 0u,
    Hovered,
    Pressed,
    Disabled,
}

class WidgetBox{
    public f32 width;
    public f32 height;
    public AlignmentMode mode;

    public WidgetBox(){
        this.width = 0.0f;
        this.height = 0.0f;
        this.mode = AlignmentMode::Leading;
    }

    public WidgetBox(in f32 w, in f32 h, in AlignmentMode m){
        this.width = w;
        this.height = h;
        this.mode = m;
    }

    public f32 area()const{
        return this.width * this.height;
    }
}

f32 ComputePaddedWidth(in WidgetBox box){
    return box.width + s_DefaultPadding * 2.0f;
}


////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
```

> [!NOTE]
> Write trailing method qualifiers (`const`, `override`) directly after `)` with no space: `public f32 area()const{` and `public void apply()override{`.

---

## Core Language Rules in Simple Terms

### 1. Explicit Visibility on Every Class Member

Inside a `class`, every field, constructor, destructor, operator, and method must start with `public`, `private`, or `protected`. C++-style `public:` section labels are not used.

### 2. Single-Source Field Initialization

Every class field must be initialized in **one** place:

- either with an inline default value on the field (`public f32 speed = 1.0f;`), **or**
- inside the constructor body (`this.speed = s;`),
- **never both**, and never with a C++ `: speed(s)` initializer list.

### 3. `in` and `mut` Parameters

Every function, method, and lambda parameter must say whether it is read-only or writable. Range-loop bindings use the same modes:

- `in T`: read-only input. Small values pass by value; larger types pass by `const` reference automatically (`CallTraits<T>::param_type`).
- `mut T`: writable reference (`T&`).

Default parameter values are not allowed—write explicit function overloads instead.

### 4. Mandatory `this.` Inside Classes

Inside any class method or constructor, always write `this.field` and `this.method()` when accessing members of the class. This makes it obvious at a glance whether an identifier is a class member or a local variable.

### 5. No Raw Pointers or `null`

`.adhd` does not allow raw pointers (`*`), address-of (`&`), arrow (`->`), `new`/`delete`, or `null`/`nullptr`. Every value and reference is valid by construction and uses `.` syntax.

When a value can be missing or an operation can fail, use:

- `Optional<T>` for optional values
- `Expected<T, E>` for operations that can fail
- `AssetRef<T>` for typed asset references

### 6. Engine Scalar, SIMD, String, and Container Types

Use NWBLot's fixed-size types instead of native C types (`bool`, `int`, `float`, `double`, `char`, `short`, `long`, `unsigned` are rejected):

- **Scalars**: `b8`, `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `isize`, `usize`, `f32`, `f64`, `void`
- **SIMD Vectors & Matrices**: Calculation registers (`VectorSingle`, `VectorDouble`, `MatrixSingle`, `MatrixDouble`), and memory-layout storage types (`f32x4`, `i32x4`, `u32x4`, `f32x3_i32`, `f32x3_u32`, `f32x3x4`, `f32x4x4`, `f64x2`, `f64x3`, `f64x4`, `i64x4`, `u64x4`, `f64x3_i64`, `f64x3_u64`, `f64x3x3`, `f64x3x4`, `f64x4x4`, plus `*u` unaligned types), with lane swizzles like `.xyz` and built-in math functions like `Dot`, `Cross`, `Normalize`, `Mul`, `Transpose`, `Inverse`, `Min`, `Max`, `Clamp`, `Lerp`, `Sqrt`, and `IsFinite`. SIMD `IsFinite` uses integer exponent-mask comparisons so its signaling-NaN test does not raise `FE_INVALID`. The compiler emits `#pragma STDC FENV_ACCESS ON` for SIMD floating-point blocks and lambdas. Other SIMD operations still need safe inputs in every evaluated lane.
- **Strings**: UTF-8 `String`, `StringView`, `CompactString`, `Name`, and `Path` with plain `"..."` string literals
- **Containers**: `Array<T, N>`, `FixedVector<T, N>`, `Vector<T>`, `HashMap<K, V>`, `HashSet<T>`, `Map<K, V>`, `Set<T>`, `List<T>`, `Deque<T>`, `Queue<T>`, `Span<T>` (read-only view), and parallel containers (`ParallelVector<T>`, `ParallelHashMap<K, V>`, `ParallelHashSet<T>`, `ParallelQueue<T>`)

### 7. Control Flow, Casts, and Parallelism

- Every local variable must be initialized when declared (`u32 count = 0u;`).
- Range `for` loops require `in` or `mut`: `for(in auto item : items){ ... }`.
- Use `if` / `else` instead of the ternary operator (`? :`).
- Every `switch` `case` and `default` branch must end with `break;` or `return;`.
- Use `cast<T>(value)` for value conversions and `bit_cast<T>(value)` for bitwise reinterpretation.
- Use `parallel_for(...)` and `parallel taskName : dependencyName{ ... }` to run work on `Core::CpuTaskScheduler`.
- Use built-in `assert(cond, "msg", ...)`, `info("msg", ...)`, `warning("msg", ...)`, and `error("msg", ...)` for diagnostics.

---

## Attributes (`[...]`)

Multiple attributes on the same declaration must be combined inside a single bracket pair (`[arena, asset("foo")]`), never stacked (`[arena][asset("foo")]`).

| Attribute | Target | What It Does |
| --- | --- | --- |
| `[serialize]` | `class` | Keeps authored field order and generates serialization and metadata support. Packing is 1 byte only when fields do not contain over-aligned built-in types. |
| `[reflect]` | `class`, `interface`, `enum`, `flag`, `field`, `method` | Emits reflection metadata for fields, methods, and enum values. |
| `[arena]` | `class` | Declares a root arena owner. Asset, subsystem, component, and system classes also require it. |
| `[asset("type_name")]` | `class`, `interface` | Declares an asset contract. An asset class combines it with `[arena]`. |
| `[component("type_name")]` | `class` | Declares an ECS runtime component; combine it with `[arena]`. |
| `[system("type_name")]` | `class` | Declares an ECS system; combine it with `[arena]`. |
| `[subsystem("type_name")]` | `class`, `field` | Declares or binds a modular scene subsystem asset. A subsystem class also requires `[arena]`. |
| `[transient]` | `field` | Excludes a runtime-only field from `[serialize]` binary reading/writing and `.nwb` metadata parsing. |
| `[core(Any\|Heavy\|Light\|MainThread)]` | `parallel`, `parallel_for` | Sets the `CpuTaskScheduler` worker cost/target preference. |
| `[priority(Normal\|Critical\|Background)]` | `parallel`, `parallel_for` | Sets the `CpuTaskScheduler` priority. |
| `[essential]` | `assert`, `info`, `warning`, `error` | Keeps the diagnostic active even in `fin` (`NWB_FINAL`) builds. |

---

## C++ Interop (`native` Blocks)

When `.adhd` code needs a C++ header or raw C++ statements:

- **Top-level native blocks**: `[header] native{ ... }` emits into the generated header, and `[source] native{ ... }` emits into the generated source. The target attribute is mandatory.
- **Statement-level `native(in a, mut b = this.field){ ... }`**: Placed inside a function or method body. Every `.adhd` variable or member used inside the C++ block is listed in `native(...)` with `in` (read-only) or `mut` (writable). The compiler checks those capture modes, but it does not analyze the C++ body. C++ constness can be shallow. The author must keep data reached through an `in` capture read-only and uphold parallel safety.

---

## CMake Integration

Targets register `.adhd` files in their `CMakeLists.txt` using `nwb_target_adhd_sources`:

```cmake
nwb_target_adhd_sources(nwb_ecs_scene
    NAMESPACE "NWB::Impl::Scene"
    SOURCES
        "${CMAKE_CURRENT_LIST_DIR}/camera_types.adhd"
        "${CMAKE_CURRENT_LIST_DIR}/components.adhd"
        "${CMAKE_CURRENT_LIST_DIR}/lighting_types.adhd"
        "${CMAKE_CURRENT_LIST_DIR}/view_types.adhd"
)
```

Notice that `.adhd` files never write `namespace` inside the source file—the target's CMake registration supplies the C++ namespace. C++ files then include the generated header by replacing `.adhd` with `.adhd.h` (for example, `#include <impl/ecs_scene/components.adhd.h>`).

---

## Where to Read More

- [`.helper/adhd.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/adhd.md) — concise authoring checklist and formatting rules.
- [`docs/adhd_language_design.md`](https://github.com/limztudio/NWBLot/blob/main/docs/adhd_language_design.md) — full `.adhd` language and compiler design reference.
- `core/metascript/adhd/` — the lexer, AST, parser, semantic analyzer, and C++ header/source code generators.
- `pipeline/adhd_compiler/` — the standalone `adhd_compiler` executable invoked during builds.
