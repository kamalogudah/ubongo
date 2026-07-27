# CLI Subcommands

Subcommands in [[dry-cli]] are ordinary [[cli-commands|command objects]] registered under a nested path. There is no special base class or interface — nesting is purely a registration detail.

## Registration

```ruby
module Generate
  class Configuration < Dry::CLI::Command
    desc "Generate configuration"
    def call(*); end
  end

  class Test < Dry::CLI::Command
    desc "Generate tests"
    def call(*); end
  end
end

# Two-word name creates the nesting
Commands.register "generate config", Generate::Configuration
Commands.register "generate test",   Generate::Test
```

Or using a block:

```ruby
Commands.register "generate", aliases: ["g"] do |prefix|
  prefix.register "config", Generate::Configuration
  prefix.register "test",   Generate::Test
end
```

## Help output

Running the parent name without a subcommand lists the available subcommands:

```
$ foo generate
Commands:
  foo generate config   # Generate configuration
  foo generate test     # Generate tests
```

## Commands with both subcommands and arguments

A parent command can itself accept [[cli-arguments]] or [[cli-options]] while also having subcommands. When the user passes a token that matches a subcommand name, the subcommand wins:

```ruby
Commands.register "account",       Account
Commands.register "account users", Account::Users
```

```
$ foo account          # calls Account with default format
$ foo account long     # calls Account with format=long
$ foo account users    # calls Account::Users
```

## Aliases

Subcommand aliases work the same as command aliases:

```
$ foo generate config   # full form
$ foo g config          # alias
```

## Related

- [[dry-cli]] — the framework
- [[cli-commands]] — how individual commands are defined and registered
- [[cli-arguments]] — arguments a parent command can still accept
- [[cli-options]] — options a parent command can still accept
