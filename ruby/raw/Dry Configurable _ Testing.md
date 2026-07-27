---
title: "Dry Configurable / Testing"
source: "https://hanakai.org/learn/dry/dry-configurable/v1.4/testing"
author:
published:
created: 2026-06-30
description: "Thread-safe configuration mixin for classes"
tags:
  - "clippings"
---
1. [Dry Configurable](/learn/dry/dry-configurable/v1.4)

v1.4

[v1.4](/learn/dry/dry-configurable/v1.4/testing) [v1.3](/learn/dry/dry-configurable/v1.3/testing)

# Testing

### How to reset the config to its original state on testing environmentupdate `spec_helper.rb` :

```
require "dry/configurable/test_interface"

# this is your module/class that extended by Dry::Configurable
module AwesomeModule
  enable_test_interface
end
```

and on spec file (`xxx_spec.rb`) :

```
before(:all) { AwesomeModule.reset_config }
# or
before(:each) { AwesomeModule.reset_config }
```