# CLI Callbacks

A hook system in [[dry-cli]] that lets third-party gems register `before` and `after` callbacks on existing [[cli-commands|commands]] without modifying the original gem.

## Registering callbacks

```ruby
# Syntax 1 — block
Commands.before("hello") { |args| puts "debug: #{args.inspect}" }

# Syntax 2 — lambda
Commands.after("hello", &->(args) { puts "bye, #{args.fetch(:name)}" })
```

The `args` hash contains all parsed arguments and options for that command invocation.

## Execution order

Given a `hello` command that prints a greeting, with a before and after callback:

```
$ foo hello Anton
debug: {:name=>"Anton"}    # before callback
hello Anton                # command itself
bye, Anton                 # after callback
```

## Use cases

- Logging or debugging a command's inputs
- Running setup/teardown steps (e.g. loading environment, flushing state)
- Letting a gem extend another gem's CLI without a hard dependency

## Related

- [[dry-cli]] — the framework
- [[cli-commands]] — the commands that callbacks attach to
