# Filesystem and IO

Zig's filesystem and I/O abstractions are built on the Reader/Writer pattern, giving a uniform interface across files, network sockets, buffers, and custom sources.

## Summary

`std.fs` provides filesystem operations (open, read, write, rename, iterate). `std.io` provides generic `Reader` and `Writer` types that abstract over any data source/sink. Buffered readers/writers sit on top to reduce system calls.

## Explanation

### File Operations

```zig
const file = try std.fs.cwd().openFile("foo.txt", .{ .mode = .read_only });
defer file.close();

const content = try file.reader().readAllAlloc(allocator, 1024 * 1024);
defer allocator.free(content);
```

Writing:

```zig
const file = try std.fs.cwd().createFile("out.txt", .{});
defer file.close();
try file.writer().print("Hello {s}!\n", .{name});
```

### Reader/Writer Interface

The `Reader` and `Writer` types provide:

```zig
// Reader
reader.readByte()
reader.readAllAlloc(allocator, max_size)
reader.readUntilDelimiterAlloc(allocator, '\n', max_size)

// Writer
writer.writeAll(bytes)
writer.print(format, args)
writer.writeByte(byte)
```

### Buffered I/O

```zig
var buf_reader = std.io.bufferedReader(file.reader());
const reader = buf_reader.reader();
```

`std.io.bufferedWriter()` similarly wraps a writer for batched output.

### @embedFile

For compile-time file inclusion:

```zig
const source = @embedFile("data.txt");
// source is []const u8 known at compile time
```

### Directory Iteration

```zig
var dir = try std.fs.cwd().openDir("mydir", .{ .iterate = true });
defer dir.close();

var iter = dir.iterate();
while (try iter.next()) |entry| {
    std.debug.print("{s}\n", .{entry.name});
}
```

### Related Concepts

- [[Standard-Library]] — `std.fs`, `std.io` modules.
- [[Allocators]] — Reading files requires allocators.
- [[Strings]] — File content is read as bytes/slices.
- [[C-Interop]] — Filesystem operations can wrap POSIX APIs.
