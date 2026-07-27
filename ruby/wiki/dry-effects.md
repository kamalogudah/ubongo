# dry-effects

A [[dry-rb]] gem providing a practical, production-oriented implementation of [[algebraic-effects]] in Ruby. Currently at v0.5.

## The pattern

Every effect involves two roles:

- **User** — `include Dry::Effects.SomeEffect(...)` — declares that this class *uses* the effect
- **Handler** — `include Dry::Effects::Handler.SomeEffect(...)` — provides the implementation

The handler wraps a block; anything called inside that block can use the effect:

```ruby
class CounterMiddleware
  include Dry::Effects::Handler.State(:counter)

  def call(env)
    counter, response = with_counter(0) { @app.call(env) }
    response
  end
end

class CreatePost
  include Dry::Effects.State(:counter)

  def call(values)
    self.counter += 1
  end
end
```

If code uses an effect without a matching handler in the call stack, dry-effects raises a `MissingStateError` (or equivalent) immediately.

## Built-in effects

### Reader

Passes a read-only value down the call stack — the simplest effect. Useful for locale, request context, tenant ID, etc.

```ruby
include Dry::Effects::Handler.Reader(:locale)  # sets with_locale(...)
include Dry::Effects.Reader(:locale)           # gives locale accessor
```

Nested handlers with the same identifier: the innermost wins.
Handlers with different identifiers coexist without interference.

### State

Extends Reader with a *writer* — code can both read and mutate the value. The handler returns `[final_state, block_result]`.

```ruby
include Dry::Effects::Handler.State(:counter)  # with_counter(initial)
include Dry::Effects.State(:counter)           # counter / self.counter=
```

A State handler also eliminates Reader effects with the same identifier.

### Resolve (Dependency Injection)

An effect-based alternative to constructor [[dependency-injection]]. Dependencies are resolved from whatever the handler provides — compatible with any object that responds to `.key?` and `.[]`, including [[ioc-container|Dry::Core::Container]] and `dry-system` containers.

```ruby
class CreateUser
  include Dry::Effects.Resolve(:user_repo)

  def call(values)
    user_repo.create(values)
  end
end

# In tests:
include Dry::Effects::Handler.Resolve
provide(user_repo: FakeRepo.new) { create_user.call(attrs) }

# In middleware (production):
provide(Application) { @app.call(env) }
```

Pass `overridable: true` to allow outer handlers to override specific keys — useful for integration testing an assembled Rack app.

### CurrentTime

Makes `Time.now` an explicit, controllable effect instead of a global side effect:

```ruby
include Dry::Effects::Handler.CurrentTime  # with_current_time { ... }
include Dry::Effects.CurrentTime           # current_time accessor
```

By default the handler captures `Time.now` once and fixes it for the duration of the block. Pass a proc generator to control the value precisely in tests.

### Environment

Like Reader but for key-value pairs, mirroring what `ENV` provides. Falls back to `ENV` if the handler doesn't provide a key:

```ruby
include Dry::Effects.Env(:rack_env)        # rack_env accessor
include Dry::Effects::Handler.Env          # with_env(...)
```

Allows testing without mutating the `ENV` global.

### Cache

Scoped memoization. The handler defines a scope; the user-side caches calls within that scope. Cache is discarded when `with_cache` returns (no persistent storage by default).

```ruby
include Dry::Effects::Handler.Cache(:app)  # with_cache { ... }
prepend Dry::Effects.Cache(app: :find_user) # auto-caches #find_user
# or
include Dry::Effects.Cache(:app)           # manual: cache(:user, id) { ... }
```

### Interrupt

Structured early-exit with semantics like `throw`/`catch` or `raise`/`rescue`. Each interrupt has an identifier to avoid collisions:

```ruby
include Dry::Effects.Interrupt(:division_by_zero)  # division_by_zero method
include Dry::Effects::Handler.Interrupt(:division_by_zero, as: :catch_zero)

error, result = catch_zero { divide.call(a, b) }
```

The handler returns `[interrupted?, return_value]`. Interrupts can carry a payload.

### Defer (Deferred Execution)

Runs blocks on a thread pool (`concurrent-ruby`). Three methods:

- `defer { ... }` — execute on a thread pool, returns a promise
- `wait(promise)` — block until the promise resolves
- `later { ... }` — run *after* the handler exits (safe for post-transaction work)

Default executor is `:io`. Other options: `:fast`, `:immediate`.

### Timeout

Provides a monotonically-decreasing countdown for budget-aware code:

```ruby
include Dry::Effects.Timeout(:http)   # timeout / timed_out?
include Dry::Effects::Handler.Timeout(:http)  # with_timeout(10.0)
```

### Parallel

`par { ... }` / `join(pars)` — like `defer`/`wait` but with explicit join semantics. Intended to be always awaited (not fire-and-forget).

### Cmp (Comparative)

Runs the wrapped block twice — once with `feature? => false`, once with `feature? => true` — and returns both results. Used for safe dark launches:

```ruby
include Dry::Effects.Cmp(:feature)           # feature? accessor
include Dry::Effects::Handler.Cmp(:feature)  # test_feature { }
without, with = test_feature { @app.call(env) }
```

## Composition and handler order

Effects compose freely. The order handlers are nested determines the shape of the return value — this is the algebraic property. See [[algebraic-effects]] for a detailed example.

## Related

- [[algebraic-effects]] — the underlying concept
- [[dependency-injection]] — Resolve effect vs constructor injection
- [[dry-auto-inject]] — the constructor injection alternative
- [[dry-rb]] — the broader ecosystem
