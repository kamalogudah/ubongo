# Build System

Zig's build system is a cross-platform build tool that also serves as a cross-compilation toolchain. Builds are defined declaratively in a `build.zig` file written in Zig itself.

## Summary

The build system reads `build.zig` to define executables, libraries, tests, and their dependencies. It handles cross-compilation to any supported target without additional toolchain installation. The standard build commands are `zig build`, `zig build test`, and `zig build run`.

## Explanation

### build.zig

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const exe = b.addExecutable(.{
        .name = "myapp",
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });
    b.installArtifact(exe);

    const run_cmd = b.addRunArtifact(exe);
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    const unit_tests = b.addTest(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });
    const run_test = b.addRunArtifact(unit_tests);
    const test_step = b.step("test", "Run tests");
    test_step.dependOn(&run_test.step);
}
```

### Key Functions

- `b.addExecutable(...)` — Defines a binary.
- `b.addLibrary(...)` — Defines a static or dynamic library.
- `b.addTest(...)` — Defines test compilation.
- `b.standardTargetOptions(.{})` — Adds `-Dtarget=...` CLI option.
- `b.standardOptimizeOption(.{})` — Adds `-Doptimize=...` CLI option.

### Modules

Dependencies between files are managed via the [[Modules]] system:

```zig
const math_mod = b.addModule("math", .{
    .root_source_file = b.path("src/math.zig"),
});
exe.root_module.addImport("math", math_mod);
```

### Cross-Compilation

```sh
zig build -Dtarget=aarch64-linux   # build for ARM64 Linux
zig build -Dtarget=wasm32-freestanding  # build for WebAssembly
```

### Related Concepts

- [[Modules]] — File-scoped namespacing via the build system.
- [[Testing]] — `b.addTest()` integrates tests.
- [[C-Interop]] — Linking C libraries in build.zig.
- [[Standard-Library]] — `std.Build` API.
