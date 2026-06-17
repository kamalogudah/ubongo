# Pointers

Zig has several pointer types for different use cases. Unlike C, Zig pointers never allow null — use [[Optionals]] (`?*T`) for nullable pointers. Pointer arithmetic is opt-in via many-item pointers (`[*]T`).

## Summary

| Pointer Type        | Syntax      | Description                                    |
|---------------------|-------------|------------------------------------------------|
| Single-item pointer | `*T`        | Points to exactly one `T` (no arithmetic)      |
| Many-item pointer   | `[*]T`      | Points to N contiguous `T` values (arithmetic) |
| Slice               | `[]T`       | Fat pointer: `[*]T` + length (see [[Arrays-and-Slices]]) |
| C pointer           | `[*c]T`     | Compatible with C pointers (nullable, arithmetic) |
| Sentinel pointer    | `[*:0]T`    | Many-item with a sentinel terminator            |

## Explanation

### Single-item Pointer (`*T`)

```zig
var x: u32 = 42;
const ptr: *u32 = &x;
ptr.* = 99;  // dereference to write
```

- Cannot be null. Use `?*T` for nullable.
- No pointer arithmetic allowed.

### Many-item Pointer (`[*]T`)

```zig
const arr: [4]u8 = [_]u8{ 1, 2, 3, 4 };
const ptr: [*]const u8 = &arr;
```

- Supports `ptr + offset`, `ptr - offset`, `ptr[offset]`.
- Length is NOT tracked at runtime.
- Often converted to a slice: `ptr[0..len]`.

### Pointers as Function Parameters

To mutate a caller's variable, accept `*T`:

```zig
fn increment(value: *u32) void {
    value.* += 1;
}
```

### Pointer Conversion

- `&` creates a pointer from a variable.
- `@ptrCast` converts between pointer types (unsafe).
- `@intFromPtr` and `@ptrFromInt` convert between pointers and integers.
- Slices can be decomposed: `slice.ptr` gives the `[*]T`, `slice.len` gives the length.

### Related Concepts

- [[Optionals]] — `?*T` for nullable pointers.
- [[Arrays-and-Slices]] — Fat-pointer representation.
- [[Memory-Management]] — `allocator.alloc` returns a slice; `allocator.create` returns `*T`.
- [[C-Interop]] — `[*c]T` for C compatibility.
- [[Type-System]] — Pointer type coercion rules.
