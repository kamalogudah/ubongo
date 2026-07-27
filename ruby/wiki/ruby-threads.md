# Ruby Threads

Threads are the primary concurrency primitive in Ruby. Every Ruby program starts with a main thread; spawning additional threads lets work proceed concurrently within the same process, sharing the same memory space.

## You're always in a thread

```ruby
Thread.main     # => the original thread of the process
Thread.current  # => whichever thread is running this code
```

When the main thread exits, **all other threads are immediately killed** and the Ruby process exits. No other thread has this property.

## Creating threads

```ruby
thread = Thread.new do
  # work done concurrently
  42
end

thread.join   # blocks until thread finishes
thread.value  # => 42 (joins and returns the block's return value)
```

Key lifecycle methods:

| Method | Description |
|---|---|
| `Thread.new { }` | Creates and starts a thread |
| `thread.join` | Waits for thread to finish; propagates exceptions |
| `thread.value` | Like `join` but returns the block's return value |
| `thread.status` | `"run"`, `"sleep"`, `false` (finished), `nil` (aborted) |
| `Thread.stop` | Suspends the current thread |
| `Thread.pass` | Hints to scheduler to switch threads |
| `Thread.kill(t)` | Terminates a thread (avoid — use join patterns instead) |

## Shared address space

All threads in a process share memory — they see the same objects, same global variables, same constants. This is what makes them powerful and dangerous.

**Race condition example:**

```ruby
results = nil

Thread.new { results ||= [] }   # Thread 1
Thread.new { results ||= [] }   # Thread 2
```

The `||=` operator is not atomic: both threads can read `nil`, both create a new `[]`, and one overwrites the other's result. This is a real data race.

## Concurrent ≠ Parallel (GIL/MRI)

MRI (CRuby) has a **Global VM Lock (GVL)**, also called the GIL. Only one thread executes Ruby code at a time — threads interleave but do not run in parallel on multiple cores.

The GVL is released for **blocking I/O** (file reads, network calls, `sleep`). This means threads *do* provide parallelism for I/O-bound work even under MRI.

For CPU-bound parallelism, use:
- **Processes** — each has its own GIL-free Ruby runtime
- **JRuby / Rubinius** — no GIL; threads run truly in parallel
- **Ractors** (Ruby 3.x) — parallel execution within MRI with strict sharing constraints

## Thread safety

Code is thread-safe if it produces correct results when called from multiple threads concurrently.

**Nothing is thread-safe by default** in Ruby. The most common issues:

- **Check-then-act** — reading a value then writing based on it is not atomic
- **Compound operations** — `+=`, `||=`, `Array#<<` are not atomic in MRI
- **Shared mutable state** — any shared object that can be mutated is a risk

## Mutexes

A `Mutex` ensures only one thread executes a critical section at a time:

```ruby
mutex = Mutex.new
counter = 0

threads = 10.times.map do
  Thread.new do
    1000.times do
      mutex.synchronize { counter += 1 }
    end
  end
end

threads.each(&:join)
counter  # => 10_000 (guaranteed correct)
```

**Deadlock** — two threads each waiting for a mutex the other holds. Avoid by always acquiring mutexes in the same order.

**Memory visibility** — mutexes also ensure changes made inside `synchronize` are visible to other threads that later acquire the same mutex.

## Condition variables

Used with a mutex to let threads wait for a condition to become true, then wake them up:

```ruby
mutex = Mutex.new
cond  = ConditionVariable.new
queue = []

producer = Thread.new do
  mutex.synchronize do
    queue << :item
    cond.signal   # wake one waiting consumer
  end
end

consumer = Thread.new do
  mutex.synchronize do
    cond.wait(mutex) while queue.empty?
    process(queue.shift)
  end
end
```

`cond.broadcast` wakes all waiting threads.

## Thread-safe data structures

- `Queue` (stdlib) — thread-safe FIFO; `push`/`pop` are safe; `pop` blocks when empty
- `Mutex::Monitor` — reentrant mutex
- Immutable objects — frozen strings, frozen hashes, value objects — are inherently thread-safe

Avoid sharing: `Array`, `Hash`, `String` — none are thread-safe for concurrent mutation.

## Writing thread-safe code

1. **Avoid mutating globals** — global variables, class variables, constants that hold mutable state
2. **Create more objects** — thread-local objects cannot be shared by accident
3. **Use thread locals** — `Thread.current[:key]` stores per-thread data
4. **Prefer data structures over mutexes** — a `Queue` over a mutex-protected array
5. **Avoid lazy initialization** — `||=` on class-level state is a race condition
6. **Wrap threads in abstractions** — don't use raw `Thread.new` in application code; use a pool or actor

## Thread count

- **I/O-bound work**: more threads can improve throughput because threads waiting on I/O don't block others; typical sweet spot is 10–20× CPU count
- **CPU-bound work under MRI**: adding threads beyond core count adds overhead without parallelism; processes are better

## Fibers

Fibers are cooperative (explicitly yielded) coroutines — lighter than threads, no scheduler, no parallelism. Used for generators and async I/O in frameworks like Async.

```ruby
fiber = Fiber.new do
  Fiber.yield 1
  Fiber.yield 2
  3
end

fiber.resume  # => 1
fiber.resume  # => 2
fiber.resume  # => 3
```

## Ractors (Ruby 3.0+)

Ractors are parallel execution units within MRI — each Ractor has its own GVL. Objects must be explicitly sent (moved or copied) between Ractors, preventing shared mutable state.

```ruby
ractor = Ractor.new { Ractor.receive * 2 }
ractor.send(21)
ractor.take  # => 42
```

Ractors are still experimental and impose strict constraints on what can be shared.

## Real-world patterns

- **Sidekiq** uses a thread pool (`Celluloid`-based actor model) — each job runs in a managed thread
- **Puma** uses a thread pool per worker process — the pool is pre-allocated and jobs are assigned from a queue
- **Concurrent-ruby** provides higher-level abstractions: `Future`, `Promise`, `Actor`, `ThreadPoolExecutor`

## Related

- [[ruby-language]] — Ruby overview
- [[unix-processes]] — processes as an alternative to threads for parallelism
- [[tcp-sockets]] — networking code often uses threads for concurrency
- [[ruby-internals]] — GVL implementation in MRI
- [[dry-effects]] — Defer and Parallel effects wrap thread pools
