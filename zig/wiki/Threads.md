# Threads and Parallelism

Zig's [[Standard-Library]] provides thread spawning, synchronization primitives, and atomic operations. Zig threads are OS-level threads (1:1 threading).

## Summary

`std.Thread` provides `spawn()` to create threads. Synchronization uses `Mutex`, `Semaphore`, `Atomic`, and `WaitGroup`. Data sharing is explicit — there is no built-in thread safety analysis (unlike Rust's Send/Sync), but the language's explicitness makes racy code easier to spot.

## Explanation

### Spawning Threads

```zig
const thread = try std.Thread.spawn(.{}, worker, .{arg1, arg2});
thread.join();  // wait for completion
```

### Synchronization

```zig
var mutex = std.Thread.Mutex{};
mutex.lock();
defer mutex.unlock();
// critical section
```

```zig
var sem = std.Thread.Semaphore{};
sem.post();       // increment
sem.wait();       // decrement (block if zero)
```

### Atomics

```zig
var counter = std.atomic.Value(u32).init(0);
_ = counter.fetchAdd(1, .acquire);
const val = counter.load(.monotonic);
```

### WaitGroup

```zig
var wg = std.Thread.WaitGroup{};
wg.start();       // increment counter
// ... spawn work ...
wg.finish();      // decrement counter
wg.wait();        // block until counter is 0
```

### Thread-Local Storage

```zig
const tls: u32 = 0;
threadlocal var tls_value: u32 = tls;
```

Each thread gets its own copy of the variable.

### Related Concepts

- [[Allocators]] — Use thread-safe allocators in threaded contexts.
- [[Vectors-and-SIMD]] — Data-level parallelism alternative.
- [[Standard-Library]] — `std.Thread`, `std.atomic` modules.
- [[Memory-Management]] — Shared memory ownership between threads.
