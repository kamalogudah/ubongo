# Debugging

Zig provides built-in debugging facilities: `std.debug.print` for logging, `@breakpoint` for debugger integration, and `@TypeOf` for type introspection. The [[Allocators|GeneralPurposeAllocator]] detects memory errors in debug mode.

## Summary

Debugging in Zig uses a combination of print-based logging, LLDB/GDB integration, and compile-time reflection. The compiler's safety checks (bounds checking, integer overflow detection, null checks) catch many bugs at runtime in debug mode.

## Explanation

### Print Debugging

```zig
const std = @import("std");
std.debug.print("x = {d}, name = {s}\n", .{ x, name });
```

- `std.debug.print` writes to stderr.
- Format specifiers: `{d}` (integer), `{s}` (string), `{any}` (any type, debug-printed).

### @TypeOf and @typeInfo

```zig
const T = @TypeOf(value);
std.debug.print("type: {s}\n", .{@typeName(T)});
```

See [[Comptime]] for compile-time type reflection.

### Safety Checks

In Debug and ReleaseSafe modes:

- Bounds checking on array/slice access
- Integer overflow detection
- Null pointer detection on `.?`
- Stack buffer overflow detection
- Double-free and leak detection via GPA (see [[Allocators]])

### Debugger Integration

```zig
@breakpoint();  // triggers a debugger breakpoint (SIGTRAP)
```

Use with LLDB or GDB:

```sh
zig build                         # compile with debug info
lldb ./zig-out/bin/myapp          # or gdb
```

### Memory Debugging

```zig
var gpa = std.heap.GeneralPurposeAllocator(.{}){};
defer {
    const leaked = gpa.deinit();
    if (leaked) @panic("Memory leak detected");
}
const allocator = gpa.allocator();
```

### Related Concepts

- [[Testing]] — Systematic verification with `std.testing`.
- [[Allocators]] — GPA memory error detection.
- [[Comptime]] — Type introspection with `@TypeOf`.
- [[Standard-Library]] — `std.debug` and `std.log` modules.
