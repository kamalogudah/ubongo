# Structs

Structs in Zig are user-defined composite types that group related data and functions together. They serve as the primary mechanism for object-oriented-style programming without inheritance.

## Summary

Structs are declared with the `struct` keyword. Fields can have default values, and functions can be namespaced inside a struct to serve as methods. Structs support `pub` visibility per field and per method, and they compose via has-a relationships rather than is-a inheritance.

## Explanation

```zig
const Vec2 = struct {
    x: f32 = 0.0,
    y: f32 = 0.0,

    pub fn length(self: Vec2) f32 {
        return @sqrt(self.x * self.x + self.y * self.y);
    }
};
```

Key aspects:

- **Fields**: Comma-separated, each with a type and optional default value.
- **Methods**: Functions placed inside the struct's namespace. The first parameter is conventionally `self` (passed by value or by [[Pointers|pointer]]).
- **`pub` control**: Both fields and methods default to private; `pub` exposes them to the importing module.
- **No inheritance**: Zig uses composition instead. Combine structs as fields.
- **No destructors**: Cleanup is explicit via `defer` (see [[Defer-and-errdefer]]).
- **Default field values**: Fields can have defaults, and they can call functions (even those that return different types per-field).

### Structs and Memory

Structs are value types — they live on the [[Memory-Management|stack]] by default. For heap allocation, use pointers with [[Allocators]].

```zig
const ptr = try allocator.create(MyStruct);
defer allocator.destroy(ptr);
```

### Related Concepts

- [[Unions]] — Similar layout but only one active field.
- [[Enums]] — Named integer constants, often used with switches.
- [[Functions]] — Methods as namespaced functions.
- [[Pointers]] — Pointer to struct, `self` by reference.
- [[Generics]] — Structs can be generic with `anytype` or `comptime` parameters.
