# Wiki Index

29 entity pages across two domains: the **dry-rb gem ecosystem** and **Ruby language fundamentals**.

---

## Ruby Language

| Page | Description |
|---|---|
| [[ruby-language]] | Language overview: OOP characteristics, duck typing, execution model, runtimes, standard library |
| [[ruby-classes-objects]] | Class definitions, instance variables, attr accessors, access control, single inheritance |
| [[ruby-modules-mixins]] | Modules as mixins and namespaces: `include`, `prepend`, `extend`, ancestor chain, Enumerable, Comparable |
| [[ruby-blocks-procs-lambdas]] | Blocks, `yield`, Proc, Lambda, closures, `&:symbol` shorthand — callable objects in Ruby |
| [[ruby-exceptions]] | Exception hierarchy, `rescue`/`raise`/`ensure`/`retry`, custom exception classes, `catch`/`throw` |
| [[ruby-pattern-matching]] | Structural pattern matching with `case/in` (Ruby 3+): array/hash/find patterns, pin operator, `deconstruct` |
| [[ruby-metaprogramming]] | `define_method`, `method_missing`, `class_eval`, hook methods, class macros, reflection |
| [[ruby-threads]] | Thread lifecycle, GIL/MRI concurrency limits, Mutex, ConditionVariable, Fibers, Ractors |
| [[ruby-internals]] | Tokenization → YARV bytecode pipeline, RValue C structs, method lookup caches, GC (mark-and-sweep, generational, incremental) |
| [[unix-processes]] | PID, `fork`, `exec`, CoW, signals, pipes, zombie/orphan processes, daemon processes |
| [[tcp-sockets]] | Berkeley Sockets API, server/client lifecycle, framing strategies, non-blocking I/O, network architecture patterns |
| [[mruby]] | Lightweight embeddable Ruby runtime: C API (`mrb_state`, `mrb_value`), mrbgems, GC arena |

---

## dry-rb Ecosystem

### Overview

| Page | Description |
|---|---|
| [[dry-rb]] | Family of 20+ focused Ruby gems for writing clear, flexible, maintainable applications |

### Dependency Injection

| Page | Description |
|---|---|
| [[dependency-injection]] | Design pattern: objects receive dependencies from outside rather than constructing them internally |
| [[ioc-container]] | Inversion of Control container: registry that resolves and injects dependencies by key |
| [[dry-auto-inject]] | dry-auto_inject gem: automatic dependency injection for Ruby classes via import modules |
| [[injection-strategies]] | The three injection strategies in dry-auto_inject: constructor, keyword arguments, method injection |

### CLI

| Page | Description |
|---|---|
| [[dry-cli]] | dry-cli gem: build rich CLI applications with registered command objects |
| [[cli-commands]] | Core CLI building block: `Dry::CLI::Command` subclass with a `#call` method |
| [[cli-arguments]] | Positional CLI arguments: required/optional, types, descriptions |
| [[cli-options]] | Named CLI flags (`--name=value`): types, aliases, defaults, lists |
| [[cli-subcommands]] | Nesting commands under a namespace path via registration |
| [[cli-variadic-arguments]] | Capturing extra arguments to forward verbatim to a sub-process |
| [[cli-callbacks]] | `before`/`after` hooks on existing commands for third-party extension |

### Configuration

| Page | Description |
|---|---|
| [[dry-configurable]] | Thread-safe hierarchical configuration mixin with typed settings and nested blocks |

### Events

| Page | Description |
|---|---|
| [[dry-events]] | Publish-subscribe event system: register events, subscribe with filters, trigger sync or async |

### Effects

| Page | Description |
|---|---|
| [[algebraic-effects]] | Programming model where side effects are typed capabilities requested by code and fulfilled by handlers |
| [[dry-effects]] | dry-effects gem: practical algebraic effects in Ruby (Reader, Writer, State, Error, Defer, Parallel) |

### Utilities

| Page | Description |
|---|---|
| [[dry-core]] | Shared low-level utilities (Memoizable, Constants, ClassAttributes) used across the dry ecosystem |
