# Performance Optimization

Zig is designed for high-performance systems programming with zero-cost abstractions. Optimization is controlled via build modes, and the language provides features like [[Comptime]] evaluation, explicit memory layout, and SIMD ([[Vectors-and-SIMD]]) to maximize performance.

## Summary

Zig's performance model is "you only pay for what you use". There are no hidden allocations, no hidden control flow, and no garbage collection. Optimization modes range from Debug (fast compile, no optimization) to ReleaseFast (aggressive optimization, no safety checks).

## Explanation

### Build Modes

| Mode | Optimizations | Safety Checks | Use Case |
|------|--------------|---------------|----------|
| Debug | `-O0` | Full | Development |
| ReleaseSafe | `-O2` | Yes | Production with safety |
| ReleaseFast | `-O3` | No | Maximum speed |
| ReleaseSmall | `-Os` | No | Minimal binary size |

### Zero-Cost Abstractions

- [[Generics]] with comptime: no runtime dispatch overhead.
- [[Optionals]]: zero overhead when the type fits in a register (null is address 0).
- [[Error-Handling]]: errors are integers, no stack unwinding.
- `defer`: same cost as manual cleanup.

### Comptime Evaluation

Moving computations to compile time with [[Comptime]] eliminates runtime work:

```zig
const lookup_table = comptime blk: {
    var table: [256]u32 = undefined;
    for (&table, 0..) |*val, i| {
        val.* = compute(i);  // computed at compile time
    }
    break :blk table;
};
```

### Inline Hints

```zig
fn process(comptime inline_hint: bool) void {
    if (inline_hint) {
        // compiler more likely to inline
    }
}
```

### Related Concepts

- [[Build-System]] — Optimization option configuration.
- [[Comptime]] — Compile-time computation.
- [[Allocators]] — Choosing the right allocator for performance.
- [[Vectors-and-SIMD]] — Data-level parallelism.
- [[Memory-Management]] — Stack vs heap performance tradeoffs.
