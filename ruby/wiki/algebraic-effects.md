# Algebraic Effects

A programming model in which side effects — IO, state, time, randomness, dependency resolution — are represented as typed capabilities that code *requests* rather than *performs*. A separate handler layer decides how each effect is fulfilled.

## Core idea

Any effect has two parts:

- **Introduction** (throwing the effect) — the business code declares what it needs, e.g. "give me the current time"
- **Elimination** (handling the effect) — a surrounding handler provides the actual implementation

This separates the *what* from the *how*, making business code testable without mocking global state.

## Contrast with conventional approaches

| Approach | How time is obtained | How to test |
|---|---|---|
| `Time.now` directly | Global side effect | `allow(Time).to receive(:now)` (fragile) |
| Pass time as argument | Explicit parameter everywhere | Just pass a value |
| Algebraic effect | Request via `current_time` effect | Provide a handler in tests |

## Composability

Effects compose freely. The order in which handlers wrap each other changes the shape of the result — this is intentional and well-defined behaviour, not a bug:

```ruby
# Handler order: State wraps Cmp
with_greetings_given(0) { test_excitement { greet.call("Alice") } }
# => [2, ["1. Hello Alice", "2. Hello Alice!"]]

# Handler order: Cmp wraps State
test_excitement { with_greetings_given(0) { greet.call("Alice") } }
# => [[1, "1. Hello Alice"], [1, "1. Hello Alice!"]]
```

## Why not monads?

Algebraic effects solve similar problems to monad stacks (Reader, State, Writer…) but avoid the need for monad transformers and their composition overhead. The handler stack is managed at the call site rather than threaded through every type signature.

## In Ruby

[[dry-effects]] is a production-oriented implementation. It is intended to become the standard effect system across the [[dry-rb]] and rom-rb ecosystems.

## Related

- [[dry-effects]] — Ruby implementation
- [[dependency-injection]] — one effect use-case (Resolve)
