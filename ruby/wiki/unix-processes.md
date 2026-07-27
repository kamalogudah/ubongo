# Unix Processes

Every Ruby program runs inside a Unix process. Understanding processes — how they are created, how they communicate, how they terminate — is essential for writing Ruby programs that work reliably at the system level.

## Processes are the atoms of Unix

Every running program is a process. Processes have:

- A **PID** (process ID) — unique integer identifier
- A **PPID** (parent PID) — every process has a parent
- **File descriptors** — integer handles to open files, sockets, pipes, stdin/stdout/stderr
- **Environment variables** — key-value pairs inherited from the parent
- **Arguments** — the `ARGV` array
- **Resource limits** — max file descriptors, memory, etc. (`Process.getrlimit`)
- **Exit code** — integer returned to the parent when the process ends

```ruby
puts Process.pid    # this process's PID
puts Process.ppid   # parent PID
```

## Everything is a file

Unix represents nearly everything as a file: regular files, directories, pipes, sockets, devices. Each open resource gets a **file descriptor** — a small integer:

- `0` — stdin
- `1` — stdout
- `2` — stderr
- `3+` — any other open file or socket

```ruby
STDOUT.fileno  # => 1
$stdin.fileno  # => 0
```

## Forking

`fork` creates a child process that is an exact copy of the parent. Both processes continue executing after the `fork` call. `fork` returns `nil` in the child and the child's PID in the parent.

```ruby
if (child_pid = fork).nil?
  # Child process
  puts "Child: #{Process.pid}"
  exit
else
  # Parent process
  puts "Parent, child is #{child_pid}"
  Process.wait(child_pid)
end
```

**Copy-on-Write (CoW)** — the OS doesn't immediately copy memory; child pages are shared with the parent and only copied when either process writes to them. This makes forking very fast.

Fork is used by:
- **Unicorn** — forks worker processes after preloading the app
- **Resque** — forks a child per job to isolate job memory
- Web servers using the preforking model

## exec

`exec` replaces the current process image with a new program. The PID stays the same; the memory is replaced.

```ruby
exec("ls", "-la")   # this process becomes `ls`
# nothing after exec runs
```

`fork + exec` is the Unix pattern for spawning external programs:

```ruby
pid = fork do
  exec("grep", "pattern", "file.txt")
end
Process.wait(pid)
```

## Waiting for children

A parent should always wait for its children to avoid **zombie processes** — processes that have exited but whose exit status hasn't been collected:

```ruby
Process.wait          # wait for any child
Process.wait(pid)     # wait for specific child
Process.waitpid2(pid) # returns [pid, status]
```

`Process::Status` from `$?` or `waitpid2` carries the exit code and whether the process was signaled.

`Process::WNOHANG` — wait without blocking (returns `nil` if no child has finished):

```ruby
pid = Process.waitpid(-1, Process::WNOHANG)
```

## Zombie processes

When a child exits before the parent calls `wait`, its exit status is held in the kernel. The process is a "zombie" — dead but taking up a process table entry. Avoid by:
- Calling `Process.wait` after forking
- Trapping `SIGCHLD` and calling `wait` in the handler

```ruby
trap(:CHLD) do
  begin
    Process.wait(-1, Process::WNOHANG)
  rescue Errno::ECHILD
  end
end
```

## Orphaned processes

When a parent exits before its children, the children become orphans and are adopted by `init` (PID 1). They continue running but lose their parent.

## Signals

Processes communicate via signals — asynchronous notifications:

```ruby
# Trap SIGTERM for graceful shutdown
trap(:TERM) do
  @running = false
end

# Send a signal to another process
Process.kill(:TERM, pid)
Process.kill(:HUP, pid)   # traditionally means "reload config"
```

Common signals:
| Signal | Default behavior | Common use |
|---|---|---|
| `SIGTERM` | Terminate | Graceful shutdown |
| `SIGKILL` | Kill immediately | Cannot be trapped |
| `SIGHUP` | Terminate | Reload config (by convention) |
| `SIGINT` | Interrupt | Ctrl-C |
| `SIGCHLD` | Ignore | Child process changed state |
| `SIGUSR1/2` | Terminate | Application-defined |

## Pipes (IPC)

Pipes provide one-way communication between processes:

```ruby
reader, writer = IO.pipe

if fork
  # Parent reads
  writer.close
  puts reader.read
  reader.close
  Process.wait
else
  # Child writes
  reader.close
  writer.puts "Hello from child"
  writer.close
  exit
end
```

Pipes are **unidirectional** and **stream-based** (no message boundaries). For two-way communication, use two pipes or a Unix socket.

## Daemon processes

A daemon is a background process detached from any terminal. Creating one:

1. Fork from a parent (parent exits; child is orphaned → adopted by init)
2. Create a new session (`Process.setsid`) to detach from the controlling terminal
3. Redirect stdin/stdout/stderr to `/dev/null`

```ruby
Process.daemon   # stdlib shortcut: forks, setsid, and redirects
```

## Resource limits

```ruby
soft, hard = Process.getrlimit(Process::RLIMIT_NOFILE)
Process.setrlimit(Process::RLIMIT_NOFILE, 4096)  # increase open file limit
```

## Real-world usage

- **Unicorn/Rainbows** — preforking HTTP servers: master forks workers, workers handle requests
- **Resque** — forks a child per job for memory isolation
- **Rake** — `sh`, `system`, and backtick commands all fork subprocesses
- **Capistrano** — deploys by running shell commands in forked processes

## Related

- [[ruby-threads]] — threads as a lighter-weight concurrency alternative
- [[tcp-sockets]] — sockets and network connections are file descriptors
- [[ruby-language]] — Ruby overview
