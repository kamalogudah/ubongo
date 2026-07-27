# TCP Sockets

A socket is a bidirectional endpoint for network communication. Ruby's `socket` standard library wraps the Berkeley Sockets API — the same C API that every modern programming language exposes, unchanged since BSD 4.2 in 1983.

## Creating a socket

```ruby
require 'socket'

# IPv4 TCP socket
socket = Socket.new(Socket::AF_INET, Socket::SOCK_STREAM)
# AF_INET = IPv4 family; SOCK_STREAM = TCP (use SOCK_DGRAM for UDP)
```

## Endpoints: IP address + port

A socket endpoint is an (IP address, port) pair. Port numbers identify which service on a host to connect to — like a building's floor number after you know the street address.

- **IPv4** — 32-bit address, e.g. `192.168.0.1`
- **IPv6** — 128-bit address; exhaustion of IPv4 drove its adoption
- **Loopback** — `127.0.0.1` / `localhost` — connects to the same machine
- **Port 0** — OS assigns an ephemeral port automatically

## Server lifecycle

A TCP server goes through four steps:

### 1. Bind

Tell the OS which address/port to listen on:

```ruby
socket.bind(Addrinfo.tcp("127.0.0.1", 4481))
```

`SO_REUSEADDR` (set before bind) allows reuse of a port in `TIME_WAIT`:

```ruby
socket.setsockopt(Socket::SOL_SOCKET, Socket::SO_REUSEADDR, true)
```

### 2. Listen

Mark the socket as a passive listener. The kernel maintains a **backlog queue** of incoming connections:

```ruby
socket.listen(5)   # 5 = backlog size
```

### 3. Accept

Block until a client connects; returns a new socket for that connection:

```ruby
connection, addr_info = socket.accept
```

The original socket keeps listening; the returned socket is for communication with one client.

### 4. Close

```ruby
connection.close
```

## Ruby wrappers (simpler API)

```ruby
# Server
server = TCPServer.new(4481)
connection = server.accept

# Client
client = TCPSocket.new("localhost", 4481)
```

## Client lifecycle

```ruby
socket = Socket.new(Socket::AF_INET, Socket::SOCK_STREAM)
socket.connect(Addrinfo.tcp("127.0.0.1", 4481))
# or simply:
client = TCPSocket.new("localhost", 4481)
```

Clients also bind — but the OS picks an ephemeral port automatically.

## Exchanging data

### Writing

```ruby
socket.write("hello\n")
socket.send("hello\n", 0)
socket.print("hello")
socket.puts("hello")   # appends \n
```

### Reading

TCP is a **stream** protocol — there are no message boundaries. You must handle partial reads:

```ruby
socket.read(5)          # read exactly 5 bytes (blocks until all available)
socket.recv(4096)       # read up to 4096 bytes
socket.read_nonblock(4096)  # non-blocking; raises Errno::EAGAIN if no data
socket.gets             # read until \n
socket.each_line { |line| process(line) }
```

`read` with a length blocks until that many bytes arrive or EOF. Use `read_nonblock` for non-blocking behavior.

## Buffering

The OS buffers writes and reads. `write` may not immediately transmit all data — the kernel batches it for efficiency. **Nagle's algorithm** coalesces small writes; disable it with `TCP_NODELAY` for low-latency protocols:

```ruby
socket.setsockopt(Socket::IPPROTO_TCP, Socket::TCP_NODELAY, true)
```

## Framing messages

Since TCP is a stream, you need a protocol to know where one message ends and the next begins:

1. **Fixed-length messages** — always send/read N bytes
2. **Delimiter-based** — use `\n` or `\r\n` and `gets`/`each_line`
3. **Length-prefixed** — prepend each message with its length in bytes

```ruby
# Length-prefixed write
def send_message(socket, message)
  socket.write([message.bytesize].pack("N"))  # 4-byte big-endian length
  socket.write(message)
end

def recv_message(socket)
  raw_length = socket.read(4)
  length = raw_length.unpack1("N")
  socket.read(length)
end
```

## Non-blocking I/O

Non-blocking methods raise `Errno::EAGAIN` / `IO::WaitReadable` when the operation would block:

```ruby
begin
  data = socket.read_nonblock(4096)
rescue IO::WaitReadable
  IO.select([socket])  # wait until readable, then retry
  retry
end
```

## Multiplexing with IO.select

Monitor multiple sockets without blocking:

```ruby
readable, _, _ = IO.select([socket1, socket2], nil, nil, timeout_seconds)
```

Returns arrays of sockets ready to read, write, or with errors. High-performance alternatives: `epoll` (Linux), `kqueue` (BSD/macOS), via gems like `nio4r`.

## Timeouts

```ruby
# Accept timeout
IO.select([server], nil, nil, 5)  # 5-second timeout

# Connect timeout
socket.connect_nonblock(addr) rescue IO::WaitWritable
IO.select(nil, [socket], nil, 5)
```

## SSL/TLS

```ruby
require 'openssl'

ssl_context = OpenSSL::SSL::SSLContext.new
ssl_socket = OpenSSL::SSL::SSLSocket.new(tcp_socket, ssl_context)
ssl_socket.connect
```

## Network architecture patterns

How servers handle multiple concurrent connections:

| Pattern | Description | Examples |
|---|---|---|
| Serial | One connection at a time | Simple scripts |
| Process per connection | `fork` for each client | CGI, Unicorn (sort of) |
| Thread per connection | `Thread.new` for each client | WEBrick |
| Preforking | Fork a pool of workers before accepting | Unicorn, Mongrel cluster |
| Thread pool | Fixed pool handles connections | Puma |
| Evented/Reactor | Single thread, non-blocking, event loop | EventMachine, Async |
| Hybrid | Combines fork + threads or threads + events | Nginx, Puma |

**Preforking** (used by Unicorn): master process loads the app, then forks N workers. Each worker calls `accept` in a loop. CoW memory sharing makes this memory-efficient.

**Reactor** (used by EventMachine): single thread uses `IO.select` or `epoll` to monitor all sockets; callbacks fire on events. No blocking I/O allowed.

## Related

- [[unix-processes]] — forking for process-per-connection and preforking patterns
- [[ruby-threads]] — thread-per-connection and thread pool patterns
- [[ruby-language]] — Ruby standard library includes `TCPServer`, `TCPSocket`, `UDPSocket`
