# Ruby Language

Ruby is a dynamically-typed, object-oriented language created by Yukihiro Matsumoto (Matz) and first released on February 24, 1993. Its defining trait: the language stays out of your way, letting you focus on solving problems rather than fighting syntax.

## Key characteristics

- **Everything is an object** — integers, strings, nil, true/false are all objects with methods
- **Blocks everywhere** — anonymous chunks of code passed to methods; the foundation of iterators
- **Dynamic typing** — type is checked at runtime, not compile time
- **Duck typing** — objects are used based on what methods they respond to, not their class
- **Expressive syntax** — reads like natural language; minimal punctuation required
- **Open classes** — any class, including built-in ones, can be reopened and extended
- **Garbage collected** — memory management is automatic

## Core building blocks

| Concept | Description |
|---|---|
| Objects | Every value is an object, including numbers and `nil` |
| Classes | Templates for creating objects; define state and behavior |
| Modules | Namespaces and mixins; no multiple inheritance but unlimited mixin composition |
| Blocks/Procs/Lambdas | First-class callable objects; the basis of iterators and DSLs |
| Symbols | Immutable identifiers (`:name`); cheaper than strings for keys |
| Ranges | Inclusive `(1..10)` or exclusive `(1...10)` sequences |
| Regular Expressions | Built-in `/pattern/` literals with `=~` operator |
| Pattern Matching | `case/in` (Ruby 3+) for structural matching on data |

## Execution model

Ruby source goes through three phases before running:

1. **Tokenization** — source text → token stream
2. **Parsing** — tokens → Abstract Syntax Tree (AST) using LALR grammar
3. **Compilation + Execution** — AST → YARV bytecode → executed on the YARV VM

See [[ruby-internals]] for the full pipeline.

## Ruby versions and runtimes

The standard runtime is **MRI** (Matz's Ruby Interpreter, also called CRuby). The current stable version documented in the Pickaxe Book is **Ruby 3.3**.

Alternative runtimes:
- **JRuby** — runs on the JVM; enables true parallel threading (no GIL)
- **Rubinius** — Ruby implemented in Ruby + C++; educational reference
- **TruffleRuby** — GraalVM-based with JIT compilation
- **mRuby** — minimal embedded Ruby; see [[mruby]] for the full C embedding API

New versions release annually on December 25. Ruby 3.x introduced pattern matching, Ractors for parallelism, and optional type signatures via RBS.

## Standard library highlights

- **Array, Hash, Enumerable** — rich collection API with functional methods (`map`, `select`, `reduce`)
- **String** — mutable by default; frozen with `.freeze` or `# frozen_string_literal: true`
- **Symbol** — immutable interned string; preferred for Hash keys
- **Comparable, Enumerable** — mixins you include to get rich comparison/iteration for free
- **IO / File** — file and network I/O
- **Thread, Fiber, Ractor** — concurrency primitives (see [[ruby-threads]])

## Related

- [[ruby-classes-objects]] — class definitions, instance variables, access control
- [[ruby-modules-mixins]] — modules, `include`, `prepend`, mixin patterns
- [[ruby-blocks-procs-lambdas]] — blocks, Proc, lambda, closures
- [[ruby-exceptions]] — raise, rescue, ensure, catch/throw
- [[ruby-pattern-matching]] — structural pattern matching with `case/in`
- [[ruby-metaprogramming]] — define_method, hooks, singleton classes
- [[ruby-threads]] — concurrency with Thread, Fiber, Ractor, GIL
- [[ruby-internals]] — tokenization, YARV bytecode, garbage collection
