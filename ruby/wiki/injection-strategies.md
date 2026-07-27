# Injection Strategies

[[dry-auto-inject]] supports three strategies for how dependencies are passed to `#initialize`. All three use constructor injection — they differ only in argument style.

## Choosing a strategy

Set the strategy when building the injector:

```ruby
Import      = Dry::AutoInject(MyContainer)       # kwargs (default)
Import.hash = Dry::AutoInject(MyContainer).hash  # hash
Import.args = Dry::AutoInject(MyContainer).args  # positional
```

Strategies can also be derived from an existing injector, so you can mix them per class:

```ruby
Import = Dry::AutoInject(MyContainer)

class NormalClass
  include Import["users_repository"]       # uses kwargs
end

class LegacyClass
  include Import.args["users_repository"]  # uses positional
end
```

## Keyword arguments (`kwargs`) — default

Dependencies are passed as keyword arguments. This is the standard Ruby idiom and the recommended choice for new code.

```ruby
MyClass.new(users_repository: my_repo)
```

The `#initialize` signature is `(users_repository: nil)` unless the superclass `#initialize` takes its own kwargs, in which case it becomes `(**args)`.

## Options hash (`hash`)

Dependencies are passed as a single hash. Useful when integrating with classes that already accept an options hash.

```ruby
MyClass.new(users_repository: my_repo)
# or
MyClass.new({users_repository: my_repo})
```

The `#initialize` signature is `(options)`.

## Positional arguments (`args`)

Dependencies are passed as positional arguments in declaration order.

```ruby
MyClass.new(my_repo)
```

The `#initialize` signature is `(users_repository)`. Useful when inheriting from or wrapping classes with positional constructors.

## Related

- [[dry-auto-inject]] — the gem that provides these strategies
- [[dependency-injection]] — the broader pattern
