# Type System

Zig has a static, strongly-typed type system with compile-time type reflection. Types are first-class values that can be manipulated at compile time via [[Comptime]].

## Summary

Zig's type system includes primitives (integers, floats, booleans), composite types ([[Structs]], [[Unions]], [[Enums]], [[Arrays-and-Slices|arrays]]), [[Pointers]], [[Optionals]], [[Error-Handling|error sets]], and `void`. Types can be created and inspected at compile time.

## Explanation

### Primitive Types

| Type | Description |
|------|-------------|
| `u8`, `u16`, `u32`, `u64`, `u128` | Unsigned integers |
| `i8`, `i16`, `i32`, `i64`, `i128` | Signed integers |
| `usize` | Pointer-sized unsigned integer |
| `isize` | Pointer-sized signed integer |
| `f16`, `f32`, `f64`, `f128` | Floating point |
| `bool` | Boolean (`true` or `false`) |
| `void` | Empty type (no value) |
| `noreturn` | Never returns (for infinite loops, `@panic`, `exit`) |
| `type` | The type of types (used in generic code) |
| `anyopaque` | Opague type (like C's `void`) |
| `comptime_int` | Compile-time arbitrary precision integer |
| `comptime_float` | Compile-time arbitrary precision float |

### Type Coercion

Implicit coercions happen in limited, safe situations:

- `*T` → `*const T` (adding const)
- `[N]T` → `[]const T` (array to slice)
- `T` → `?T` (wrapping in optional)
- `T` → `E!T` (wrapping in error union)

Explicit conversions use builtins:

- `@as(T, value)` — Cast to type T (compile-time checked)
- `@intCast(value)` — Integer truncation/widening
- `@floatCast(value)` — Float conversion
- `@ptrCast(ptr)` — Pointer type conversion (unsafe)
- `@enumFromInt` and `@intFromEnum` — Enum-integer conversion
- `@truncate` — Bit-truncating integer cast
- `@bitCast` — Reinterpret bits as another type (unsafe)

### Compile-Time Types

```zig
const T = u32;                    // T is a type at compile time
const slice: []const T = &[_]T{ 1, 2, 3 };

fn Vector(comptime T: type, comptime len: usize) type {
    return [len]T;
}
```

### Related Concepts

- [[Comptime]] — Types as comptime values, `@TypeOf`, `@typeInfo`.
- [[Generics]] — Type parameterization.
- [[Coercion-and-Casting]] — Detailed coercion and casting rules.
- [[Structs]] — Composite type definitions.
- [[Arrays-and-Slices]] — Sequence types.
