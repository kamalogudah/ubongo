---
title: "Dry Core / Extensions"
source: "https://hanakai.org/learn/dry/dry-core/v1.1/extensions"
author:
published:
created: 2026-06-30
description: "Shared utilities and foundational tools"
tags:
  - "clippings"
---
1. [Dry Core](/learn/dry/dry-core/v1.1)

v1.1

# Extensions

Define extensions that can be later enabled by the user.

```
require "dry/core"

class Foo
  extend Dry::Core::Extensions

  register_extension(:bar) do
     def bar; :bar end
  end
end

Foo.new.bar # => NoMethodError
Foo.load_extensions(:bar)
Foo.new.bar # => :bar
```