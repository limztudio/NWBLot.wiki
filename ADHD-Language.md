# ADHD Language (`.adhd`)

`.adhd` is NWBLot's engine implementation and schema language used across most first-party code outside `global/`, `core/`, and `pipeline/adhd_compiler/`—spanning `impl/`, `pipeline/` cook tools, `utilities/`, `CoolStuff/Testbed/`, and `tests/`, alongside `.adhd` entry/helper/format modules paired with C++ files in `loader/` and `logger/`.

Instead of hand-writing repetitive C++ boilerplate for memory arenas, struct padding, binary serialization, reflection tables, and `.nwb` asset parsing, you write clean `.adhd` modules. During the build, `adhd_compiler` (`core/metascript/adhd/` and `pipeline/adhd_compiler/`, backed by `libclang`) compiles each `foo.adhd` file into generated `foo.adhd.h` and `foo.adhd.cpp` C++ files.

---

## Why NWBLot Uses `.adhd`

In a large C++ engine, application and subsystem modules often repeat the same manual work:

- threading explicit allocator or `ScratchArena` parameters through classes and helpers
- ordering class fields by hand to avoid wasted padding bytes
- writing binary serialize/deserialize functions for cooked assets
- writing `.nwb` metadata parsers, gather/merge hooks, and `AssetRef<T>` dependency collectors
- maintaining reflection tables for enums, fields, and methods
- wrapping domain C++ APIs manually instead of importing checked headers with `extern` `.adhd` bindings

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
2. **Automatic Memory Arenas (No Explicit `*Arena` Parameters)**:
   - **Explicit `*Arena` type names and parameters are prohibited in `.adhd`.** Arena-backed fields propagate automatically from their root or mother arena (hidden `::ArenaBase&` parameters in generated C++). Standalone `[arena]` roots and `[component("...")]` classes own a `GlobalArena`; `[asset("...")]` and `[subsystem("...")]` classes derive from `TypedAsset<Decl>` / `TypedAsset<Decl, Impl::ISubsystem>` and use their asset arena; `[system("...")]` classes borrow their mother arena; `[owner_result]` methods return an independently owned copy allocated from the receiver's mother arena. Because role attributes (`asset`, `subsystem`, `component`, `system`) imply arena ownership automatically, writing explicit `[arena]` alongside them is prohibited.
   - Owning containers declared as local variables inside a function are automatically bound to a function-local `ScratchArena`.
3. **Automatic Field Layout & Declaration Order (`cpp_layout` and `[ordered]` Retired)**:
   - For independent fields in an ordinary `class`, the compiler automatically reorders fields from largest alignment to smallest (`32B -> 16B -> 8B -> 4B -> 2B -> 1B`) to reduce padding, while order-dependent classes (those with destructors, out-of-line constructors, `[extensible]`/polymorphic/role bases, side-effecting initializers, user-constructed/non-trivial/`NoCopy` members, or `this`/sibling references) preserve declaration order automatically (`[ordered]` and `cpp_layout` are retired and prohibited).
   - Use `[serialize]` or `[align(alignment)]` (replacing retired `[layout(...)]`) when a class needs a stable authored field order, such as for a binary payload or aligned ABI struct. `[serialize]` uses 1-byte packing when not combined with `[align(...)]` and when its fields do not contain over-aligned built-in types.
4. **Automatic Last-Use Move & Out-of-Line Methods (`[modular]` Retired)**:
   - You never write `Move(...)` in `.adhd`. The compiler may emit `Move(...)` at a value's last use when its analysis permits it. Calls without a known signature are handled conservatively.
   - `[modular]` is retired and prohibited; out-of-line methods on non-template classes are decided automatically from bodyless method declarations.

---

## File Shape and Section Order

Every `.adhd` file uses lowercase `snake_case.adhd`, UTF-8 encoding with `CRLF` line endings, 4-space indentation, K&R braces (`class Foo{`), and 128-slash section separators (`////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////`).

Keep file sections in this top-to-bottom order:

1. `.adhd` `#include` directives (`#include <...>` or `#include "..."` for other `.adhd` modules and `global/**/*.adhd` / `core/**/*.adhd` preludes)
2. Domain `extern` bindings (`[cpp_header("<...>")]` / `[cpp_name("...")]` generated or checked with `libclang`, `register_asset`, and `namespace_wrapper` declarations; raw C++ boundary code lives in separate `.h`/`.cpp` files rather than inside `.adhd` sources)
3. File-scope `const` constants (`const u32 s_MaxCount = 64u;`), `type` aliases (`type EntityId = u64;`), and compile-time `static_assert(...)` checks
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

Inside an authored `class`, every field, constructor, destructor, operator, and method must start with `public`, `private`, or `protected`. C++-style `public:` section labels are not used. Members of an `extern class` default to `public` when no access specifier is written.

### 2. Single-Source Field Initialization

Every class field must be initialized in **one** place:

- either with an inline default value on the field (`public f32 speed = 1.0f;`), **or**
- inside the constructor body (`this.speed = s;`),
- **never both**, and never with a C++ `: speed(s)` initializer list.

### 3. Parameter Passing Modes (`in`, `mut`, `borrow`, `cpp_ref`, `noexcept_like`)

Every authored function, method, and lambda parameter must declare its mode (range-loop bindings follow the same `in` / `mut` modes; typed `extern` parameters may omit their mode, defaulting to `in`):

- `in T`: read-only input (`CallTraits<T>::param_type`: value for scalars/SIMD, `const T&` for aggregates/containers).
- `mut T`: mutable reference (`T&`).
- `in borrow T`: retains a read-only reference to the caller's lvalue (forces `const T&` even for small types in generated C++, preventing dangling temporaries).
- `in cpp_ref T`: preserves a C++ `const T&` override parameter on `[cpp_flags(unwind)]` virtual SDK overrides.
- `mut forward T` / `mut copy T` and trailing `noexcept_like(...)`: generic forwarding/owning modes and conditional exception specifications on free functions.

Authored callables prohibit default parameter values—write explicit function overloads instead. Typed `extern` declarations can represent C++ defaults with placeholders such as `= {}`, where parameters after the first default must also have defaults.

### 4. Mandatory `this.` Inside Classes

Inside any class method or constructor, always write `this.field` and `this.method()` when accessing members of the class. This makes it obvious at a glance whether an identifier is a class member or a local variable.

### 5. No Raw Pointers, `null`, `NotNull`, Explicit `*Arena`, or `native` Blocks

`.adhd` prohibits raw pointers (`*`), `NotNull`, address-of (`&`), arrow (`->`), `new`/`delete`, `null`/`nullptr`, explicit `*Arena` types or parameters, and retired `native{}` blocks. Every value and reference is valid by construction and uses `.` syntax.

When a value can be missing, borrowed, transferred, or pooled, use:

- `Optional<T>` (or `Optional<in T>` for borrowed read-only observation) for optional values
- `Expected<T, E>` (or `Expected<mut T>` where a mutable borrow is returned) for operations that can fail
- Classes inheriting from `MoveOnly` (`class Handle : MoveOnly`) with `MoveInto<T>(destination, source)` for unique transferable ownership (`[move_only]` is retired and prohibited)
- `Shared<T>`, `SharedPool`, and `PlanReservation<Control, Plan>` for pooled/shared or reserved resources
- `AssetRef<T>` for typed asset references

### 6. Engine Scalar, SIMD, String, and Container Types

Use NWBLot's fixed-size types instead of native C types (`bool`, `int`, `float`, `double`, `char`, `short`, `long`, `unsigned` are rejected):

- **Scalars**: `b8`, `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `isize`, `usize`, `f32`, `f64`, `void`
- **SIMD Vectors & Matrices**: Calculation registers (`VectorSingle`, `VectorDouble`, `MatrixSingle`, `MatrixDouble`), and memory-layout storage types (`f32x4`, `i32x4`, `u32x4`, `f32x3_i32`, `f32x3_u32`, `f32x3x4`, `f32x4x4`, `f64x2`, `f64x3`, `f64x4`, `i64x4`, `u64x4`, `f64x3_i64`, `f64x3_u64`, `f64x3x3`, `f64x3x4`, `f64x4x4`, plus `*u` unaligned types), with lane swizzles like `.xyz` and built-in math functions like `Dot`, `Cross`, `Normalize`, `Mul`, `Transpose`, `Inverse`, `Min`, `Max`, `Clamp`, `Lerp`, `Sqrt`, and `IsFinite`. SIMD `IsFinite` uses integer exponent-mask comparisons so its signaling-NaN test does not raise `FE_INVALID`. The compiler emits `#pragma STDC FENV_ACCESS ON` for SIMD floating-point blocks and lambdas. Other SIMD operations still need safe inputs in every evaluated lane.
- **Strings & Platform Text**: UTF-8 `String`, `StringView`, `CompactString`, `Name`, `Path`, `PlatformStringView`, and `PlatformTextLiteral("...")` with plain `"..."` string literals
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

Multiple attributes on the same declaration must be combined inside a single bracket pair (`[align(16), serialize]`, `[arena, friend(Peer)]`), never stacked (`[align(16)][serialize]`). Retired attributes (`[modular]`, `[ordered]`, `[layout(...)]`, `[move_only]`, `cpp_layout`) and redundant forms (`[arena]` on role classes, `[reflect]` on `enum`/`flag`/`interface`/`interface` methods/`public` members/`[serialize]`/`[asset]`/`[component]`) are prohibited.

| Attribute | Target | What It Does |
| --- | --- | --- |
| `[serialize]` | `class` | Keeps authored field order and generates serialization, reflection, and metadata support. Packing is 1 byte when not combined with `[align(...)]` and when fields do not contain over-aligned built-in types. |
| `[align(N)]` | `class` | Replaces retired `[layout(N)]`. Enforces explicit power-of-two alignment and preserves ABI field order without reordering. |
| `[extensible]` | `class` | Enables non-template single-inheritance polymorphic class hierarchies with virtual destruction. |
| `[friend(Peer...)]` | `class` | Grants C++ `friend` access between named `.adhd` peer classes. |
| `[reflect]` | non-`[serialize]`/non-`[asset]`/non-`[component]` `class`, non-`public` field/method | Emits reflection metadata explicitly where not automatic (`enum`, `flag`, `interface`, `interface` methods, `public` members, and `[serialize]`/`[asset]`/`[component]` classes reflect automatically). |
| `[arena]` | `class` | Declares a standalone root arena owner. Prohibited alongside `[asset]`, `[component]`, `[system]`, and `[subsystem]`, which imply arena ownership automatically. |
| `[asset("type_name")]` | `class`, `interface` | Declares an asset contract (implies arena ownership and automatic reflection on classes; do not combine with `[arena]`). |
| `[component("type_name")]` | `class` | Declares an ECS runtime component (implies arena ownership and automatic reflection; do not combine with `[arena]`). |
| `[system("type_name")]` | `class` | Declares an ECS system (implies arena ownership; do not combine with `[arena]`). |
| `[subsystem("type_name")]` | `class` | Declares a modular scene subsystem asset derived from `TypedAsset<Decl, Impl::ISubsystem>` (implies arena ownership; class-only, do not combine with `[arena]`). |
| `[transient]` | `field` | Excludes a runtime-only field from `[serialize]` binary reading/writing and `.nwb` metadata parsing. |
| `[owner_result]` | `method` | Allocates the returned copy from the receiver's mother arena instead of the caller's temporary arena. |
| `[cpp_name("...")]`, `[cpp_header("<...>")]`, `[cpp_flags(...)]`, `[cpp_unwind]`, `[cpp_base(...)]` | `extern` / override | Maps `.adhd` declarations onto existing C++ headers/types/functions (`self_defaulted`, `small_value`, `borrow_view`, `binary_serializable`, `arena_first_ctor`, `arena_omit_ctor`, `abstract`, etc.) and SDK virtual bases/overrides. |
| `[cook_setup]`, `[cook_registrar]`, `[cook_sidecar(ext)]`, `[cook_entry(...)]`, `[asset_writer]`, `[gather_merge]`, `[volume_prepare]` | free function | Declares asset pipeline auto-registration hooks for sidecars, cookers, serializers, duplicate merges, and volume preparation. |
| `[core(Any\|Heavy\|Light\|MainThread)]` | `parallel`, `parallel_for` | Sets the `CpuTaskScheduler` worker cost/target preference. |
| `[priority(Normal\|Critical\|Background)]` | `parallel`, `parallel_for` | Sets the `CpuTaskScheduler` priority. |
| `[essential]` | `assert`, `info`, `warning`, `error` | Keeps the diagnostic active even in `fin` (`NWB_FINAL`) builds. |

File-scope `static_assert(...)` checks (`size_of<T>()`, `align_of<T>()`, `offset_of<T>(field)`, `is_standard_layout<T>()`, `is_trivially_copyable<T>()`, `is_nothrow_call`, etc.) validate binary/GPU contracts at C++ compile time. Top-level `register_asset Type using Registrar;` registers asset codecs/families in the owning module, and `namespace_wrapper MACRO;` exports domain namespace macros from public umbrellas.

---

## Header Ingestion, `extern` Bindings, and C++ Boundaries

- **`native` blocks are retired and prohibited everywhere**: `[header] native{ ... }`, `[source] native{ ... }`, and statement-level `native(...){ ... }` are rejected by `adhd_compiler` (`"native"` is a prohibited top-level and statement keyword).
- **Separate C++ boundary files + typed `extern` bindings**: Place genuine C++, OS, or third-party SDK entry/interop code in dedicated `.h`/`.cpp` files (such as `loader/main.cpp` + `loader/project_entry.h` or `logger/` C++ implementations) and bind them through checked domain `.h` headers + `extern` `.adhd` declarations imported by `core/metascript/adhd/clang/` (`adhd_compiler --cpp-header` / `--emit-cpp-externs`), alongside the split compiler preludes (`export_global_prelude.adhd` / `export_core_prelude.adhd`, X-macro tables, and per-header `global/**/*.adhd` / `core/**/*.adhd` preludes).

---

## CMake Integration

Targets register `.adhd` files in their `CMakeLists.txt` using `nwb_target_adhd_sources` (and `nwb_target_console_entry` for `.adhd` CLI tools backed by `utilities/cli/`):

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
- [`.helper/standard.md`](https://github.com/limztudio/NWBLot/blob/main/.helper/standard.md) — C++/`.adhd` formatting, naming, and strict no-explanatory-comments rules.
- [`docs/adhd_language_design.md`](https://github.com/limztudio/NWBLot/blob/main/docs/adhd_language_design.md) — full `.adhd` language and compiler design reference.
- `core/metascript/adhd/` — the lexer, AST, parser, `libclang` header importer (`clang/`), split prelude/export tables (`export_global_prelude.adhd`, `export_core_prelude.adhd`), semantic analyzer, and C++ header/source code generators.
- `pipeline/adhd_compiler/` — the standalone `adhd_compiler` executable invoked during builds.
