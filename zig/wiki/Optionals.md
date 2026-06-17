# Optionals

Optionals in Zig allow a value to be present or absent. They are the type-safe alternative to null pointers — the compiler forces you to check before using the payload.

## Summary

An optional type is written `?T`. A value of type `?T` is either `null` or a valid `T`. The language integrates optionals into [[Control-Flow]] with `if`/`while` capture syntax, `.?` for unwrapping, and `orelse` for defaults.

## Explanation

### Declaration

```zig
const maybe: ?u32 = null;
const present: ?u32 = 42;
```

### Unwrapping

```zig
// with if capture
if (maybe) |value| {
    // value is u32 here
} else {
    // maybe was null
}

// with orelse
const val = maybe orelse 0;  // 0 if null

// with .? (panics on null)
const val = maybe.?;  // runtime safety panic if null
```

### While Loops

```zig
while (stream.next()) |byte| {
    // process byte
}
```

### Optional Pointers

A common pattern is `?*T` — a pointer that could be null:

```zig
const maybe_ptr: ?*u32 = if (condition) &x else null;
```

### Memory Representation

`?T` has the same size as `T` plus a boolean tag, optimized so that optional pointers fit in a single machine word (null is represented as address 0).

### Related Concepts

- [[Pointers]] — `?*T` for nullable pointers (the most common use of optionals).
- [[Error-Handling]] — Error unions (`!T`) are like optionals with error information.
- [[Control-Flow]] — `if` and `while` capture syntax.
- [[Type-System]] — Coercion: `T` coerces to `?T`, but not the reverse.
