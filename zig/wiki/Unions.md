# Unions

Unions in Zig allow a single memory location to hold values of different types. Tagged unions integrate [[Enums]] to track the active variant, giving Zig a safe, ergonomic discriminated union.

## Summary

A union (`union`) defines a type that can contain one of several possible fields at a time. When paired with a tag enum (`union(enum)`), each variant is tracked explicitly, forcing exhaustive handling via [[Control-Flow|switch]].

## Explanation

### Untagged Unions

```zig
const Data = union {
    integer: i64,
    float: f64,
};
```

Untagged unions give no safety guarantees — the programmer must track the active field manually.

### Tagged Unions

```zig
const Tag = enum { integer, float };
const Data = union(Tag) {
    integer: i64,
    float: f64,
};
```

Or equivalently, the inline form:

```zig
const Data = union(enum) {
    integer: i64,
    float: f64,
};
```

This pairs each field with an implicit tag. Accessing the tag is done with `switch`:

```zig
switch (data) {
    .integer => |val| handle_int(val),
    .float => |val| handle_float(val),
}
```

Tagged unions are exhaustive — the compiler ensures every variant is handled or an `else` clause is provided.

### Memory Layout

Unions use as much space as the largest field (plus the tag, if tagged). [[Comptime]] introspection with `@typeInfo` can reveal the layout.

### Related Concepts

- [[Enums]] — Tags for unions.
- [[Control-Flow]] — `switch` exhaustiveness for unions.
- [[Structs]] — Both are composite types; structs hold all fields simultaneously.
- [[Memory-Management]] — Size is determined by the largest variant.
