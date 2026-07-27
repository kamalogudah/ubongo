# CLI Arguments

Positional tokens passed after the command name in [[dry-cli]]. They are declared with `argument` inside a [[cli-commands|command class]].

## Declaration

```ruby
class Greet < Dry::CLI::Command
  argument :name, required: true, desc: "Name to greet"
  argument :age,                  desc: "Age (optional)"

  def call(name:, age: nil, **)
    puts "Hello, #{name}#{age ? ", age #{age}" : ""}."
  end
end
```

## Required vs optional

- `required: true` — the CLI raises an error if not provided
- no `required:` — the argument is optional and defaults to `nil` unless you specify `default:`

```
$ foo greet Luca
Hello, Luca.

$ foo greet
ERROR: "foo greet" was called with no arguments
Usage: "foo greet NAME"
```

## Array arguments

Declare `type: :array` to capture all remaining tokens into a single array. Must be the last argument declared, since it consumes everything that follows.

```ruby
argument :dirs, type: :array, required: false, desc: "Directories"
```

```
$ foo exec test spec/a spec/b
# dirs => ["spec/a", "spec/b"]
```

## Relationship to options

Arguments are positional (order matters). [[cli-options]] are named (`--flag=value`) and come after arguments.

## Related

- [[dry-cli]] — the framework
- [[cli-commands]] — where arguments are declared
- [[cli-options]] — named counterpart to arguments
- [[cli-variadic-arguments]] — pass-through args forwarded to sub-processes
