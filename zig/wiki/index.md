# Wiki Index

| Page | Description |
|------|-------------|
| [[Allocators]] | Stack, heap, arena, and general-purpose allocators — the `std.mem.Allocator` interface and built-in implementations |
| [[Arrays-and-Slices]] | Fixed-length arrays and fat-pointer slices for contiguous memory |
| [[Build-System]] | Declarative `build.zig` configuration and cross-compilation toolchain |
| [[C-Interop]] | Importing C headers, linking C libraries, and exporting Zig functions with C ABI |
| [[Coercion-and-Casting]] | Safe implicit coercions and explicit casts via `@as`, `@intCast`, `@ptrCast`, etc. |
| [[Comptime]] | Compile-time code execution powering generics, metaprogramming, and type reflection |
| [[Control-Flow]] | `if`, `switch`, `for`, `while` as expressions; `defer` and `errdefer` cleanup |
| [[Data-Structures]] | `ArrayList`, `AutoHashMap`, `MultiArrayList`, `LinkedList`, `PriorityQueue` |
| [[Debugging]] | Print debugging, `@breakpoint`, LLDB/GDB, safety checks, and GPA memory error detection |
| [[Defer-and-errdefer]] | Scoped cleanup without destructors — `defer` runs at scope exit, `errdefer` on error |
| [[Enums]] | Named integer constants with methods, `switch` exhaustiveness, and tagged union support |
| [[Error-Handling]] | Error unions (`!`), `try`, `catch`, `errdefer`, and error set composition |
| [[Filesystem-and-IO]] | Reader/Writer pattern, file operations, buffered I/O, `@embedFile` |
| [[Functions]] | `fn` declarations, immutable parameters, `pub` visibility, `anytype` generics |
| [[Generics]] | Compile-time parameterization via `anytype` and `comptime` type parameters |
| [[Memory-Management]] | Stack vs heap, explicit allocation, ownership patterns, scoped cleanup |
| [[Modules]] | File-based module system, `@import`, `pub` visibility, named modules in `build.zig` |
| [[Optionals]] | `?T` nullable types with `if`/`while` capture, `orelse`, and `.?` unwrapping |
| [[Performance-Optimization]] | Build modes, zero-cost abstractions, comptime evaluation, inline hints |
| [[Pointers]] | Single-item `*T`, many-item `[*]T`, slices `[]T`, C pointers `[*c]T` |
| [[Projects]] | Example projects from the book: Base64, Stack, HTTP Server, Image Filter |
| [[Standard-Library]] | Overview of `std` — memory, I/O, filesystem, threading, hashing, crypto |
| [[Strings]] | `[]const u8` representation, UTF-8, C string interop with `[:0]` sentinel slices |
| [[Structs]] | User-defined composite types with fields, methods, and `pub` visibility |
| [[Testing]] | Built-in test framework with `test` blocks, `std.testing`, and GPA leak detection |
| [[Threads]] | `std.Thread.spawn`, mutexes, semaphores, atomics, `WaitGroup`, thread-local storage |
| [[Type-System]] | Primitives (`u8`, `f32`, `usize`, etc.), composite types, `type` as a comptime value |
| [[Unions]] | Tagged and untagged union types with `switch` exhaustiveness |
| [[Vectors-and-SIMD]] | SIMD via `@Vector`, element-wise operations, `@reduce` |
| [[Zig]] | The language itself: philosophy, design, and core concepts |
