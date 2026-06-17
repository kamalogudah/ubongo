# Control Flow

Zig provides standard control flow constructs (`if`, `switch`, `for`, `while`) with some unique twists: they are expressions (they return values), and they integrate deeply with [[Optionals]] and [[Error-Handling]].

## Summary

Zig's control flow is expression-oriented. `if`, `switch`, `for`, and `while` all produce values. `defer`, `errdefer`, `break`, and `continue` provide fine-grained flow management without hidden magic.

## Explanation

### `if`

```zig
const max = if (a > b) a else b;
```

- `if` can capture optionals and error unions:
  ```zig
  if (optional_value) |value| { ... } else { ... }
  ```
  ```zig
  if (error_union) |value| { ... } else |err| { ... }
  ```

### `switch`

```zig
switch (value) {
    1 => "one",
    2, 3 => "two or three",
    else => "other",
}
```

- `switch` is exhaustive — all cases must be covered, or an `else` provided.
- Works with [[Enums]], [[Unions]], integers, and [[Comptime]] values.
- The `inline else` syntax allows handling remaining cases generically.

### `for`

for (items) |item| { ... }
for (items, 0..) |item, index| { ... }
```

- Iterates over arrays, slices, and ranges.
- Supports `for (a, b) |aa, bb|` to zip two sequences together.
- `break` and `continue` work inside `for`; loops can be labeled.

### `while`

```zig
while (condition) : (update) { ... }
while (optional) |value| { ... }
```

- `while` can be a looping `if` — capturing optionals and error unions at each iteration.

### `defer` and `errdefer`

```zig
defer file.close();     // runs at scope exit
errdefer file.close();  // runs only if scope exits with an error
```

- [[Defer-and-errdefer]] provide predictable cleanup without destructors.

### Related Concepts

- [[Functions]] — Return values from blocks.
- [[Optionals]] — `if`/`while` capture syntax.
- [[Error-Handling]] — `catch`, `try`, and error union capture.
- [[Unions]] — `switch` on tagged union tags.
- [[Enums]] — `switch` exhaustiveness for enum types.
