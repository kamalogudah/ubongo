# Testing

Zig has a built-in test framework. Tests are annotated with the `test` keyword and compiled with `zig test`. The standard library provides `std.testing` with helper functions like `expect`, `expectEqual`, and `expectError`.

## Summary

Tests are blocks of code marked `test "name" { ... }`. They are stripped from release builds unless explicitly included. The `std.testing` module provides assertion utilities, and the [[Build-System]] integrates test execution via `b.addTest()`.

## Explanation

### Basic Test

```zig
const std = @import("std");
const expect = std.testing.expect;

test "basic arithmetic" {
    try expect(2 + 2 == 4);
}
```

### Running Tests

```sh
zig test src/main.zig          # run all tests in the file
zig build test                 # if using build.zig
```

### Test Infrastructure

```zig
test "allocator test" {
    const allocator = std.testing.allocator;  // GPA with leak detection
    const buf = try allocator.alloc(u8, 10);
    defer allocator.free(buf);
}
```

- `std.testing.allocator` detects memory leaks automatically.
- `std.testing.expectEqual` compares values and prints a diff on failure.
- `std.testing.expectError` asserts that a specific error is returned.

### Test Organization

- Tests are placed next to the code they test (same file).
- Private functions are tested alongside public ones.
- Multiple test files are registered in `build.zig` via `b.addTest()`.

### Related Concepts

- [[Build-System]] — `b.addTest()` to include test files.
- [[Debugging]] — Using `std.debug.print` in tests.
- [[Comptime]] — Tests can verify compile-time behavior.
- [[Allocators]] — `std.testing.allocator` for leak detection.
