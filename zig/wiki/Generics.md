# Generics

Zig achieves generic programming through [[Comptime]] parameterization. Instead of a separate generics system, Zig uses `anytype` parameters, `comptime` type parameters, and compile-time reflection to write code that works with many types.

## Summary

Generics in Zig are not a distinct feature — they fall out naturally from comptime execution. A function taking `anytype` is compiled separately for each concrete type it's called with. A struct can take `comptime T: type` to parameterize its fields and methods.

## Explanation

### Generic Functions

```zig
fn max(comptime T: type, a: T, b: T) T {
    return if (a > b) a else b;
}

const m = max(u32, 5, 10);  // T = u32
```

With `anytype` (shorthand):

```zig
fn max(a: anytype, b: @TypeOf(a)) @TypeOf(a) {
    return if (a > b) a else b;
}
```

### Generic Structs

```zig
fn Stack(comptime T: type) type {
    return struct {
        const Self = @This();
        items: []T,
        len: usize,

        pub fn push(self: *Self, item: T) !void {
            // ...
        }
    };
}
```

Usage:

```zig
const IntStack = Stack(u32);
var stack = IntStack{ .items = buffer, .len = 0 };
```

### Compile-Time Duck Typing

Zig's generics are duck-typed at compile time. A generic function works with any type that supports the operations used in the function body:

```zig
fn add(a: anytype, b: @TypeOf(a)) @TypeOf(a) {
    return a + b;  // works with any type that has +
}
```

Type errors manifest when the function is instantiated, not when it's defined.

### Related Concepts

- [[Comptime]] — The engine powering generics.
- [[Functions]] — `anytype` parameter syntax.
- [[Structs]] — Generic struct creation via type-returning functions.
- [[Arrays-and-Slices]] — Comptime-known lengths enable generic buffers.
- [[Data-Structures]] — Many std lib data structures (ArrayList, HashMap) are generic.
