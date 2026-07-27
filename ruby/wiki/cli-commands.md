# CLI Commands

The core building block of [[dry-cli]]. A command is a subclass of `Dry::CLI::Command` that must implement `#call(*)`.

## Defining a command

```ruby
class Hello < Dry::CLI::Command
  desc "Greet someone"

  def call(*)
    puts "Hello!"
  end
end
```

`desc` sets the text shown in the help listing.

## Registering a command

There is no naming convention — you explicitly register a command object under a command name string:

```ruby
module Commands
  extend Dry::CLI::Registry
end

Commands.register "hello", Hello
Commands.register "version", Version, aliases: ["v", "-v", "--version"]
```

The class name and the command name are independent. Registering the same command object under multiple names gives you aliases without extra code.

## Hiding commands

Pass `hidden: true` to omit a command from the help listing while keeping it functional:

```ruby
Commands.register "debug", DebugCommand, hidden: true
```

## Command dispatch

`Dry::CLI.new(Commands).call` reads `ARGV` and dispatches to the matching command's `#call` method. Arguments and options are parsed and passed as keyword arguments.

## Related

- [[dry-cli]] — the framework
- [[cli-arguments]] — positional inputs a command can declare
- [[cli-options]] — named flag inputs a command can declare
- [[cli-subcommands]] — commands nested under a parent name
- [[cli-callbacks]] — before/after hooks on a command
