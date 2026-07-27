# dry-core

A foundational [[dry-rb]] gem providing shared low-level utilities used across the dry ecosystem. It is small by design — each feature is opt-in.

## Features

### Cache

Memoises results keyed by arbitrary arguments via `fetch_or_store`:

```ruby
class Foo
  extend Dry::Core::Cache

  def heavy_computation(arg1, arg2)
    fetch_or_store(source, arg1, arg2) { source ^ arg1 ^ arg2 }
  end
end
```

**Warning:** do not pass `Proc` instances as cache keys — their `#hash` values are not equal across instances, which leaks memory.

### Container

`Dry::Core::Container` is a simple, thread-safe [[ioc-container]]. It is what used to be the standalone `dry-container` gem. It powers containers in `dry-system` and integrates directly with [[dry-auto-inject]].

See [[ioc-container]] for full usage.

### Class Attributes

Inheritable, optionally type-checked class-level attributes:

```ruby
class MyClass
  extend Dry::Core::ClassAttributes

  defines :one, :two, type: Integer
  one 1
  two 2
end

class SubClass < MyClass
  two 3  # overrides; one is inherited
end
```

Setting an invalid value raises `Dry::Core::InvalidClassAttributeValueError`.

### Class Builder

Builds named classes programmatically:

```ruby
klass = Dry::Core::ClassBuilder.new(name: "MyClass").call
klass.name  # => "MyClass"
```

### Constants

Frozen, reusable empty objects to avoid allocation:

- `EMPTY_ARRAY`, `EMPTY_HASH`, `EMPTY_OPTS`, `EMPTY_SET`, `EMPTY_STRING`
- `Undefined` — a sentinel for "no argument was passed," distinguishable from `nil`

### Deprecations

Tag and redirect deprecated methods:

```ruby
class Foo
  extend Dry::Core::Deprecations[:my_gem]

  deprecate :old_api, :new_api
  deprecate_class_method :old_class_api, :new_class_api
end
```

### Equalizer

Mixin that generates `==`, `eql?`, `hash`, and `inspect` based on named attributes:

```ruby
class Point
  include Dry::Core::Equalizer(:x, :y)
end
```

Options: `inspect: false` to skip `#inspect` override; `immutable: true` to memoize `#hash`.

### Extensions

Define opt-in extensions that users explicitly activate:

```ruby
class Foo
  extend Dry::Core::Extensions

  register_extension(:bar) { def bar = :bar }
end

Foo.load_extensions(:bar)
Foo.new.bar  # => :bar
```

## Related

- [[ioc-container]] — `Dry::Core::Container` documented in detail
- [[dry-rb]] — the broader ecosystem
- [[dry-auto-inject]] — uses `Dry::Core::Container`
