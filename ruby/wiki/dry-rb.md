# dry-rb

A family of 20+ focused Ruby gems for writing clear, flexible, and maintainable code. They work well together or standalone in any kind of app, and form the foundation that [[hanami]] is built on.

## Core principles

- **Focused** — each gem has a single clear purpose
- **Composable** — gems handle different concerns and combine cleanly
- **Framework-agnostic** — works with plain Ruby, Hanami, or Rails
- **Explicit over magic** — no surprises, no conventions forcing you down a path
- **Functional** — data-oriented with immutable values and explicit transformations
- **Testable** — small, focused pieces with explicit inputs

## Gem groups

### Validation and data
- `dry-validation` — domain validation with rule-based contracts
- `dry-schema` — coercion and validation for data structures
- `dry-types` — extensible type system with constraints
- `dry-struct` — typed, immutable value objects
- `dry-initializer` — params/options DSL for object initialization
- `dry-logic` — predicate logic and composable rule objects

### Business logic and control flow
- `dry-operation` — step-based DSL for business operations
- `dry-monads` — monads for expressive error handling and composition
- [[dry-effects]] — [[algebraic-effects|algebraic effects]] for managing side effects

### Everyday utilities
- [[dry-configurable]] — thread-safe configuration mixin
- `dry-logger` — structured logging with pluggable formatters
- `dry-inflector` — string inflection and case transformation
- [[dry-core]] — shared utilities, including `Dry::Core::Container` (formerly `dry-container`)
- [[dry-cli]] — framework for building command line applications
- `dry-files` — file system abstraction and utilities

### Architecture and composition
- `dry-system` — dependency container with auto-registration
- [[dry-auto-inject]] — automatic [[dependency-injection]] from a container
- [[dry-events]] — publish-subscribe event system
- `dry-monitor` — instrumentation and monitoring middleware

### Framework integration
- `dry-rails` — dry-rb integration for Rails applications
