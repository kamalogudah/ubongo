# Ruby Exceptions

Ruby uses exceptions to signal and handle error conditions. All exceptions are objects that inherit from `Exception`. Most application errors subclass `StandardError` (the ones rescued by a bare `rescue` clause).

## Exception hierarchy

```
Exception
├── ScriptError (SyntaxError, LoadError, NotImplementedError)
├── SignalException (Interrupt, etc.)
└── StandardError  ← what bare `rescue` catches
    ├── ArgumentError
    ├── TypeError
    ├── RuntimeError  ← default for `raise "message"`
    ├── NameError → NoMethodError
    ├── IOError → EOFError
    ├── IndexError → KeyError, StopIteration
    └── ...
```

## rescue

```ruby
begin
  result = 10 / divisor
rescue ZeroDivisionError => e
  puts "Can't divide by zero: #{e.message}"
rescue ArgumentError, TypeError => e
  puts "Bad argument: #{e}"
ensure
  puts "Always runs"
end
```

- Multiple `rescue` clauses are checked in order; the first matching class wins.
- `ensure` always executes, whether or not an exception occurred.
- Inside a method body, `begin`/`end` is optional — the whole method can be wrapped with just `rescue`.

```ruby
def open_file(path)
  File.read(path)
rescue Errno::ENOENT => e
  "File not found: #{e.message}"
end
```

## raise

```ruby
raise                            # re-raises current exception
raise "Something went wrong"     # raises RuntimeError
raise ArgumentError, "bad arg"   # raises specific class
raise ArgumentError.new("bad")   # same as above
```

## retry

`retry` restarts the `begin` block from the top. Often used for transient failures (e.g., network retries):

```ruby
attempts = 0
begin
  attempts += 1
  connect_to_server
rescue NetworkError
  retry if attempts < 3
  raise
end
```

## Custom exception classes

```ruby
class InsufficientFundsError < StandardError
  attr_reader :amount
  def initialize(amount)
    @amount = amount
    super("Insufficient funds: need #{amount} more")
  end
end

raise InsufficientFundsError.new(50)
```

Inherit from `StandardError` (not `Exception`) unless you specifically want to be uncatchable by bare `rescue`.

## catch and throw

For non-error early exit from deeply nested structures. Unlike exceptions, `throw`/`catch` is not for errors — it's a structured flow control mechanism.

```ruby
result = catch(:done) do
  [1, 2, 3].each do |i|
    [4, 5, 6].each do |j|
      throw :done, [i, j] if i * j > 10
    end
  end
  nil
end

result  # => [2, 6]
```

`catch` returns the value passed to `throw`, or the last expression of the block if `throw` is never called.

## Related

- [[ruby-language]] — Ruby overview
- [[ruby-blocks-procs-lambdas]] — `ensure` works with blocks too
