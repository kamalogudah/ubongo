---
title: "Getting started / Overview"
source: "https://hanakai.org/learn/dry/getting-started"
author:
published:
created: 2026-06-30
description: "Introduction to the dry-rb ecosystem"
tags:
  - "clippings"
---
1. [Getting started](/learn/dry/getting-started)

# Overview

Welcome to Dry! This is a family of 20+ focused Ruby gems that help you write clear, flexible, and maintainable code. From business logic to everyday utilities, these gems work great together or standalone in any kind of app.

This guide is your map of the ecosystem. Each gem has its own guide — follow any link for a full introduction and reference.

## What Dry is aboutDry gems are:

- **Focused.** Each gem has a clear purpose, and does it well.
- **Composable.** Each gem handles a different concern, so they combine cleanly.
- **Framework-agnostic.** Works in plain Ruby, Hanami, or Rails.
- **Explicit over magic.** Clear code, no surprises.
- **Functional.** Data-oriented, with immutable values and explicit transformations.
- **Testable.** Small, focused pieces with explicit inputs make for straightforward tests.

Dry is also the foundation Hanami is built on — if you use Hanami, you’re already using Dry, and are in a great position to use more of these gems.

## See Dry in actionWant to see what Dry code actually looks like? The [Dry overview](/dry) tours the headline gems with code examples.

## Where to startPick a path that fits what you’re building:

- **Building a full app, with Hanami, Rails, or anything else.** Start with [Dry Validation](/learn/dry/dry-validation) for inputs and [Dry Operation](/learn/dry/dry-operation) for organising processes, with [Dry Types](/learn/dry/dry-types) and [Dry Struct](/learn/dry/dry-struct) to model your domain. [Hanami](/learn/hanami) ships with these wired up and ready to use; for Rails, [Dry Rails](/learn/dry/dry-rails) is the easiest way in.
- **Writing a CLI.** [Dry CLI](/learn/dry/dry-cli) is a self-contained framework for building rich command line apps — argument parsing, subcommands, help text, and full Ruby underneath.
- **Authoring a gem.** [Dry Core](/learn/dry/dry-core), [Dry Initializer](/learn/dry/dry-initializer), and [Dry Configurable](/learn/dry/dry-configurable) cover the everyday needs of library code. [Dry Logger](/learn/dry/dry-logger) gives you structured logging without forcing it on your users.
- **Exploring functional Ruby.** [Dry Monads](/learn/dry/dry-monads) and [Dry Effects](/learn/dry/dry-effects) bring monadic composition and algebraic effects to Ruby in idiomatic ways.

## The gemsRead on for the full map of the ecosystem, grouped by what each gem helps you do.

### Validation and dataDescribe the shape of your data, transform untrusted input into trusted values, and build typed objects you can rely on.

- **[Dry Validation](/learn/dry/dry-validation)** — domain validation with rule-based contracts.
- **[Dry Schema](/learn/dry/dry-schema)** — coercion and validation for data structures.
- **[Dry Types](/learn/dry/dry-types)** — an extensible type system with constraints.
- **[Dry Struct](/learn/dry/dry-struct)** — typed, immutable value objects.
- **[Dry Initializer](/learn/dry/dry-initializer)** — a params and options DSL for object initialization.
- **[Dry Logic](/learn/dry/dry-logic)** — predicate logic and composable rule objects.

### Business logic and control flowWrite explicit, testable business logic with clear paths for success and failure.

- **[Dry Operation](/learn/dry/dry-operation)** — a step-based DSL for business operations.
- **[Dry Monads](/learn/dry/dry-monads)** — monads for expressive error handling and composition.
- **[Dry Effects](/learn/dry/dry-effects)** — algebraic effects for managing side effects.

### Everyday utilitiesPractical, standalone helpers for both libraries and apps.

- **[Dry Configurable](/learn/dry/dry-configurable)** — a thread-safe configuration mixin for classes.
- **[Dry Logger](/learn/dry/dry-logger)** — structured logging with pluggable formatters.
- **[Dry Inflector](/learn/dry/dry-inflector)** — string inflection and case transformation.
- **[Dry Core](/learn/dry/dry-core)** — shared utilities used across the Dry gems.
- **[Dry CLI](/learn/dry/dry-cli)** — a framework for building command line applications.
- **[Dry Files](/learn/dry/dry-files)** — a file system abstraction and utilities.

### Architecture and compositionStructure apps around clear boundaries, loosely coupled components, and explicit dependencies.

- **[Dry System](/learn/dry/dry-system)** — a dependency container with auto-registration (the basis for Hanami’s [slices](/learn/hanami/app/slices)).
- **[Dry Auto Inject](/learn/dry/dry-auto_inject)** — automatic dependency injection from a container.
- **[Dry Events](/learn/dry/dry-events)** — a publish-subscribe event system.
- **[Dry Monitor](/learn/dry/dry-monitor)** — instrumentation and monitoring middleware.

### Framework integration- **[Dry Rails](/learn/dry/dry-rails)** — a Dry-rb integration for Rails applications.

### Legacy gemsThese remain for reference but are no longer recommended for new projects.

- **[Dry Container](/learn/dry/dry-container)** — now [part of Dry Core](/learn/dry/dry-core).
- **[Dry Equalizer](/learn/dry/dry-equalizer)** — now [part of Dry Core](/learn/dry-core/equalizer).
- **[Dry Matcher](/learn/dry/dry-matcher)** — superseded by [Dry Monads pattern matching](/learn/dry-monads/pattern-matching)
- **[Dry Transaction](/learn/dry/dry-transaction)** — superseded by [Dry Operation](/learn/dry/dry-operation).
- **[Dry View](/learn/dry/dry-view)** — renamed to [Hanami View](/learn/hanami/views).