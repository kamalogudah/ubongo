# Standard Library

Zig's standard library (`std`) provides fundamental types, data structures, I/O, and system interfaces. It is designed to be explicit about allocations via [[Allocators]] and avoids hidden control flow.

## Summary

The standard library is accessed via `@import("std")`. It covers memory management, filesystem I/O, networking, hashing, sorting, threading, and C interop. Every allocation-capable function takes an `Allocator` parameter.

## Explanation

### Core Modules

| Module | Description |
|--------|-------------|
| `std.mem` | Memory operations (copy, equal, indexOf, Allocator interface) |
| `std.io` | Reader/Writer abstractions, buffered I/O |
| `std.fs` | Filesystem operations (open, read, write, iterate) |
| `std.heap` | Allocator implementations (see [[Allocators]]) |
| `std.ArrayList` | Dynamic array (see [[Data-Structures]]) |
| `std.AutoHashMap` | Hash map with string keys |
| `std.Thread` | Thread spawning and synchronization (see [[Threads]]) |
| `std.net` | Network operations (TCP, UDP) |
| `std.json` | JSON parsing and serialization |
| `std.crypto` | Cryptographic primitives |
| `std.testing` | Test utilities (see [[Testing]]) |
| `std.unicode` | Unicode processing |
| `std.sort` | Sorting algorithms |

### Reader/Writer Pattern

```zig
const reader = file.reader();
const writer = file.writer();
try writer.print("value: {d}\n", .{42});
```

This pattern recurs throughout the library — any data source/sink can be wrapped in a reader/writer.

### Error Handling Convention

Standard library functions that can fail return [[Error-Handling|error unions]] (`!T`). Error sets are often named and documented per function.

### Related Concepts

- [[Allocators]] — Every allocation takes an allocator.
- [[Filesystem-and-IO]] — File operations, buffered I/O.
- [[Data-Structures]] — Standard data structure implementations.
- [[Testing]] — `std.testing` utilities.
- [[Debugging]] — `std.debug` logging and assertions.
