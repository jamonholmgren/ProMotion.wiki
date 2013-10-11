### Contents

* [Usage](?#usage)
* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)

### Usage

The PM::Delegate gives you ProMotion syntactic sugar for your AppDelegate class.

```ruby
# app/app_delegate.rb
class AppDelegate < PM::Delegate
  status_bar false, animation: :none

  def on_load(app, options)
    register_for_push_notifications :badge, :sound, :alert, :newsstand
    PM.logger.info registered_push_notifications
    open HomeScreen
  end

  def on_unload
    unregister_for_push_notifications
  end

  def on_push_registration(token, error)
    PM.logger.info token
  end

  def on_push_notification(notification)
    PM.logger.info notification.to_json
  end
end
```

### Methods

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

#### will_load(app, options)

Fired just before the app loads. Not usually necessary.

#### on_activate

Fires when the app becomes active.

#### will_deactivate

Fires when the app is about to become inactive.

#### on_enter_background

Fires when the app enters the background.

#### will_enter_foreground

Fires just before the app enters the foreground.

#### open_tab_bar(*screens)

Opens a UITabBarController with the specified screens as the root view controller of the current app.
iOS doesn't allow opening a UITabBar as a sub-view.

```ruby
def on_load(app, options)
  open_tab_bar HomeScreen, AboutScreen, ThirdScreen, HelpScreen
end
```

#### open_split_screen(master, detail)

**iPad apps only**

Opens a UISplitScreenViewController with the specified screens as the root view controller of the current app

```ruby
def on_load(app, options)
  open_split_screen MasterScreen, DetailScreen, 
    icon: "split-icon", title: "Split Screen Title" # optional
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

**NOTE:** From a screen you'll have to reference the app_delegate:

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

#### on_push_notification(notification, launched)

Method called when the app is launched via a notification or a notification is received
in-app. `notification` is a
[PM::PushNotification](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::PushNotification)
object which is a thin wrapper around the notification hash provided by iOS. `launched`
is a boolean letting you know whether the notification initiated your app's launch (true) or
if your app was already running (false).

```ruby
def on_push_notification(notification, launched)
  notification.to_json  # => '{"aps":{"alert":"My test notification","badge":3,"sound":"default"}, "custom": "Jamon Holmgren"}'
  notification.alert    # => "My test notification"
  notification.badge    # => 3
  notification.sound    # => "default"
  notification.custom   # => "Jamon Holmgren"
end
```

#### registered_push_notifications

Returns the currently registered notifications as an array of symbols.

```ruby
def some_method
  registered_push_notifications # => [ :badge, :sound, :alert, :newsstand ]
end
```

#### on_open_url(args = {})

***EDGE feature***

Fires when the application is opened via a URL (utilizing [application:openURL:sourceApplication:annotation:](http://developer.apple.com/library/ios/#documentation/uikit/reference/UIApplicationDelegate_Protocol/Reference/Reference.html#//apple_ref/occ/intfm/UIApplicationDelegate/application:openURL:sourceApplication:annotation:)).

```ruby
def on_open_url(args = {})
  args[:url]        # => the URL used to fire the app (NSURL)
  args[:source_app] # => the bundle ID of the app that is launching your app (string)
  args[:annotation] # => hash with annotation data from the source app
end
```

---

### Class Methods

#### status_bar

Class method that allows hiding or showing the status bar.

```ruby
class AppDelegate < PM::Delegate
  status_bar false, animation: :none # :slide, :fade
end
```

#### tint_color

_EDGE feature_

Class method that allows you to set the application's global tint color for iOS 7 apps.

```ruby
class AppDelegate < ProMotion::Delegate
  tint_color "#D3541F".to_color # Using Bubblewrap's color convenience method
  # or
  # tint_color UIColor.greenColor
end
```

---

### Accessors

#### window

References the UIWindow that is auto-created with the first `open`, `open_tab_bar`, or `open_split_screen` call.

```ruby
def some_method
  self.window #=> UIWindow instance
end
```

#### aps_notification

References the latest Apple Push Services notification. A [PM::PushNotification](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::PushNotification) object.

```ruby
def some_method
  self.aps_notification #=> PM::PushNotification instance
end
```

#### home_screen

References the root screen for the app. **Only set if you open using `open`, not `open_tab_bar` or `open_split_screen`.**

```ruby
def some_method
  self.home_screen #=> PM::Screen instance
end
```