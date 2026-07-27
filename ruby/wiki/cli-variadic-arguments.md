# CLI Variadic Arguments

A mechanism in [[dry-cli]] for capturing extra arguments that are meant to be forwarded verbatim to a sub-process (e.g. `ssh`, `docker`, `ruby`).

## Syntax

The user separates the main command's arguments from the variadic ones with `--` (double dash):

```
$ foo run ruby:latest -- ruby -v
```

Everything before `--` belongs to the [[dry-cli]] command. Everything after `--` is captured as the variadic args.

## Accessing variadic args

The extra arguments arrive in `#call` as the `:args` keyword:

```ruby
class Runner < Dry::CLI::Command
  argument :image, required: true, desc: "Docker image"

  def call(image:, args: [], **)
    system("docker run -it --rm #{image} #{args.join(" ")}")
  end
end

Commands.register "run", Runner
```

```
$ foo run ruby:latest -- ruby -v
# image = "ruby:latest"
# args  = ["ruby", "-v"]
```

## Relationship to array arguments

[[cli-arguments]] with `type: :array` capture remaining positional tokens within the main command. Variadic arguments (via `--`) are different — they are explicitly separated and intended to be forwarded, not consumed by the main command's logic.

## Related

- [[dry-cli]] — the framework
- [[cli-commands]] — where variadic args are handled in `#call`
- [[cli-arguments]] — the main command's own positional inputs
