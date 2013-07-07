You receive this object in your AppDelegate's `on_push_notification` method.

### Contents

* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)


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

Returns the sound string for the push notification object, if it exists.

```ruby
notification.sound    # => "sound"
```

#### to_json

Returns a json string representation of the push notification object.

```ruby
notification.to_json  # => '{"aps":{"alert":"My test notification","sound":"default"}}'
```

#### (custom methods)

A `method_missing` implementation will respond to all methods that are keys in the notification hash.

```ruby
# Given: '{"aps":{"alert":"My test notification","sound":"default"}, "my_custom_key": "My custom data"}'
notification.my_custom_key # => "My custom data"
```



See [Usage: Push Notifications](https://github.com/clearsightstudio/ProMotion/wiki/Usage:-Push-Notifications) for more info.