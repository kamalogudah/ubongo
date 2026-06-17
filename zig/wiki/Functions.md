# Functions

Functions in Zig are declared with the `fn` keyword. All function parameters are **immutable** by default — there is no `const` or `mut` distinction because parameters are always read-only.

## Summary

Zig functions are simple, predictable, and avoid hidden control flow. Every function has a return type (or `void`), and the last expression in a block can serve as the return value (implicit return). Functions can be declared `pub` to make them visible across [[Modules]].

## Explanation

```zig
fn add(x: u32, y: u32) u32 {
    return x + y;
}
```

Key characteristics:

- **Immutable parameters**: Parameters cannot be reassigned. Use a local variable if mutation is needed.
- **`pub` visibility**: Functions in a file are private by default. `pub fn` makes them accessible to other files in the [[Build-System]].
- **Namespacing**: A file `math.zig` with `pub fn add` is accessed as `math.add(...)` when imported as a module.
- **Recursion**: Zig supports recursive functions, but you must ensure the recursion depth doesn't overflow the stack.
- **`anytype`**: Parameters typed as `anytype` enable [[Generics]] — the function is compiled separately for each type it's called with.

### Pass by Value vs Reference

All arguments are passed by value. To mutate a caller's variable, pass a [[Pointers|pointer]].

### Related Concepts

- [[Control-Flow]] — Early returns, blocks as expressions.
- [[Generics]] — `anytype` and compile-time duck typing.
- [[Comptime]] — Functions that execute at compile time.
- [[Structs]] — Methods are simply functions in a struct's namespace.
- [[Testing]] — Test blocks are functions annotated with `test`.
