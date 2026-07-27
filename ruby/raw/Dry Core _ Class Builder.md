---
title: "Dry Core / Class Builder"
source: "https://hanakai.org/learn/dry/dry-core/v1.1/classes/class-builder"
author:
published:
created: 2026-06-30
description: "Shared utilities and foundational tools"
tags:
  - "clippings"
---
1. [Dry Core](/learn/dry/dry-core/v1.1)

v1.1

# Class Builder

```
require 'dry/core/class_builder'

builder = Dry::Core::ClassBuilder.new(name: 'MyClass')

klass = builder.call
klass.name # => "MyClass"
```