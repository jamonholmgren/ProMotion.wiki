## Registering for and handling push notifications

**NOTE: This is currently under development and planned for release in Version 1.0 or perhaps sooner**

We provide some nice abstractions for handling push notifications in ProMotion.

```ruby
# app_delegate.rb
class AppDelegate < PM::Delegate
  def on_load(app, options)
    register_for_notifications :badge, :sound, :alert, :newsstand # or :all
    # ...
  end

  def on_registration(token, error)
    # Either token or error will be set. If token, usually you handle this by pushing it to your server.
  end

  def on_notification(notification)
    PM.logger.debug notification # => ProMotion::Notification instance
  end
end
```

## ProMotion::Notification

**This is a work in progress.**

This notification object will have convenient accessors to the relevant notification information.
Preliminary plan is:

```ruby
def on_notification(notification)
  notification.alert    # => "My test notification"
  notification.badge    # => 3
  notification.sound    # => "default"
  notification.to_json  # => '{"aps":{"alert":"My test notification","sound":"default"}}'
end

```

