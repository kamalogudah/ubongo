# Ruby Blocks, Procs, and Lambdas

Blocks are anonymous chunks of code that can be passed to a method. They are the foundation of Ruby's iterator pattern and DSLs. Procs and lambdas are blocks that have been turned into objects so they can be stored and reused.

## Blocks

A block is either `{ ... }` (single-line convention) or `do...end` (multi-line convention). Blocks receive parameters via `|pipes|`.

```ruby
[1, 2, 3].each { |n| puts n }

[1, 2, 3].each do |n|
  puts n
end
```

Blocks cannot be stored in variables directly — they live only in the context of a method call.

## yield

`yield` hands control to the block that was passed to the current method. You can call `yield` multiple times; each call re-executes the block.

```ruby
def twice
  yield
  yield
end

twice { puts "hello" }
# => hello
# => hello
```

Pass arguments to the block through `yield`:

```ruby
def with_value(x)
  yield(x)
end

with_value(42) { |n| puts n * 2 }  # => 84
```

`yield` returns the block's last evaluated expression:

```ruby
result = yield(transaction)  # capture what the block returns
```

## block_given?

Check whether a block was passed before calling `yield` — otherwise Ruby raises `LocalJumpError`:

```ruby
def maybe_yield
  yield if block_given?
end
```

## Explicit block capture with &

Prefix a parameter with `&` to capture the block as a `Proc` object:

```ruby
def cool_method(&blk)
  blk.call
end

cool_method { puts "called!" }
```

`&` works in reverse too — convert a proc to a block when calling a method:

```ruby
my_proc = Proc.new { |n| n * 2 }
[1, 2, 3].map(&my_proc)  # => [2, 4, 6]
```

When `&` is applied to a symbol, Ruby calls `#to_proc` on it, producing a proc that sends that method to its argument:

```ruby
["1", "2"].map(&:to_i)  # => [1, 2]
```

## Procs

A `Proc` is a block wrapped in an object. Procs are **lenient** about argument count — extra args are ignored, missing args become `nil`.

```ruby
a_proc = Proc.new { |name, age| puts "#{name}, #{age}" }
a_proc.call("Alice")   # => "Alice, "  (age is nil)
```

Create with `Proc.new { }` or the shorthand `proc { }`.

### Proc return semantics

`return` inside a proc returns from the **enclosing method**, not just the proc:

```ruby
def my_method
  a_proc = Proc.new { return "from proc" }
  a_proc.call
  puts "this is never reached"
end
```

This can cause surprising behavior when procs are passed across method boundaries — prefer lambdas when `return` is needed.

## Lambdas

A lambda is a proc with two strict differences: it enforces argument count and `return` exits the lambda only.

```ruby
my_lambda = ->(x, y) { x + y }
my_lambda.call(1, 2)   # => 3
my_lambda.(1, 2)       # also valid
my_lambda[1, 2]        # also valid
```

Alternative syntax using the `lambda` keyword:

```ruby
greet = lambda { |name| puts "Hello, #{name}" }
```

### Lambda vs Proc — key differences

| | Proc | Lambda |
|---|---|---|
| Argument count | Lenient (fills with nil) | Strict (raises `ArgumentError`) |
| `return` | Returns from enclosing method | Returns from the lambda |
| `lambda?` predicate | false | true |
| Identity | `Proc.new {}` | `->(){ }` or `lambda {}` |

Both support default arguments:

```ruby
greet = ->(name = "world") { puts "Hello, #{name}" }
greet.call   # => Hello, world
```

## Blocks as closures

Blocks, procs, and lambdas are all closures — they capture and carry the local variable bindings from the scope in which they were defined:

```ruby
multiplier = 3
double = ->(n) { n * multiplier }
double.call(5)   # => 15
```

Even if `multiplier` changes later, the lambda sees the updated value because it holds a reference, not a copy.

## Internal implementation

Internally (per *Ruby Under a Microscope*), a block is represented as two C structs: `rb_block_t` (which holds the YARV instruction sequence and the environment pointer) and `rb_control_frame_t`. When you pass a block, Ruby saves the current stack frame reference so the block can access outer variables — this is what makes closures work.

## Related

- [[ruby-language]] — Ruby overview
- [[ruby-modules-mixins]] — Enumerable uses blocks extensively
- [[ruby-internals]] — how blocks and closures are implemented in YARV
