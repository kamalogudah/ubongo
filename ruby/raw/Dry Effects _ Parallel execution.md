---
title: "Dry Effects / Parallel execution"
source: "https://hanakai.org/learn/dry/dry-effects/v0.5/effects/parallel"
author:
published:
created: 2026-06-30
description: "Algebraic effects for managing side effects"
tags:
  - "clippings"
---
1. [Dry Effects](/learn/dry/dry-effects/v0.5)

v0.5

# Parallel execution

There are two effects for using parallelism:

- `par` creates a unit of parallel execution;
- `join` combines an array of units to the array of their results.

`par`/`join` is almost identical to `defer`/`wait` from [`Defer`](/learn/dry/dry-effects/effects/defer), the difference is in the semantics. `defer` is not supposed to be always awaited, it’s usually fired-and-forgotten. On the contrary, `par` is meant to be `join`ed at some point.

```
class MakeRequests
  include Dry::Effects.Resolve(:make_request)

  def call(urls)
    # Run every request in parallel and combine their results
    urls.map { |url| par { make_request.call(url) } }.then { |pars| join(pars) }
  end
end
```

Just as [`Defer`](/learn/dry/dry-effects/effects/defer), `Parallel` uses `concurrent-ruby` under the hood.