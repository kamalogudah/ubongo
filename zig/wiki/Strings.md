# Strings

Zig does not have a dedicated string type. Strings are represented as slices of bytes — specifically `[]const u8` for immutable UTF-8 text. There is no implicit null terminator; sentinel-terminated slices are available for C interop.

## Summary

A Zig string is just a `[]const u8` slice. String literals are compile-time-known, null-terminated byte arrays coerced to `[]const u8`. C interop uses sentinel-terminated slices (`[:0]const u8`) which guarantee a trailing `\0`.

## Explanation

### String Literals

```zig
const greeting: []const u8 = "Hello, Zig!";
```

- String literals are `*const [N:0]u8` (pointer to a null-terminated array).
- They coerce to `[]const u8` (non-null-terminated slice) or `[:0]const u8` (null-terminated slice).

### UTF-8

Zig strings are UTF-8 encoded by convention. The standard library provides `std.unicode` for codepoint iteration, but slicing a string does NOT guarantee valid Unicode — it operates on raw bytes.

### C Strings

For [[C-Interop]]:
- `[:0]const u8` — a slice with a guaranteed null terminator, compatible with C's `const char*`.
- `@cImport` functions typically expect `[*c]const u8` (C pointer).

### String Operations

```zig
const std = @import("std");
const result = std.mem.eql(u8, "abc", "abc");  // true
const joined = try std.mem.concat(allocator, u8, &["hello", " ", "world"]);
const copied = try std.unicode.utf8ToUtf16Alloc(allocator, "hello");
```

### Related Concepts

- [[Arrays-and-Slices]] — Strings are `[]const u8` slices.
- [[Pointers]] — Sentinel-terminated and C pointers.
- [[C-Interop]] — Translating between Zig strings and C strings.
- [[Filesystem-and-IO]] — Reading/writing string data.
