## Registering for and handling push notifications

**NOTE: This needs more testing before it's production-ready. Please report issues.**

We provide some nice abstractions for handling push notifications in ProMotion.

```ruby
# app_delegate.rb
class AppDelegate < PM::Delegate
  def on_load(app, options)
    register_for_push_notifications :badge, :sound, :alert, :newsstand # or :all
    # ...
  end

  def on_push_registration(token, error)
    # Either token or error will be set. If token, usually you handle this by pushing it to your server.
  end

  def on_push_notification(notification, just_launched)
    PM.logger.info just_launched # => true if the app was just launched/ false otherwise
    PM.logger.debug notification # => ProMotion::Notification instance
  end
end
```

## ProMotion::Notification

Convenient access to values int the notification

```ruby
def on_push_notification(notification)
  notification.alert    # => "My test notification"
  notification.badge    # => 3
  notification.sound    # => "default"
end
```

## Testing Push Notifications

The best way to test push notifications is on a device, but it's often useful to test 
them in the simulator. We provide a way to do that from the REPL or in code.

```ruby
PM::PushNotification.simulate alert: "This is my test", badge: 4, sound: "default", custom: "custom"

def on_push_notification(notification, just_launched)
  notification.aps # => { alert: "This is my test", badge: sound: "default"}
  notification.alert # => "This is my test"
  notification.custom # => 'custom'
end
```


You can also create a small app, deploy it to your device, and use the [grocer](https://github.com/grocer/grocer) ruby gem locally to push via irb. You will need
to get the device token from `on_push_registration` to push to this device.
