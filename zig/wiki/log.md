# Build Log

## 2026-06-09

### Session: Initial wiki creation

Compiled entity pages from raw book chapters ("Introduction to Zig" by pedropark99) and the official Zig language PDF reference.

**Raw sources processed:**
- 17 markdown files from `raw/` covering the full "Introduction to Zig" book
- `raw/Documentation - The Zig Programming Language.pdf` — official language reference

**Pages created (30 total):**

| # | File | Description |
|---|------|-------------|
| 1 | `Zig.md` | Language overview |
| 2 | `Functions.md` | Function declarations and parameters |
| 3 | `Control-Flow.md` | if, switch, for, while, defer |
| 4 | `Structs.md` | Composite types with fields and methods |
| 5 | `Unions.md` | Tagged and untagged union types |
| 6 | `Enums.md` | Named integer constants and tags |
| 7 | `Arrays-and-Slices.md` | Fixed arrays and fat-pointer slices |
| 8 | `Strings.md` | `[]const u8` and C string interop |
| 9 | `Pointers.md` | Pointer varieties and pointer safety |
| 10 | `Optionals.md` | Nullable types with `?T` |
| 11 | `Error-Handling.md` | Error unions, try/catch, errdefer |
| 12 | `Comptime.md` | Compile-time code execution |
| 13 | `Generics.md` | Comptime-based generic programming |
| 14 | `Memory-Management.md` | Stack vs heap, explicit allocation |
| 15 | `Allocators.md` | Allocator interface and built-in implementations |
| 16 | `Defer-and-errdefer.md` | Scope-based resource cleanup |
| 17 | `Testing.md` | Built-in test framework |
| 18 | `Build-System.md` | build.zig and cross-compilation |
| 19 | `Standard-Library.md` | std module overview |
| 20 | `Data-Structures.md` | ArrayList, HashMap, MultiArrayList, etc. |
| 21 | `Filesystem-and-IO.md` | Reader/Writer, file ops, buffered I/O |
| 22 | `Debugging.md` | Debugging techniques and safety checks |
| 23 | `Type-System.md` | Primitive and composite types, type reflection |
| 24 | `Coercion-and-Casting.md` | Implicit coercions and explicit cast builtins |
| 25 | `C-Interop.md` | C header import, linking, export |
| 26 | `Threads.md` | Thread spawning and synchronization |
| 27 | `Vectors-and-SIMD.md` | SIMD via @Vector |
| 28 | `Modules.md` | File-based module system |
| 29 | `Performance-Optimization.md` | Build modes and zero-cost abstractions |
| 30 | `Projects.md` | Book example projects overview |
