### Contents

* [Usage](?#usage)
* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)

### Usage

PM::Screen is the primary object in ProMotion and a subclass of UIViewController. It adds a lot of syntactic sugar and abstraction to make your life easier.

```ruby
class HomeScreen < PM::Screen
  title "Home"
  tab_bar_item icon: "home-screen-tab", title: "Home"

  def on_load
    set_nav_bar_button :right, title: "Next", action: :go_to_next
  end

  def will_present
  end

  def will_appear
    # We only want to create the views once
    @loaded_views ||= begin
      add UIView.new, {
        background_color: UIColor.grayColor,
        text_color: UIColor.whiteColor,
        frame: self.bounds
      }
      true
    end
  end

  def on_appear
  end

  def will_disappear
  end

  def on_disappear
  end

  def will_dismiss
  end

  def on_dismiss
  end

  # custom method, triggered by tapping right nav bar button
  def go_to_next
    open NextScreen
  end
end
```

---

### Methods

**NOTE:**

* *Tab bar related methods have been moved to the [`PM::Tabs` documentation](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Tabs).*
* *Split-screen related methods have been moved to the [`PM::SplitScreen` documentation](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::SplitScreen).*
* *Styling related methods have been moved to the [`PM::Styling` documentation](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Styling).*

#### modal?

Returns if the screen was opened in a modal window.

```ruby
m = ModalScreen.new
open_modal m
m.modal? # => true
```

#### nav_bar?

Returns if the screen is currently contained in a navigation controller. (was `has_nav_bar?`)

```ruby
open s = HomeScreen.new(nav_bar: true)
s.nav_bar? # => true
```

#### on_appear

Callback for when the screen has appeared.

```ruby
def on_appear
  # Load something?
end
```

#### will_present

Callback for before the screen is pushed onto the navigation controller.

This is a good place to set up your screen as it's (usually) only called once.
*It could be called more than once if you keep the instance after it's
closed and then open using that instance. To be safe, keep track of whether
it's been set up already or not.*

```ruby
def will_present
  @view_set_up ||= begin
    add SomeView.new, background_color: UIColor.whiteColor
    add SomeView.new, background_color: UIColor.redColor
    true # sets @view_set_up to true, ensuring it's not run again
  end
end
```

#### on_presented

Callback for when the screen is pushed onto the navigation controller. 

#### will_appear

Callback for before the screen appears.

#### will_disappear

Callback for before the screen disappears.

#### will_dismiss

Callback for before the screen is popped off the Navigation Controller. Remove Notification Center Observers and other such things here.

#### on_dismiss

Callback for after the screen is popped off the Navigation Controller.

#### will_rotate(orientation, duration)

Callback for before the screen rotates.

#### set_nav_bar_button(side, args = {})

Set a nav bar button. `args` can be `image:`, `title:`, `system_item:`, `button:`, `custom_view:`. (note: `system_icon` has been deprecated in favor of `system_item`)

You can also set arbitrary attributes in the hash and they'll be applied to the button.

```ruby
set_nav_bar_button :left, 
  title: "Button Title",
  image: UIImage.imageNamed("left-nav"),
  system_item: :reply,
  button: UIBarButtonItem.initWithTitle("My button", style: UIBarButtonItemStyleBordered, target: self, action: :tapped_button) # for custom button
```

`system_item` can be a `UIBarButtonSystemItem` or one of the following symbols:
```ruby
:done,:cancel,:edit,:save,:add,:flexible_space,:fixed_space,:compose,
:reply,:action,:organize,:bookmarks,:search,:refresh,:stop,:camera,
:trash,:play,:pause,:rewind,:fast_forward,:undo,:redo,:page_curl
```

`custom_view` can be any custom `UIView` subclass you initialize yourself

Another example with arbitrary attributes:

```ruby
set_nav_bar_button :right,
    system_item: :add,
    action: :add_item,
    accessibility_label: "add item",
    background_color: UIImage.imageNamed("some-image")
```

And finally, you can also set the `:back` nav bar image on a Screen and it will render a back arrow icon in the upper left part of the navigation. However, note that doing so will change the back button for all descendants of the screen you set the button on. This behavior is a little unintuitive. For example:

```ruby
class MyScreen < PM::Screen
  def on_init
    set_nav_bar_button :back, title: 'Cancel', style: :plain, action: :back
  end

  def go_to_next_screen
    open MyScreenChild
  end
end
```

The code above will add a "cancel" back button to `MyScreenChild` when it is opened as a descendant of `MyScreen`.

#### set_toolbar_items(buttons = [], animated = true)

Uses and array to set the `UINavigationController`'s toolbar items and show's the toolbar. Uses the same hash formatted parameters as `set_nav_bar_button`. When calling this method, the toolbar will automatically be shown (even if the screen was created without a toolbar). Use the `animated` parameter to specify if the toolbar showing should be animated or not.

```ruby
# Will arrange one button on the left and another on the right
set_toolbar_items([{
    title: "Button Title",
    action: :some_action
  },{
    system_item: :flexible_space
  },{
    title: "Another ButtonTitle",
    action: :some_other_action,
    target: some_other_object
  }])
```

You can also pass your own initialized `UIBarButtonItem` as part of the array (not within a hash object).


#### title

Returns title of current screen.

```ruby
class MyScreen < PM::Screen
  title "Mine"
  def on_load
    self.title # => "Mine"
  end
```
    
#### title=(title)

Sets title of current screen instance.

```ruby
class SomeScreen
  def on_load
    # This sets this instance's title
    title = "Something else"
  end
end
```

#### app_delegate

Returns the AppDelegate. Same as `UIApplication.sharedApplication.delegate`.

#### close(args = {})

Closes the current screen, passes `args` back to the previous screen's `on_return` method.

```ruby
class ChildScreen < PM::Screen
  def save_and_close
    save
    close saved: true
  end
end

class ParentScreen < PM::Screen
  def on_return(args={})
    if args[:saved]
      reload_data
    end
  end
end
```

If you want to close back to the root screen or any other screen in the navigation stack, use `to_screen:`:

```ruby
class ChildScreen < PM::Screen
  def close_to_root
    close to_screen: self.navigation_controller.viewControllers.first
    # or in version 1.0, this is equivalent...
    close to_screen: :root
  end
end
```

#### open_root_screen(screen)

Closes all other open screens and opens `screen` as the root view controller.

```ruby
def reset_this_app
  open_root_screen HomeScreen
end
```

#### open(screen, args = {})

Opens a screen in a variety of ways.

**Examples:**

```ruby
# In app delegate
open HomeScreen.new(nav_bar: true)

# In tab bar
open HomeScreen.new(nav_bar: true), hide_tab_bar: true

# From any other screen
open ModalScreen.new, modal: true, animated: true

# Note: animation only works in modals in version 1.0.x and earlier

# Opening a modal screen with transition or presentation styles
open_modal ModalScreen.new(nav_bar: true,
    transition_style: UIModalTransitionStyleFlipHorizontal,
    presentation_style: UIModalPresentationFormSheet)
# or
open ModalScreen.new(nav_bar: true, 
    transition_style: UIModalTransitionStyleFlipHorizontal,
    presentation_style: UIModalPresentationFormSheet), modal:true

# From any screen (same as `open_root_screen`)
open HomeScreen.new(nav_bar: true), close_all: true 

# Opening a screen in a different tab or split view
open DetailScreen.new, in_tab: "Tab name" # if you're in a tab bar
open MasterScreen, in_master: true # if you're in a split view (ignored if not)
open DetailScreen, in_detail: true # if you're in a split view (ignored if not)
```

Any writable attribute (accessor, setter methods etc.) in `screen` can also be set in the `new` hash argument.

```ruby
class ProfileScreen < PM::Screen
  attr_accessor :user
end

class HomeScreen < PM::Screen
  def profile_button_tapped
    open ProfileScreen.new(nav_bar: true, user: @current_user)
  end
end
```

#### open_modal(screen, args = {})

Opens a modal screen. Same as `open HomeScreen, modal: true`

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

#### supported_device_families

Returns either `:iphone` or `:ipad`.

---

### Class Methods

#### title(new_title)

Sets the default title for all of this screen's instances

```ruby
class MyScreen < PM::Screen
  title "Some screen"
  # ...
end
```

---

### Accessors

#### parent_screen

References the screen immediately before this one in a navigation controller *or* the presenting
screen for modals.

```ruby
def on_appear
  self.parent_screen # => PM::Screen instance
end
```

#### first_screen

Boolean representing if this is the first screen in a navigation controller stack.

```ruby
def on_appear
  self.first_screen # => true | false
end
```

#### modal

Boolean representing if the current screen was presented as a modal. Recommend that you
use `modal?` method instead.

```ruby
def on_appear
  self.modal # => true | false
end
```

#### view

The main view for this screen.

#### bounds

Alias for self.view.bounds

#### frame

Alias for self.view.frame