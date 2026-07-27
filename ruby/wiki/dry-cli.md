# dry-cli

A [[dry-rb]] gem for building rich Command Line Interface (CLI) applications in Ruby. Commands are plain Ruby objects — registered, not convention-based — with built-in support for arguments, options, subcommands, aliases, and callbacks.

## Setup

```ruby
require "dry/cli"

module MyApp
  module CLI
    module Commands
      extend Dry::CLI::Registry
      # register commands here
    end
  end
end

Dry::CLI.new(MyApp::CLI::Commands).call
```

## Key concepts

| Concept | Description |
|---|---|
| [[cli-commands]] | Subclasses of `Dry::CLI::Command`, registered to a name |
| [[cli-arguments]] | Positional tokens after the command name |
| [[cli-options]] | Named flags (`--flag=value`) after arguments |
| [[cli-subcommands]] | Commands registered under a nested path |
| [[cli-callbacks]] | `before`/`after` hooks registered by third-party gems |
| [[cli-variadic-arguments]] | Extra args forwarded to a sub-process via `--` |

## Minimal example

```ruby
class Version < Dry::CLI::Command
  desc "Print version"

  def call(*)
    puts "1.0.0"
  end
end

Commands.register "version", Version, aliases: ["v", "-v", "--version"]
```

## Help output

Running the executable without arguments prints all registered commands. Each command also supports `--help` / `-h` automatically.

```
$ myapp
Commands:
  myapp version   # Print version

$ myapp version --help
Command:
  myapp version
Usage:
  myapp version
Description:
  Print version
```

## Related

- [[dry-rb]] — the broader ecosystem
- [[cli-commands]] — defining and registering commands
- [[cli-arguments]] — positional inputs
- [[cli-options]] — named flag inputs
- [[cli-subcommands]] — nested command namespaces
- [[cli-callbacks]] — extensibility hooks
- [[cli-variadic-arguments]] — pass-through arguments
