# Coercion and Casting

Zig distinguishes between safe implicit coercions and explicit casts. Coercions happen automatically and are limited to lossless/type-safe conversions. Casts are explicit and may require runtime checks or may be unsafe.

## Summary

Implicit coercions are conservative — they never lose information. Explicit casts use builtin functions like `@as`, `@intCast`, `@floatCast`, `@ptrCast`, and `@bitCast`. Some casts are unsafe (require `unsafe` in the name or have runtime cost).

## Explanation

### Implicit Coercions

Safe coercions that happen automatically:

```
*T           →  *const T           // add const
*T           →  ?*T                // wrap in optional
[N]T         →  []const T          // array to const slice
[N]T         →  [*]const T         // array to many-item pointer
T            →  ?T                 // value to optional
T            →  E!T                // value to error union
u8           →  u16                // widening (lossless only)
@TypeOf(null)  →  ?*T              // null to any optional pointer
```

### Explicit Casts

| Builtin | Purpose | Safety |
|---------|---------|--------|
| `@as(T, val)` | Same-size type assertion | Safe (compile-time check) |
| `@intCast(val)` | Integer size conversion | Runtime check in debug |
| `@floatCast(val)` | Float precision narrowing | Runtime check in debug |
| `@enumFromInt(i)` | Integer to enum | Runtime check in debug |
| `@intFromEnum(e)` | Enum to integer | Safe |
| `@intFromPtr(p)` | Pointer to integer | Safe |
| `@ptrFromInt(i)` | Integer to pointer | Unsafe |
| `@ptrCast(p)` | Between pointer types | Unsafe |
| `@alignCast(p)` | Change pointer alignment | Unsafe |
| `@bitCast(val)` | Reinterpret bits | Unsafe (size must match) |
| `@truncate(val)` | Bit-truncate integer | Safe (explicit) |

### When to Use Which

- **Prefer coercions** when possible — they're safe and clear.
- **Use `@as`** when the type is unambiguous but the compiler needs a hint.
- **Use `@intCast`** when narrowing integers (e.g., `u64` → `u32`).
- **Use `@ptrCast`** sparingly — it bypasses type safety.
- **Avoid `@bitCast`** unless you know the layout of both types.

### Related Concepts

- [[Type-System]] — Primitives, types as values.
- [[Pointers]] — Pointer casting and alignment.
- [[Comptime]] — Casting with compile-time checks.
