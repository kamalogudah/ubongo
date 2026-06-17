# Enums

Enums in Zig are named integer constants that form a distinct type. They support methods, `switch` exhaustiveness checking, and can be used as tags for [[Unions]].

## Summary

An enum (`enum`) defines a set of named values. Zig enums are proper types — they participate in type checking, cannot be confused with their underlying integer values without explicit conversion, and the compiler checks that `switch` statements over enums are exhaustive.

## Explanation

```zig
const Color = enum {
    red,
    green,
    blue,
};
```

Key features:

- **Exhaustive switching**: `switch` on an enum requires all variants to be handled (or an `else` clause).
- **Methods**: Enums can contain methods just like [[Structs]]:
  ```zig
  const Color = enum {
      red, green, blue,
      pub fn isWarm(self: Color) bool {
          return self == .red;
      }
  };
  ```
- **Underlying values**: Custom integer values can be assigned:
  ```zig
  const Status = enum(u8) {
      ok = 200,
      not_found = 404,
  };
  ```
- **Conversion**: `@intFromEnum` converts to integer; `@enumFromInt` converts back.
- **`inline else`**: When switching, `inline else => |tag|` captures all remaining variants.
- **Namespacing**: Enum values are accessed as `Color.red` or `.red` when the type is inferred.

### Enum and Comptime

Enums combine naturally with [[Comptime]] for code generation. `@typeInfo` can inspect enum fields at compile time.

### Related Concepts

- [[Unions]] — Tagged unions use enums as discriminants.
- [[Control-Flow]] — `switch` exhaustiveness.
- [[Type-System]] — Enums as first-class types.
- [[Comptime]] — Enum introspection at compile time.
