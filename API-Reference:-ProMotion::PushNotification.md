### Contents

* [Usage](?#usage)
* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)

### Usage

You receive this object in your AppDelegate's `on_push_notification` method.

```ruby
def on_push_notification(notification, launched)
  notification.to_json  # => '{"aps":{"alert":"My test notification","badge":3,"sound":"default"}, "custom": "Jamon Holmgren"}'
  notification.alert    # => "My test notification"
  notification.badge    # => 3
  notification.sound    # => "default"
  notification.custom   # => "Jamon Holmgren"
end
```

The best way to test push notifications is on a device, but it's often useful to test 
them in the simulator. We provide a way to do that from the REPL or in code.

```ruby
# In REPL
PM::PushNotification.simulate alert: "This is my test", badge: 4, sound: "default", custom: "custom"
```
```ruby
def on_push_notification(notification, launched)
  notification.aps # => { alert: "This is my test", badge: sound: "default"}
  notification.alert # => "This is my test"
  notification.custom # => 'custom'
end
```

### Methods

#### alert

Returns the alert string for the push notification object.

```ruby
notification.alert    # => "My test notification"
```

#### badge

Returns the badge number for the push notification object, if it exists.

```ruby
notification.badge    # => 3
```

#### sound

Returns a string representing the sound for the push notification object, if it exists.

```ruby
notification.sound    # => "sound"
```

#### to_json

Returns a json string representation of the push notification object.

```ruby
notification.to_json  # => '{"aps":{"alert":"My test notification","sound":"default"},"custom":"something custom"}'
```

#### (custom methods)

A `method_missing` implementation will respond to all methods that are keys in the notification hash. It
will raise a NoMethodError if there isn't a corresponding key.

```ruby
# Given: '{"aps":{"alert":"My test notification","sound":"default"}, "my_custom_key": "My custom data"}'
notification.my_custom_key # => "My custom data"
notification.no_key_here # => NoMethodError
```

### Class Methods

**None.**

### Accessors

#### notification

Returns the raw notification object provided by iOS.

```ruby
notification.notification # => Hash
```