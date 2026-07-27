# IoC Container

An Inversion of Control container holds an application's dependencies and resolves them on demand. Objects ask the container for what they need rather than building it themselves.

## Interface contract

Any object that responds to `#[]` (and `.key?` for the [[dry-effects]] Resolve effect) qualifies as a container:

```ruby
my_container["users_repository"]  # => <UsersRepository instance>
```

## Minimal custom container

```ruby
class MyContainer
  def self.[](name)
    case name
    when "users_repository" then UsersRepository.new
    when "operations.create_user" then CreateUser.new
    end
  end
end
```

## Dry::Core::Container

The standard [[dry-rb]] container lives in [[dry-core]] as `Dry::Core::Container` (it used to be the standalone `dry-container` gem). It is thread-safe and powers `dry-system`.

### Registration

```ruby
container = Dry::Core::Container.new

# Block registration — called on each resolve by default
container.register(:user_repo) { UserRepo.new }

# call: false — resolves the proc itself, does not call it
container.register(:my_proc, call: false) { -> { :result } }

# memoize: true — calls the block once, then caches the result
container.register(:singleton, memoize: true) { HeavyObject.new }
```

### Namespaces

```ruby
container.namespace("repositories") do
  namespace("checkout") do
    register("orders") { [] }
  end
end

container.resolve("repositories.checkout.orders")
```

### Resolution

```ruby
container.resolve(:user_repo)
container[:user_repo]          # shorthand
```

### Mixin

Use as a class-level or instance-level mixin:

```ruby
class AppContainer
  extend Dry::Core::Container::Mixin
end
AppContainer.register(:item, :my_item)
AppContainer[:item]  # => :my_item
```

### Stubbing in tests

```ruby
require "dry/container/stub"
container.enable_stubs!
container.stub(:redis, FakeRedis.new)
container[:redis]          # => FakeRedis
container.unstub(:redis)   # restore one key
container.unstub           # restore all
```

## dry-rb containers

`dry-system` builds on `Dry::Core::Container` and adds auto-registration — components are discovered from files automatically, making manual `register` calls optional for most of the app.

## Usage with dry-auto_inject

Pass any container to `Dry::AutoInject` to produce an injector module:

```ruby
Import = Dry::AutoInject(MyContainer)
```

See [[dry-auto-inject]] and [[dependency-injection]] for the full picture.

## Related

- [[dry-core]] — where `Dry::Core::Container` lives
- [[dry-auto-inject]] — uses a container to inject dependencies automatically
- [[dry-effects]] — Resolve effect also accepts a container compatible with `.key?` + `.[]`
- [[dependency-injection]] — the broader pattern an IoC container enables
