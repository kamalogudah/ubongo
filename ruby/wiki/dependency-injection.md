# Dependency Injection

A design pattern where an object receives its dependencies from the outside rather than creating them itself. This makes code easier to understand, test, and refactor.

## The problem it solves

When a class instantiates its own dependencies, it is tightly coupled to specific implementations. Changing a dependency requires changing the class itself, and testing in isolation requires workarounds.

Dependency injection inverts this: the caller (or a container) decides what gets passed in.

## Constructor injection

The most common form — dependencies are passed at object creation time:

```ruby
class CreateUser
  def initialize(users_repository:)
    @users_repository = users_repository
  end

  def call(attrs)
    @users_repository.create(attrs)
  end
end
```

In Ruby with [[dry-auto-inject]], this wiring is handled automatically by a [[ioc-container]]:

```ruby
Import = Dry::AutoInject(MyContainer)

class CreateUser
  include Import["users_repository"]

  def call(attrs)
    users_repository.create(attrs)
  end
end
```

## Benefits

- **Testability** — pass in test doubles without monkey-patching
- **Flexibility** — swap implementations without touching the dependent class
- **Clarity** — dependencies are explicit and visible at the class boundary

## Two approaches in dry-rb

Both solve the same problem; choose based on your architecture:

| | [[dry-auto-inject]] | [[dry-effects]] Resolve |
|---|---|---|
| Mechanism | Constructor injection via mixin | Effect handler in the call stack |
| Wiring | Container resolved at `.new` | Handler provided per request/test |
| Override in tests | Pass keyword args to constructor | `provide(user_repo: double)` block |
| Requires container? | Yes | Any hash-like object |

## Related

- [[dry-auto-inject]] — automates constructor injection in Ruby
- [[dry-effects]] — Resolve effect as an alternative DI mechanism
- [[ioc-container]] — holds and resolves dependencies
- [[injection-strategies]] — keyword args, hash, or positional args
