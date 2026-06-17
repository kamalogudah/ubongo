# C Interoperability

Zig is designed for seamless C interop. It can import C headers directly, link against C libraries, and expose Zig functions with C calling conventions — all without a binding generator.

## Summary

`@cImport`, `@cInclude`, and `@cDefine` allow Zig to parse C header files and produce matching Zig declarations. `translate-c` takes a C source file and produces equivalent Zig code. Linking C libraries is handled in the [[Build-System]] with `linkSystemLibrary`.

## Explanation

### Importing C Headers

```zig
const c = @cImport({
    @cInclude("stdio.h");
    @cDefine("NDEBUG", {});
});

pub fn main() void {
    _ = c.printf("Hello from C!\n");
}
```

### translate-c

Command line: `zig translate-c file.c` outputs Zig code with matching types and functions.

### C Types in Zig

Zig provides C-compatible type aliases:

```zig
const c_int = std.c.c_int;      // int
const c_long = std.c.c_long;    // long
const c_uint = std.c.c_uint;    // unsigned int
const char = u8;                // char
```

C pointers use `[*c]T` — nullable, supports arithmetic, compatible with both `*T` and `?*T`.

### Linking C Libraries

```zig
// In build.zig
exe.linkSystemLibrary("z");     // link libz
exe.linkSystemLibrary("curl");  // link libcurl
```

### Exporting Zig to C

```zig
export fn add(a: i32, b: i32) i32 {
    return a + b;
}
```

The `export` keyword makes the function visible to C with C ABI.

### Memory Compatibility

Use `std.heap.c_allocator` (wrapping `malloc`/`free`) when passing allocated memory to C code that expects to free it.

### Related Concepts

- [[Pointers]] — `[*c]T` C-compatible pointers.
- [[Allocators]] — `c_allocator` for C library interop.
- [[Build-System]] — `linkSystemLibrary` and `linkLibrary`.
- [[Strings]] — `[:0]const u8` for null-terminated C strings.
