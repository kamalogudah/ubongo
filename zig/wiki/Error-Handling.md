# Error Handling

Zig uses error unions for fallible operations. An error union type `E!T` is either an error from set `E` or a successful value of type `T`. This gives C-level performance with structured error handling.

## Summary

Zig's error handling is based on error sets and error unions. Errors are lightweight values (not exceptions) — they don't allocate, don't unwind the stack, and can be propagated with `try` or handled with `catch`. `errdefer` provides conditional cleanup on error paths.

## Explanation

### Error Sets

```zig
const FileError = error{
    NotFound,
    PermissionDenied,
    IoError,
};
```

Error sets are types that enumerate possible error conditions. They can be merged with `||`:

```zig
const Combined = FileError || ParseError;
```

### Error Unions

```zig
fn readFile(path: []const u8) ![]u8 {
    // may return an error or a slice
}

fn readFile(path: []const u8) FileError![]u8 {
    // narrower error set
}
```

### Propagation

```zig
fn process() !void {
    const data = try readFile("foo.txt");  // propagate error
    // use data...
}
```

`try` returns the error immediately if the result is an error, otherwise unwraps the value.

### Handling

```zig
const result = mightFail() catch |err| {
    // handle the error
    return;  // or @panic, or re-raise: return err
};
```

`catch` provides a fallback or handler when an error occurs.

### errdefer

```zig
const file = try openFile();
errdefer file.close();  // runs only if this scope exits with an error
// do work; if anything fails, file is closed automatically
```

### Global Error Set

`anyerror` is the global error set that all error sets coerce into (but going the other way requires explicit handling). Use it in signatures when you don't want to commit to a specific set.

### Related Concepts

- [[Defer-and-errdefer]] — Cleanup patterns.
- [[Optionals]] — `?T` is similar to `!T` but without error information.
- [[Control-Flow]] — `if (error_union) |val| else |err|` and `while`.
- [[Type-System]] — Error sets as types, coercion rules.
