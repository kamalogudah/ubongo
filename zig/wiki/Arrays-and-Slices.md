# Arrays and Slices

Arrays and slices are the two primary sequence types in Zig. Arrays have a fixed compile-time-known length; slices are a fat pointer (pointer + length) pointing to a contiguous region of memory.

## Summary

- **Arrays** (`[N]T`): Fixed-length, known at compile time. Stored inline (on the stack by default). Often used with [[Comptime]] to generate data.
- **Slices** (`[]T`): A pointer to `T` plus a length. Dynamically sized at runtime. The workhorse for accessing heap-allocated [[Memory-Management|memory]] from [[Allocators]].

## Explanation

### Arrays

```zig
const arr: [4]u8 = [4]u8{ 1, 2, 3, 4 };
const inferred = [_]u8{ 1, 2, 3, 4 };  // comptime-inferred length
```

- Arrays are value types — assigning one copies the entire contents.
- `arr.len` gives the compile-time-known length.
- Out-of-bounds access is detected at runtime in safety-checked builds.

### Slices

```zig
const slice: []const u8 = arr[0..2];  // slice of first 2 elements
```

- Slices are fat pointers: `{ ptr: [*]T, len: usize }`.
- They can be reassigned (re-pointed) unlike arrays.
- `slice.len` gives the runtime length.
- Range selectors (`arr[0..2]`, `arr[0..]`) create slices.
- Bounds are checked at runtime in safe modes.

### Multidimensional Arrays

```zig
const matrix: [3][4]f32 = [_][4]f32{
    [_]f32{ 1, 2, 3, 4 },
    ...
};
```

### Related Concepts

- [[Strings]] — Zig strings are `[]const u8` slices.
- [[Pointers]] — Many-item pointers (`[*]T`) vs slices.
- [[Memory-Management]] — `allocator.alloc(T, n)` returns a slice.
- [[Control-Flow]] — `for` iterates over arrays and slices.
- [[Comptime]] — Array lengths are comptime-known.
