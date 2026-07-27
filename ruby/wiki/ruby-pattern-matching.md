# Ruby Pattern Matching

Pattern matching was introduced in Ruby 2.7 (experimental) and stabilized in Ruby 3.0. It extends `case` with a new `in` keyword for structural matching against data shapes.

## Basic syntax

```ruby
case value
in pattern
  # matched
in other_pattern
  # matched
else
  # no match
end
```

Unlike `when` (which uses `===`), `in` performs structural decomposition.

## Value patterns

Match against exact values using `===`:

```ruby
case status
in 200          # integer literal
  "OK"
in "error"      # string literal
  "Error"
in :not_found   # symbol literal
  "404"
end
```

## Array patterns

```ruby
case [1, 2, 3]
in [Integer => a, Integer => b, Integer => c]
  puts "three integers: #{a}, #{b}, #{c}"
in [first, *rest]
  puts "first: #{first}, rest: #{rest}"
end
```

## Hash patterns

```ruby
case { name: "Alice", age: 30, role: :admin }
in { name: String => name, role: :admin }
  puts "Admin: #{name}"
in { name: String => name }
  puts "User: #{name}"
end
```

Hash patterns are partial by default — extra keys are ignored.

## Find patterns (Ruby 3.0+)

Find a matching subsequence anywhere in an array:

```ruby
case [1, 2, "hello", 3, 4]
in [*, String => s, *]
  puts "Found string: #{s}"
end
```

## Pin operator `^`

By default, variables in patterns are bound (assigned). Use `^` to match against an existing variable's value:

```ruby
expected = 42

case [1, 42, 3]
in [*, ^expected, *]
  puts "Found expected value"
end
```

## Guard clauses with if

```ruby
case user
in { role: :admin, age: Integer => age } if age >= 18
  "Adult admin"
in { role: :admin }
  "Minor admin"
end
```

## deconstruct and deconstruct_keys

Classes opt into pattern matching by implementing these methods:

```ruby
class Point
  attr_reader :x, :y
  def initialize(x, y) = @x, @y = x, y

  def deconstruct = [x, y]                      # for array patterns
  def deconstruct_keys(keys) = { x: x, y: y }  # for hash patterns
end

case Point.new(1, 2)
in [x, y]
  puts "Array: #{x}, #{y}"
in { x:, y: }
  puts "Hash: #{x}, #{y}"
end
```

## One-line pattern matching (Ruby 3.x)

```ruby
{ name: "Alice" } => { name: }   # raises NoMatchingPatternError if no match
{ name: "Alice" } in { name: }   # returns true/false (like ===)
```

## Related

- [[ruby-language]] — Ruby overview
- [[ruby-classes-objects]] — `deconstruct`/`deconstruct_keys` are instance methods
