---
title: "Dry Core / Class Attributes"
source: "https://hanakai.org/learn/dry/dry-core/v1.1/classes/class-attributes"
author:
published:
created: 2026-06-30
description: "Shared utilities and foundational tools"
tags:
  - "clippings"
---
1. [Dry Core](/learn/dry/dry-core/v1.1)

v1.1

# Class Attributes

```
require 'dry/core/class_attributes'

class ExtraClass
  extend Dry::Core::ClassAttributes

  defines :hello

  hello 'world'
end

# example with inheritance and type checking
# setting up an invalid value will raise Dry::Core::InvalidClassAttributeValueError

class MyClass
  extend Dry::Core::ClassAttributes

  defines :one, :two, type: Integer

  one 1
  two 2
end

class OtherClass < MyClass
  two 3
end

MyClass.one # => 1
MyClass.two # => 2

OtherClass.one # => 1
OtherClass.two # => 3

# example type checking with dry-types

class Foo
  extend Dry::Core::ClassAttributes

  defines :one, :two, type: Dry::Types['strict.integer']
end
```