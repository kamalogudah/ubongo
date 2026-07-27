# Ruby Classes and Objects

In Ruby, every value is an object — including integers, strings, `nil`, `true`, and `false`. All objects are instances of a class, and classes themselves are objects (instances of `Class`).

## Defining a class

```ruby
class BookInStock
  attr_reader :isbn, :price

  def initialize(isbn, price)
    @isbn  = isbn
    @price = Float(price)
  end

  def price_in_cents
    Integer(@price * 100 + 0.5)
  end
end

book = BookInStock.new("isbn1", 33.80)
book.isbn            # => "isbn1"
book.price_in_cents  # => 3380
```

`@isbn` and `@price` are **instance variables** — they belong to each individual object. They are `nil` until assigned.

## Attributes and access

`attr_reader`, `attr_writer`, and `attr_accessor` generate getter/setter methods:

```ruby
attr_reader  :name       # generates def name; @name; end
attr_writer  :name       # generates def name=(val); @name = val; end
attr_accessor :name      # generates both
```

## Access control

```ruby
class MyClass
  def public_method; end   # default

  private
  def private_method; end  # only callable from within the instance

  protected
  def protected_method; end  # callable from instance or same class
end
```

`private_method_name:` syntax (Ruby 3.x) allows inline access modifiers:

```ruby
private def secret; end
```

## Variables

| Variable | Syntax | Scope |
|---|---|---|
| Local | `name` | Method or block |
| Instance | `@name` | Per-object |
| Class | `@@name` | Shared across all instances of a class |
| Global | `$name` | Entire program (avoid) |
| Constant | `NAME` or `Name` | Class/module scope |

## Inheritance

```ruby
class Animal
  def breathe = "inhale/exhale"
end

class Dog < Animal
  def speak = "Woof"
end

Dog.new.breathe  # => "inhale/exhale" (inherited)
```

Ruby supports single inheritance only; use [[ruby-modules-mixins]] for composition.

## Reopening classes

Any class can be reopened to add or override methods — even built-ins:

```ruby
class Integer
  def factorial
    return 1 if self <= 1
    self * (self - 1).factorial
  end
end

5.factorial  # => 120
```

## Objects and identity

- `object.class` — returns the class
- `object.is_a?(Klass)` — true if object is an instance of Klass or a subclass
- `object.respond_to?(:method)` — true if method exists
- `object.frozen?` — true if object cannot be mutated
- `object.freeze` — makes object immutable
- `object_id` — unique integer identifier

## Comparable mixin

Include `Comparable` and define `<=>` to get `<`, `>`, `<=`, `>=`, `between?`, and `clamp` for free:

```ruby
class Temperature
  include Comparable
  attr_reader :degrees

  def initialize(d) = @degrees = d
  def <=>(other) = degrees <=> other.degrees
end
```

## Related

- [[ruby-language]] — Ruby overview
- [[ruby-modules-mixins]] — modules and mixin-based composition
- [[ruby-metaprogramming]] — singleton classes, define_method, hooks
- [[ruby-internals]] — how Ruby stores objects internally (RObject, RClass C structs)
