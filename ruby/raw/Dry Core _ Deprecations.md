---
title: "Dry Core / Deprecations"
source: "https://hanakai.org/learn/dry/dry-core/v1.1/deprecations"
author:
published:
created: 2026-06-30
description: "Shared utilities and foundational tools"
tags:
  - "clippings"
---
1. [Dry Core](/learn/dry/dry-core/v1.1)

v1.1

# Deprecations

To deprecate ruby methods you need to extend the `Dry::Core::Deprecations` module with a tag that will be displayed in the output. For example:

```
require "dry/core"

class Foo
  extend Dry::Core::Deprecations[:tag]

  def self.old_class_api; end
  def self.new_class_api; end

  deprecate_class_method :old_class_api, :new_class_api

  def old_api; end
  def new_api; end

  deprecate :old_api, :new_api
end

Foo.old_class_api
# => [tag] Foo.old_class_api is deprecated and will be removed in the next major version
# => Please use Foo.new_class_api instead.
# => file.rb:9:in \`<class:Foo>'

Foo.new.old_api
# => [tag] Foo#old_api is deprecated and will be removed in the next major version
# => Please use Foo#new_api instead.
# => file.rb:14:in \`<class:Foo>'
```