# dry-events

A [[dry-rb]] gem providing a publish-subscribe (pub/sub) API. It is the backend used by `dry-monitor`, which in turn powers the monitoring plugin in `dry-system`.

## Setup

Create a publisher by including `Dry::Events::Publisher` with a unique identifier, then register the event types it can emit:

```ruby
require "dry/events/publisher"

class Application
  include Dry::Events::Publisher[:my_publisher]

  register_event("users.created")
end
```

## Publishing

```ruby
app = Application.new
app.publish("users.created", user: "Jane")
```

## Subscribing

### Block-based

```ruby
app.subscribe("users.created") do |event|
  puts event.id       # => "users.created"
  puts event[:user]   # => "Jane"
end
```

### Event listener objects

Implement methods following the naming convention — dots replaced with underscores, prefixed with `on_`:

```ruby
class EventListener
  def on_users_created(event)
    puts event[:user]
  end
end

app.subscribe(EventListener.new)
```

### Unsubscribing

```ruby
listener = EventListener.new
app.subscribe(listener)
app.unsubscribe(listener)
```

## Related

- [[dry-rb]] — the broader ecosystem
