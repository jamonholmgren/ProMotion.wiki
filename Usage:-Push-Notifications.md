## Registering for and handling push notifications

**NOTE: This needs more testing before it's production-ready. Please report issues.**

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

## Testing Push Notifications

The best way to test push notifications is on a device, but it's often useful to test 
them in the simulator. We provide a way to do that from the REPL or in code.

```ruby
PM::PushNotification.simulate alert: "This is my test", badge: 4, sound: "default"
```

This will exercise your `on_notification` method.

You can also create a small app, deploy it to your device, and use the [grocer](https://github.com/grocer/grocer) ruby gem locally to push via irb. You will need
to get the device token from `on_registration` to push to this device.

