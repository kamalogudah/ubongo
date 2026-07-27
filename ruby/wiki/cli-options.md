# CLI Options

Named arguments passed after the command name and any positional [[cli-arguments]] in [[dry-cli]]. They use the `--name=value` syntax.

## Declaration

```ruby
class Request < Dry::CLI::Command
  option :mode, default: "http", values: %w[http http2], aliases: ["-m"], desc: "Request mode"

  def call(**options)
    puts "mode: #{options.fetch(:mode)}"
  end
end
```

Key parameters:

| Parameter | Purpose |
|---|---|
| `default:` | Value used when the option is not provided |
| `values:` | Allowlist — passing anything else raises an error |
| `aliases:` | Short flags like `"-m"` |
| `desc:` | Description shown in `--help` output |

## Types

### Boolean options

Declare with `type: :boolean`. Presence sets it `true`; `--no-flag` sets it `false`.

```ruby
option :graceful, type: :boolean, default: true, desc: "Graceful stop"
```

```
$ foo stop             # graceful: true
$ foo stop --no-graceful  # graceful: false
```

### Array options

Declare with `type: :array`. Pass a comma-separated list.

```ruby
option :apps, type: :array, default: [], aliases: ["-a"], desc: "Target apps"
```

```
$ foo generate config --apps=web,api
# apps: ["web", "api"]
```

## Validation

Providing a value not in `values:` raises an error automatically:

```
$ foo request --mode=unknown
ERROR: "foo request" was called with arguments "--mode=unknown"
```

## Related

- [[dry-cli]] — the framework
- [[cli-commands]] — where options are declared
- [[cli-arguments]] — positional counterpart to options
