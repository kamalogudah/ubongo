# Ruby Modules and Mixins

Modules serve two purposes in Ruby: **namespaces** (grouping constants and methods to avoid name collisions) and **mixins** (sharing behavior across multiple classes without inheritance).

## Defining a module

```ruby
module Greetable
  def greet
    "Hello, I am #{name}"
  end
end
```

Modules cannot be instantiated. They exist to be included, prepended, or extended.

## include — instance methods

`include` adds a module's methods as **instance methods** of the class. It inserts the module into the class's ancestor chain, just above the class itself.

```ruby
class Person
  include Greetable

  attr_reader :name
  def initialize(name) = @name = name
end

Person.new("Alice").greet  # => "Hello, I am Alice"
```

Multiple modules can be included; later includes sit higher in the ancestor chain.

## prepend — overriding with modules

`prepend` inserts the module *below* the class in the ancestor chain, so module methods run first. The original class method is accessible via `super`:

```ruby
module Logging
  def save
    puts "Saving..."
    super
    puts "Saved."
  end
end

class User
  prepend Logging

  def save
    puts "User#save"
  end
end

User.new.save
# => Saving...
# => User#save
# => Saved.
```

## extend — class-level methods

`extend` adds a module's methods as **class methods** (singleton methods on the receiver):

```ruby
module ClassMethods
  def create(attrs)
    new(attrs)
  end
end

class Product
  extend ClassMethods
end

Product.create(name: "Widget")
```

## Ancestor chain

Ruby resolves method calls by walking the ancestor chain in order: prepended modules → class → included modules → superclass → its modules → ... → BasicObject.

```ruby
class MyClass
  include ModuleA
  include ModuleB
end

MyClass.ancestors
# => [MyClass, ModuleB, ModuleA, Object, Kernel, BasicObject]
```

Modules included later appear higher (closer to the class) in the chain.

## Mixins vs inheritance

Prefer mixins when behavior is shared across unrelated classes, or when you need to compose multiple behaviors. Ruby has single inheritance but unlimited mixin inclusion:

```ruby
module Walkable; def walk = "walking"; end
module Swimmable; def swim = "swimming"; end

class Duck
  include Walkable
  include Swimmable
end
```

## Enumerable

The most-used mixin in Ruby. Include it and define `#each` to get `map`, `select`, `reject`, `find`, `sort`, `min`, `max`, `reduce`, `flat_map`, `each_with_object`, `count`, `group_by`, and ~50 more methods for free.

```ruby
class NumberList
  include Enumerable

  def initialize(*nums) = @nums = nums
  def each(&block) = @nums.each(&block)
end

NumberList.new(3, 1, 2).sort   # => [1, 2, 3]
NumberList.new(3, 1, 2).min    # => 1
```

## Comparable

Include `Comparable` and define `<=>` to get `<`, `>`, `<=`, `>=`, `between?`, `clamp`:

```ruby
class Box
  include Comparable
  attr_reader :volume
  def initialize(v) = @volume = v
  def <=>(other) = volume <=> other.volume
end
```

## Namespace usage

Modules as namespaces prevent constant collisions across libraries:

```ruby
module Payments
  class Invoice; end
  TAX_RATE = 0.2
end

Payments::Invoice.new
Payments::TAX_RATE
```

## Related

- [[ruby-language]] — Ruby overview
- [[ruby-classes-objects]] — class definitions and inheritance
- [[ruby-metaprogramming]] — how Ruby implements method lookup and mixins internally
- [[ruby-internals]] — method lookup algorithm in MRI
