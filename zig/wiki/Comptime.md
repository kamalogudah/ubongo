# Comptime

Comptime is the mechanism by which Zig code runs at compile time. It enables metaprogramming, generic programming, and compile-time evaluation without a separate macro language or preprocessor.

## Summary

The `comptime` keyword marks code that executes during compilation. Zig can evaluate any function at compile time as long as all its inputs are known then. [[Generics]] are built on comptime — `anytype` parameters cause a function to be re-compiled for each type it receives.

## Explanation

### Basic Usage

```zig
const x: comptime_int = 42;
const y = x + 1;  // computed at compile time

fn square(comptime n: usize) usize {
    return n * n;
}
```

### Comptime Parameters

```zig
fn Array(comptime T: type, comptime n: usize) type {
    return [n]T;
}

const MyArray = Array(u8, 10);  // MyArray is [10]u8
```

### Comptime Blocks

```zig
const result = comptime blk: {
    break :blk some_comptime_expression;
};
```

### @typeInfo and @TypeOf

- `@typeInfo(T)` returns a `std.builtin.Type` union describing type T at compile time.
- `@TypeOf(expr)` returns the type of an expression.
- These enable runtime-to-comptime bridges and reflection-style programming.

### Comptime Duck Typing

When a function takes `anytype`, the compiler generates a specialized version for each concrete type passed. Combined with `@TypeOf` and `@hasField`, this enables generic code without explicit type bounds:

```zig
fn addFields(val: anytype) usize {
    const info = @typeInfo(@TypeOf(val));
    comptime var sum: usize = 0;
    inline for (info.Struct.fields) |field| {
        sum += @field(val, field.name);
    }
    return sum;
}
```

### Limitations

- Comptime code cannot use external I/O, allocate memory (beyond comptime-known), or call functions that require runtime state.
- `@compileError("message")` produces a compile error, useful for type validation.

### Related Concepts

- [[Generics]] — Built on comptime parameterization.
- [[Type-System]] — `@TypeOf`, `@typeInfo`, type reflection.
- [[Functions]] — Comptime function parameters.
- [[Testing]] — Test blocks and comptime evaluation.
