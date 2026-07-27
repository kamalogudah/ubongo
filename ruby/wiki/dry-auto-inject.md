# dry-auto_inject

A [[dry-rb]] gem that provides low-impact automatic [[dependency-injection]] for Ruby classes. It works with any [[ioc-container]] that responds to `#[]`.

## Why use it

Manually writing constructors and readers for every dependency is repetitive. `dry-auto_inject` eliminates that boilerplate — adding a dependency is as simple as adding a string to a list.

## Setup

Create an injector by passing a container to `Dry::AutoInject`:

```ruby
Import = Dry::AutoInject(MyContainer)
```

Assign it to a constant so classes can include it.

## Declaring dependencies

```ruby
class CreateUser
  include Import["users_repository", "mailer"]

  def call(attrs)
    user = users_repository.create(attrs)
    mailer.welcome(user)
  end
end
```

Each identifier maps to a reader with the same name. If the identifier contains a delimiter (`.`), only the last segment is used as the reader name:

```ruby
include Import["repositories.users"]  # reader: users
```

Custom names via a hash:

```ruby
include Import[repo: "repositories.users"]
```

## Instantiation

With no arguments, all dependencies resolve from the container automatically:

```ruby
CreateUser.new
```

Pass keyword arguments to override specific dependencies — useful in tests:

```ruby
CreateUser.new(users_repository: FakeRepository.new)
```

## How it works

Including the injector module injects two methods into the class:

- `.new` — resolves missing dependencies from the container, then delegates to `#initialize`
- `#initialize` — receives dependencies as arguments and assigns them to instance variables exposed via `attr_reader`

See [[injection-strategies]] for how the initializer signature varies.

## Injection strategies

Three strategies control how dependencies are passed to `#initialize`:

- **kwargs** (default) — keyword arguments
- **hash** — single options hash
- **args** — positional arguments

```ruby
Import        = Dry::AutoInject(MyContainer)        # kwargs
Import.hash   = Dry::AutoInject(MyContainer).hash   # hash
Import.args   = Dry::AutoInject(MyContainer).args   # positional
```

See [[injection-strategies]] for details.

## Related

- [[dependency-injection]] — the pattern this gem automates
- [[ioc-container]] — the container that holds the resolved objects
- [[injection-strategies]] — configuring how dependencies are passed
- [[dry-rb]] — the broader ecosystem
