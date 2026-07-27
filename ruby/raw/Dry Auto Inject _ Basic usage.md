---
title: "Dry Auto Inject / Basic usage"
source: "https://hanakai.org/learn/dry/dry-auto_inject/v1.1/basic-usage"
author:
published:
created: 2026-06-30
description: "Automatic dependency injection from a container"
tags:
  - "clippings"
---
1. [Dry Auto Inject](/learn/dry/dry-auto_inject/v1.1)

v1.1

# Basic usage

### RequirementsYou need only one thing before you can use dry-auto\_inject: a container to hold your application’s dependencies. These are commonly known as “inversion of control” containers.

In the Dry ecosystem, you can use [`Dry::Core::Container`](/learn/dry/dry-core/v1.1/container), but any object that the container responds to the `#[]` interface. For example, `my_container["users_repository"]` should return the “users\_repository” object registered with the container.

You may also check [Dry System’s containers](/learn/dry/dry-system/container), which are already integrated with dry-auto\_inject.

### Creating an injectorTo create an injector, pass the container to `Dry::AutoInject`:

```
Import = Dry::AutoInject(my_container)
```

Assign the injector to a constant (or make it globally accessible somehow) so you can refer to it from within your classes.

### Specifying dependenciesTo specify the dependencies for a class, mix in the injector and provide the container identifiers for each dependency:

```
class MyClass
  include Import["users_repository", "deliver_welcome_email"]
end
```

### Using dependenciesEach dependency is available via a reader with a matching name:

```
class MyClass
  include Import["users_repository"]

  def call
    puts users_repository.inspect
  end
end
```

If your container identifiers include delimiters (like `"."`) or other characters that are not allowed within variable or method names, then the final part of the name will be used instead:

```
class MyClass
  include Import["repositories.users"]

  def call
    puts users.inspect
  end
end
```

### Specifying aliases for dependenciesYou can specify dependencies as a hash to provide your own names for each one:

```
class MyClass
  include Import[users_repo: "repositories.users"]

  def call
    puts users_repo.inspect
  end
end
```

If you want to provide a mix of inferred names and aliases, provide the aliases last:

```
class MyClass
  include Import[
    "repositories.users",
    deliver_email: "operations.deliver_welcome_email",
  ]
end
```

### Initializing your objectInitialize your object without any arguments and all the dependencies will be resolved from the the container automatically:

```
my_obj = MyClass.new
```

### Passing manual dependenciesTo provide an alternative object for a dependency, pass it to the initializer with a keyword argument matching the dependency’s name:

```
class MyClass
  include Import["repositories.users"]
end

my_obj = MyClass.new(users: different_repo)
```

This technique is useful when testing your class in isolation. You can pass in test doubles to verify your class’ behaviour under various different circumstances.