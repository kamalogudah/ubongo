# Data Structures

Zig's [[Standard-Library]] provides a set of generic data structures that accept an [[Allocators|allocator]] for dynamic memory management. They are defined as functions returning types, leveraging [[Comptime]] and [[Generics]].

## Summary

Key data structures include `ArrayList`, `AutoHashMap`, `MultiArrayList`, `LinkedList`, and `PriorityQueue`. Each is generic over the element type and requires an allocator for initialization.

## Explanation

### ArrayList

```zig
const arr = std.ArrayList(u32).init(allocator);
defer arr.deinit();

try arr.append(42);        // append one element
try arr.appendSlice(&[_]u32{1, 2, 3});  // append multiple
const slice = arr.items;   // access the backing slice
```

### AutoHashMap

```zig
const map = std.AutoHashMap(u32, []const u8).init(allocator);
defer map.deinit();

try map.put(1, "one");
const result = map.get(1);  // ?[]const u8
```

- `AutoHashMap` uses a hash function appropriate for the key type.
- `StringHashMap` is a convenience alias for `AutoHashMap([]const u8, V)`.

### MultiArrayList

A struct-of-arrays (SoA) data structure. Stores each field in its own contiguous slice, improving cache locality when iterating by field.

```zig
const Slice = std.MultiArrayList(struct { x: f32, y: f32 });
var list = Slice{};
try list.append(allocator, .{ .x = 1.0, .y = 2.0 });
```

### LinkedList

```zig
var list = std.DoublyLinkedList(u32){};
const node = try allocator.create(std.DoublyLinkedList(u32).Node);
node.* = .{ .data = 42 };
list.prepend(node);
```

### PriorityQueue

```zig
var pq = std.PriorityQueue(u32, void, std.sort.asc(u32)).init(allocator, {});
try pq.add(5);
const min = pq.removeOrNull();
```

### Related Concepts

- [[Allocators]] — All dynamic data structures require an allocator.
- [[Generics]] — How standard library data structures are parameterized.
- [[Memory-Management]] — `deinit()` frees all memory.
- [[Standard-Library]] — Overview of std modules.
