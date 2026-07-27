# Ruby Metaprogramming

Metaprogramming is writing code that writes or modifies code at runtime. Ruby's object model makes this especially powerful — every class, module, and method definition is mutable at runtime.

## Object model basics

Every object in Ruby has a **singleton class** (also called metaclass or eigenclass) — a hidden class specific to that one object. Methods defined on a single object live there.

```ruby
obj = Object.new

def obj.hello
  "only this object has this"
end

obj.hello  # => "only this object has this"
```

Class methods are singleton methods on the class object itself:

```ruby
class Foo
  def self.class_method = "I'm on Foo's singleton class"
end
```

## define_method

Define methods dynamically at runtime:

```ruby
class MyClass
  ["foo", "bar", "baz"].each do |name|
    define_method(name) do
      "called #{name}"
    end
  end
end

MyClass.new.foo  # => "called foo"
```

`define_method` creates a closure — the block captures surrounding variables.

## method_missing

Called when a method is not found. Override it to intercept any unknown call:

```ruby
class FlexProxy
  def method_missing(name, *args)
    if name.to_s.start_with?("find_by_")
      attribute = name.to_s.sub("find_by_", "")
      "searching by #{attribute}: #{args.first}"
    else
      super
    end
  end

  def respond_to_missing?(name, include_private = false)
    name.to_s.start_with?("find_by_") || super
  end
end

FlexProxy.new.find_by_name("Alice")  # => "searching by name: Alice"
```

Always override `respond_to_missing?` alongside `method_missing`.

## instance_eval and class_eval

`instance_eval` executes a block in the context of a specific object — `self` becomes that object:

```ruby
obj = Object.new
obj.instance_eval do
  def hello = "hi from instance_eval"
end
obj.hello  # => "hi from instance_eval"
```

`class_eval` (aka `module_eval`) executes a block in the context of a class — used to add instance methods to a class dynamically:

```ruby
String.class_eval do
  def shout = upcase + "!!!"
end

"hello".shout  # => "HELLO!!!"
```

## Hook methods

Ruby calls certain methods automatically at key moments:

| Hook | Triggered when |
|---|---|
| `inherited(subclass)` | A class is subclassed |
| `included(base)` | Module is `include`d into a class |
| `prepended(base)` | Module is `prepend`ed |
| `extended(base)` | Module is `extend`ed |
| `method_added(name)` | An instance method is defined |
| `method_removed(name)` | An instance method is removed |
| `method_missing(name, *args)` | A method call fails to resolve |
| `const_missing(name)` | An undefined constant is referenced |

```ruby
module Observable
  def self.included(base)
    base.extend(ClassMethods)
  end

  module ClassMethods
    def observe(attr)
      # add watching behavior
    end
  end
end
```

This pattern — defining class methods via `included` hook — is how Rails concerns and ActiveSupport extensions work.

## Class macros

Methods called at class definition time that configure the class:

```ruby
class MyModel
  attr_accessor :name        # built-in macro
  validates :name            # ActiveRecord macro
  has_many :posts            # ActiveRecord macro
end
```

These are just regular methods called with the class as `self`. Creating your own:

```ruby
class Base
  def self.setting(name, default: nil)
    define_method(name) { instance_variable_get("@#{name}") || default }
    define_method("#{name}=") { |v| instance_variable_set("@#{name}", v) }
  end
end

class Config < Base
  setting :timeout, default: 30
end

c = Config.new
c.timeout   # => 30
```

## Reflection

Inspect the object model at runtime:

```ruby
String.instance_methods(false)   # methods defined directly on String
"hello".methods                  # all methods on this object
String.ancestors                 # full ancestor chain
obj.instance_variables           # list of ivar names
obj.instance_variable_get(:@x)  # read an ivar
obj.send(:private_method)       # call any method, bypassing access control
```

## Related

- [[ruby-language]] — Ruby overview
- [[ruby-classes-objects]] — classes and singleton classes
- [[ruby-modules-mixins]] — hooks via `included`/`extended`
- [[ruby-internals]] — how method lookup is implemented in MRI
