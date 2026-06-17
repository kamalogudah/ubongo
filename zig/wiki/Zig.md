# Zig

**Zig** is a general-purpose systems programming language focused on performance, safety, and clarity. It provides low-level control over memory and hardware while offering high-level abstractions like [[Comptime]] and [[Generics]] to keep code expressive.

## Summary

Zig is designed as a modern alternative to C, with a focus on simplicity, predictable performance, and cross-compilation. It has no hidden control flow, no hidden allocations, and no preprocessor. The language prioritizes "reading code" over "writing code" — making programs easier to reason about.

## Explanation

Zig compiles directly to machine code via LLVM and ships with a [[Build-System]] that also serves as a cross-compilation toolchain. Key design choices include:

- **No hidden allocations**: Every allocation is explicit via [[Allocators]]. The standard library never allocates behind your back.
- **No hidden control flow**: No destructors, no operator overloading, no exceptions — what you see is what you get.
- **Comptime**: [[Comptime]] execution allows running Zig code at compile time to generate types, evaluate constants, and inline computations.
- **Error handling**: [[Error-Handling]] uses error unions (`!`) with `try`/`catch`, giving you C-like performance with Rust-like ergonomics.
- **Interoperability**: Zig can [[C-Interop]] directly import C headers with `@cImport`, making it a first-class citizen in C ecosystems.

### Core Philosophy

- **No hidden allocations** → The programmer controls every byte.
- **No hidden control flow** → The code you read is the code that runs.
- **Fits in your head** → The language has few concepts that compose orthogonally.

### Related Concepts

- [[Functions]] — `fn` keyword, parameter immutability, and recursion.
- [[Control-Flow]] — `if`, `switch`, `for`, `while`, `defer`.
- [[Memory-Management]] — Stack vs heap, allocator model.
- [[Pointers]] — Single-item and many-item pointers.
- [[Optionals]] — Nullable types expressed as `?T`.
- [[Type-System]] — Primitives, type coercion, and casting.
