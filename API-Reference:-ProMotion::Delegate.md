## ProMotion::Delegate

#### on_load(app, options)

First method called when starting your app. Open your first screen, tab bar, or split view here.

```ruby
def on_load(app, options)
  open HomeScreen
end
```

#### on_unload

Fires when the app is about to terminate. Don't do anything crazy here, but it's a last chance
to save state if necessary.

```ruby
def on_unload
  # Unloading!
end
```

#### open_tab_bar(*screens)

Opens a UITabBarController with the specified screens as the root view controller of the current app.
iOS doesn't allow opening a UITabBar as a sub-view.

```ruby
def on_load(app, options)
  open_tab_bar HomeScreen, AboutScreen, ThirdScreen, HelpScreen
end
```

#### open_split_screen(master, detail)

*iPad apps only*
Opens a UISplitScreenViewController with the specified screens as the root view controller of the current app

```ruby
def on_load(app, options)
  open_split_screen MasterScreen, DetailScreen, 
    icon: "split-icon", title: "Split Screen Title" # optional
end
```

#### #status_bar

Class method that allows hiding or showing the status bar.

```ruby
class AppDelegate < PM::Delegate
  status_bar false, animation: :none # :slide, :fade
end
```

#### register_for_push_notifications(*types)

Method you can call to register your app for push notifications. You'll also want to implement
`on_push_notification` and `on_push_registration`.

```ruby
def on_load(app, options)
    register_for_push_notifications :badge, :sound, :alert, :newsstand # or :all
    # ...
end
```

#### unregister_for_push_notifications

Unregisters from all push notifications.

```ruby
def logging_out
  unregister_for_push_notifications
end
```

From a screen you'll have to reference the app_delegate:

```ruby
def log_out
  app_delegate.unregister_for_push_notifications
end
```

#### on_push_registration(token, error)

Method that is called after you attempt to register for notifications. Either `token` or `error`
will be provided.

```ruby
def on_push_registration(token, error)
  if token
    # Push token to your server
  else
    # Display the error
  end
end
```

#### on_push_notification(notification)

Method called when the app is launched via a notification or a notification is received
in-app. `notification` is a PM::PushNotification object which is a thin wrapper around
the notification hash provided by iOS.

```ruby
def on_push_notification(notification)
  notification.alert    # => "My test notification"
  notification.badge    # => 3
  notification.sound    # => "default"
  notification.to_json  # => '{"aps":{"alert":"My test notification","sound":"default"}}'
end
```

### registered_push_notifications

Returns the currently registered notifications as an array of symbols.


