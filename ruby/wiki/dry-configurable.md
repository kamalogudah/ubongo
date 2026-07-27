# dry-configurable

A [[dry-rb]] gem that adds thread-safe configuration behaviour to classes, modules, or object instances via a mixin.

## Setup

`extend` for class/module-level config, `include` for per-instance config:

```ruby
class App
  extend Dry::Configurable

  setting :adapter
  setting :pool, default: 5, reader: true
  setting :database do
    setting :dsn, default: "sqlite:memory"
  end
  setting :path, default: "test", constructor: proc { |v| Pathname(v) }
end

App.config.database.dsn     # => "sqlite:memory"
App.config.adapter = :grpc
App.pool                    # => 5  (reader: true creates a method on the class)
```

```ruby
class Client
  include Dry::Configurable  # per-instance
  setting :adapter
end

c1 = Client.new
c2 = Client.new
c1.config.adapter = :grpc
c2.config.adapter = :http   # independent
```

## Key setting options

| Option | Purpose |
|---|---|
| `default:` | Value used when not explicitly set |
| `constructor:` | Callable that transforms the value at assignment time |
| `reader: true` | Defines an `attr_reader`-style accessor directly on the configured object |

## Configure block syntax

```ruby
App.configure do |config|
  config.adapter = :grpc
  config.database.dsn = "postgres://localhost/mydb"
end
```

Returns the configured object, so instances can be chained fluently.

## Finalizing

Lock a config against further changes after boot:

```ruby
App.config.finalize!

App.config.adapter = :http
# => raises Dry::Configurable::FrozenConfigError
```

Pass `freeze_values: true` to also freeze each stored value:

```ruby
App.config.finalize!(freeze_values: true)
```

## Converting to Data (`#to_data`)

Returns a frozen [`Data`](https://docs.ruby-lang.org/en/4.0/Data.html) snapshot — useful in hot paths where repeatedly dispatching through `method_missing` is a bottleneck:

```ruby
App.config.finalize!
data = App.config.to_data
data.adapter          # => :grpc  (fast Data accessor, no method_missing)
data.database.dsn     # => "postgres://localhost/mydb"
```

Requires the config to be finalized first — raises `Dry::Configurable::FrozenConfigError` otherwise.

**Values are captured by reference.** Mutating a mutable value after calling `#to_data` is reflected in the snapshot.

**Reserved names:** setting names that collide with `Data` instance methods (`hash`, `members`, `to_h`, `with`) raise `ArgumentError` at definition time.

### `reader: true` vs `#to_data`

| | `reader: true` | `#to_data` |
|---|---|---|
| Accessor lives on | the configured class/instance | a separate frozen `Data` object |
| Covers all settings? | Per setting, opt-in | Entire config tree automatically |
| Requires finalize? | No | Yes |
| Best for | Simple ergonomics | Hot-path reads with caching |

## Testing

Reset config state between tests using the test interface:

```ruby
# spec_helper.rb
require "dry/configurable/test_interface"
MyApp.enable_test_interface

# spec files
before(:each) { MyApp.reset_config }
```

## Related

- [[dry-rb]] — the broader ecosystem
- [[dry-core]] — provides the foundational container used internally
