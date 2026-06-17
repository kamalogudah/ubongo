# Memory Management

Zig requires explicit memory management. There is no garbage collector, no automatic reference counting, and no hidden allocations. Every allocation is performed through an explicit [[Allocators|allocator]] interface.

## Summary

Memory in Zig lives either on the stack (default for local variables, arrays, and structs) or on the heap (via allocators). The programmer decides when and how memory is allocated and freed. `defer` and `errdefer` provide scoped cleanup without destructors.

## Explanation

### Stack Memory

Local variables, fixed-size [[Arrays-and-Slices|arrays]], and [[Structs]] live on the stack. They are automatically reclaimed when the scope exits.

```zig
fn example() void {
    var buffer: [1024]u8 = undefined;  // 1 KB on the stack
}
```

### Heap Memory

The heap is accessed through [[Allocators]]:

```zig
const allocator = std.heap.page_allocator;
const memory = try allocator.alloc(u8, 1024);
defer allocator.free(memory);
```

### Lifetime Management

- `defer` runs at scope exit — use it to free memory.
- `errdefer` runs only if the scope exits with an [[Error-Handling|error]].
- There are no destructors. Cleanup is always explicit.

### Ownership

Zig doesn't enforce ownership at the type system level (like Rust), but the pattern is:
- The function that allocates memory is responsible for freeing it.
- Pass allocators to functions that need to allocate.
- Document ownership conventions in code.

### Allocator Interface

Every allocator conforms to the `std.mem.Allocator` interface (see [[Allocators]]):

```zig
const mem = try allocator.alloc(u8, size);
allocator.free(mem);
const new_mem = try allocator.realloc(mem, new_size);
```

### Related Concepts

- [[Allocators]] — Types of allocators and when to use each.
- [[Defer-and-errdefer]] — Scope-based cleanup.
- [[Pointers]] — Heap-allocated data is accessed through pointers.
- [[Memory-Management]] — Stack vs heap tradeoffs.
