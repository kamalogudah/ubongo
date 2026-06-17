# Modules

Zig uses a file-based module system. Each `.zig` file is a module that exports its public declarations. The [[Build-System]] wires modules together via root file imports and named module registrations.

## Summary

A module in Zig is simply a `.zig` file. Declarations are private by default; `pub` makes them visible to importing files. Modules are imported with `@import("filename")` or `@import("module_name")` (when registered in `build.zig`).

## Explanation

### File as Module

```zig
// src/math.zig
pub fn add(a: u32, b: u32) u32 { return a + b; }
fn secret() void {}  // private

// src/main.zig
const math = @import("math.zig");
const result = math.add(1, 2);  // OK
// math.secret()  // compile error: not public
```

### Named Modules in build.zig

```zig
const math_mod = b.addModule("math", .{
    .root_source_file = b.path("src/math.zig"),
});
exe.root_module.addImport("math", math_mod);

// Now: const math = @import("math");
```

### Circular Dependencies

Zig supports circular imports between files. However, circular dependencies between function calls at runtime are the programmer's responsibility.

### Related Concepts

- [[Build-System]] — Module registration and dependency resolution.
- [[Functions]] — `pub fn` visibility.
- [[Structs]] — Structs as namespaces within modules.
- [[Standard-Library]] — `@import("std")` as the standard library module.
