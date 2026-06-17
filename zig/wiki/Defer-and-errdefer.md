# Defer and errdefer

`defer` and `errdefer` provide scoped resource cleanup without destructors or RAII. A `defer` statement runs when the enclosing scope exits (for any reason). An `errdefer` runs only if the scope exits with an [[Error-Handling|error]].

## Summary

Zig has no destructors. Instead, `defer` and `errdefer` place cleanup code next to the resource acquisition, making resource management explicit and local. This follows the "no hidden control flow" principle.

## Explanation

### defer

```zig
const file = try std.fs.cwd().openFile("foo.txt", .{});
defer file.close();  // runs when scope exits

// use file...
```

- `defer` runs in reverse order of declaration (LIFO).
- Runs on both normal exit and error exit.
- Never runs on `@panic` (but `defer` in the panicking frame still runs once).

### errdefer

```zig
const file = try std.fs.cwd().openFile("foo.txt", .{});
errdefer file.close();  // runs only if an error is returned

const buf = try allocator.alloc(u8, 1024);
errdefer allocator.free(buf);  // clean up buf only if later code fails
```

- Only runs when the scope exits with an error.
- Ideal for partial initialization cleanup.

### Patterns

```zig
fn example() !void {
    const a = try allocator.alloc(u8, 10);
    defer allocator.free(a);

    const b = try allocator.alloc(u8, 20);
    defer allocator.free(b);

    // both a and b are freed (in reverse order) regardless of errors
}
```

### Related Concepts

- [[Error-Handling]] — `errdefer` depends on error semantics.
- [[Memory-Management]] — `defer` is the primary cleanup mechanism.
- [[Functions]] — Early returns and cleanup ordering.
- [[Allocators]] — `defer allocator.free()` is the standard pattern.
