# Allocators

Allocators in Zig implement the `std.mem.Allocator` interface, providing `alloc`, `free`, `realloc`, and `create`/`destroy` helper methods. Different allocators serve different tradeoffs: speed, safety, memory overhead, and thread safety.

## Summary

Zig's standard library provides several allocators out of the box. Every function that allocates memory takes an `Allocator` parameter — this makes allocation explicit and allows callers to choose the right strategy for their context.

## Explanation

### Allocator Interface

```zig
const allocator = std.heap.page_allocator;
const buf = try allocator.alloc(u8, 100);
defer allocator.free(buf);

const ptr = try allocator.create(MyStruct);
defer allocator.destroy(ptr);
```

### Built-in Allocators

| Allocator | Description |
|-----------|-------------|
| `page_allocator` | Direct OS-page allocator. Simple, but slow and wastes memory per allocation. |
| `arena_allocator` | Allocates into an arena; free all at once with `deinit()`. Great for short-lived work. |
| `fixed_buffer_allocator` | Allocates from a fixed byte buffer. Fast, deterministic, no OS calls. |
| `stack_fallback_allocator` | Tries a fixed buffer first; falls back to a child allocator. Best-effort stack allocation. |
| `heap_allocator` (or `std.heap.GeneralPurposeAllocator`) | General-purpose allocator. Use as the primary allocator in most programs. |
| `c_allocator` | Wraps C's `malloc`/`free`. Use when interoping with C code. |
| `thread_safe_allocator` | Wraps any allocator with a mutex for thread safety. |

### GeneralPurposeAllocator

```zig
var gpa = std.heap.GeneralPurposeAllocator(.{}){};
defer _ = gpa.deinit();
const allocator = gpa.allocator();
```

This is the recommended primary allocator for most applications. In debug mode, it detects double-frees, leaks, and buffer overruns.

### Choosing an Allocator

- **Development**: `GeneralPurposeAllocator` with safety checks enabled.
- **High-performance server**: `GeneralPurposeAllocator` with safety off, or a custom allocator.
- **Short-lived task**: `ArenaAllocator` — free everything at once.
- **Embedded/no OS**: `FixedBufferAllocator` over a static buffer.
- **C interop**: `c_allocator`.

### Related Concepts

- [[Memory-Management]] — Stack vs heap, ownership patterns.
- [[Data-Structures]] — ArrayList, HashMap, etc. take an allocator.
- [[C-Interop]] — `c_allocator` for C library compatibility.
- [[Debugging]] — GPA detects memory errors in debug mode.
- [[Threads]] — Thread-safe allocator wrappers.
