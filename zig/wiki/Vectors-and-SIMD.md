# Vectors and SIMD

Zig provides built-in vector types for SIMD (Single Instruction, Multiple Data) operations. Vectors allow operating on multiple data elements in parallel using CPU SIMD instructions.

## Summary

`@Vector(len, T)` defines a vector of `len` elements of type `T`. Most arithmetic operators work element-wise on vectors. `@reduce` combines vector elements into a scalar. Zig auto-vectorizes many operations, but explicit vectors give precise control.

## Explanation

### Vector Declaration

```zig
const a: @Vector(4, f32) = @splat(1.0);   // [1.0, 1.0, 1.0, 1.0]
const b: @Vector(4, f32) = [_]f32{ 1, 2, 3, 4 };
```

### Element-Wise Operations

```zig
const sum = a + b;          // element-wise addition
const product = a * b;      // element-wise multiplication
const cmp = a < b;          // element-wise comparison (@Vector(4, bool))
```

### Reduction

```zig
const sum = @reduce(.Add, a);   // sum of all elements
const max = @reduce(.Max, a);   // maximum element
const min = @reduce(.Min, a);   // minimum element
```

### Swizzling and Shuffling

```zig
const shuffled = @shuffle(f32, a, b, @Vector(4, i32){ 3, 2, 1, 0 });
```

### Converting Between Vectors and Arrays

```zig
const arr: [4]f32 = @bitCast(a);    // vector to array
const vec: @Vector(4, f32) = arr;   // implicit coercion
```

### Related Concepts

- [[Comptime]] — Vector lengths are comptime-known.
- [[Arrays-and-Slices]] — Related to vectors via `@bitCast`.
- [[Performance-Optimization]] — SIMD for data-parallel workloads.
