---
title: "Dry Core / Cache"
source: "https://hanakai.org/learn/dry/dry-core/v1.1/cache"
author:
published:
created: 2026-06-30
description: "Shared utilities and foundational tools"
tags:
  - "clippings"
---
1. [Dry Core](/learn/dry/dry-core/v1.1)

v1.1

# Cache

Allows you to cache call results that are solely determined by arguments.

```
require "dry/core"

class Foo
  extend Dry::Core::Cache

  attr_reader :source

  def initialize(source)
    @source = source
  end

  def heavy_computation(arg1, arg2)
    fetch_or_store(source, arg1, arg2) { source ^ arg1 ^ arg2 }
  end
end
```

### NoteBeware Proc instance hashes are not equal, i.e. `-> { 1 }.hash != -> { 1 }.hash`.  
This means you shouldn’t pass Procs in args unless you’re sure they are always the same instances, otherwise you introduce a memory leak