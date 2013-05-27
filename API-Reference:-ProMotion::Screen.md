## ProMotion::Screen

PM::Screen is the main object in ProMotion and a subclass of UIViewController. It adds a lot of syntactic sugar and abstraction to make your life easier.

#### modal?

Returns if the screen was opened in a modal window. (was `is_modal?`)

#### nav_bar?

Returns if the screen is contained in a navigation controller. (was `has_nav_bar?`)

#### set_tab_bar_item(args)

Creates the tab that is shown in a tab bar item.
Arguments: <code>{ icon: "imagename", systemIcon: UISystemIconContacts, title: "tabtitle" }</code>


#### on_appear

Callback for when the screen appears.

#### will_appear

Callback for before the screen appears.
This is a good place to put your view constructors, but be careful that
you don't add things more than on subsequent screen loads.    


#### will_disappear

Callback for before the screen disappears.

#### will_rotate(orientation, duration)

Callback for before the screen rotates.

#### set_nav_bar_button(side, args = {})

Set a nav bar button.

```ruby
side # can be :left or :right
args # can include the following:
title: "Button Title"
image: img # UIImage
system_icon: icon # UIBarButtonSystemItem
button: my_button # UIBarButtonItem
```

#### supported_device_families

Returns either `:iphone` or `:ipad`.

#### title

Returns title of current screen.
    
#### title=(title)

Sets title of current screen. You can also set the title like this:

```ruby
class SomeScreen
  title "Some screen"

  def on_load
    # or this
    title = "Something else"
  end
end
```

#### add(view, attrs = {})

Adds the view to the screen after applying the attributes. Attributes are converted
to camel case if necessary.

(alias: `add_element`, `add_view`)

```ruby
  add UIInputView.alloc.initWithFrame(CGRectMake(10, 10, 300, 40)),
    background_color: UIColor.grayColor,
    accessibility_label: "My input view"
```
    


#### remove(view)

Removes the view from the superview.

(alias: `remove_element`, `remove_view`)

#### bounds

Accessor for self.view.bounds

#### frame

Accessor for self.view.frame

#### view

The main view for this screen.

#### ios_version

Returns the iOS version that is running on the device

#### app_delegate

Returns the AppDelegate

#### close(args = {})

Closes the current screen, passes args back to the previous screen's `on_return` method

#### open_root_screen(screen)

Closes all other open screens and opens `screen` as the root view controller.

#### open(screen, args = {})

Pushes the screen onto the navigation stack or opens in a modal

Argument options:

```ruby
nav_bar: true
hide_tab_bar: true
modal: true
close_all: true # closes all open screens and opens as root...same as open_root_screen
animated: true # currently only affects modals
in_tab: "Tab name" # if you're in a tab bar
in_master: true # if you're in a split view (ignored if not)
in_detail: true # if you're in a split view (ignored if not)
```

Any accessors in `screen` can also be set in this hash.

#### open_modal(screen, args = {})

Opens a modal screen. Same as `open HomeScreen, modal: true`

#### open_split_screen(master, detail)

*iPad apps only*
Opens a UISplitScreenViewController with the specified screens as the root view controller of the current app

#### open_tab_bar(*screens)

Opens a UITabBarController with the specified screens as the root view controller of the current app

#### open_tab(tab)

Opens the tab where the "string" title matches the passed in tab

#### should_autorotate

(iOS 6) return true/false if screen should rotate.
Defaults to true.

#### should_rotate(orientation)

(iOS 5) Return true/false for rotation to orientation. Tries to resolve this automatically
from your `UISupportedInterfaceOrientations` setting.

#### supported_orientation?(orientation)

Returns whether `UISupportedInterfaceOrientations` includes the given orientation.

#### supported_orientations

Returns the value for `UISupportedInterfaceOrientations`.

#### will_rotate(orientation, duration)

Fires before the device is rotated.

#### on_rotate

Fires after the device is rotated.
