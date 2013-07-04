## ProMotion::Screen

PM::Screen is the main object in ProMotion and a subclass of UIViewController. It adds a lot of syntactic sugar and abstraction to make your life easier.

#### modal?

Returns if the screen was opened in a modal window. (was `is_modal?`)

```ruby
m = ModalScreen.new
open_modal m
m.modal? # => true
```

#### nav_bar?

Returns if the screen is contained in a navigation controller. (was `has_nav_bar?`)

```ruby
open s = HomeScreen.new(nav_bar: true)
s.nav_bar? # => true
```

#### set_tab_bar_item(args)

Creates the tab that is shown in a tab bar item.
Arguments: <code>{ icon: "imagename", system_icon: UITabBarSystemItemContacts, title: "tabtitle" }</code>

```ruby
def on_load
  set_tab_bar_item icon: "custom_icon_5", title: "Custom"
end
```

System icons available:
```
typedef enum {
   UITabBarSystemItemMore,
   UITabBarSystemItemFavorites,
   UITabBarSystemItemFeatured,
   UITabBarSystemItemTopRated,
   UITabBarSystemItemRecents,
   UITabBarSystemItemContacts,
   UITabBarSystemItemHistory,
   UITabBarSystemItemBookmarks,
   UITabBarSystemItemSearch,
   UITabBarSystemItemDownloads,
   UITabBarSystemItemMostRecent,
   UITabBarSystemItemMostViewed,
} UITabBarSystemItem;
```

#### on_appear

Callback for when the screen appears.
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

Set a nav bar button. `args` can be `image:`, `title:`, `system_icon:`, `button:`.

```ruby
set_nav_bar_button :left, 
  title: "Button Title",
  image: UIImage.imageNamed("left-nav"),
  system_icon: UIBarButtonSystemItemReply,
  button: UIBarButtonItem.initWithTitle("My button", style: UIBarButtonItemStyleBordered, target: self, action: :tapped_button) # for custom button
```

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

Sets title of current screen. You can also set the default title like this:

```ruby
class SomeScreen
  # This sets the default title
  title "Some screen"

  def on_load
    # This sets this instance's title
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

# From any other screen (animated only applies to modals currently)
open ModalScreen.new, modal: true, animated: true

# Opening a modal screen with transition or presentation styles
open_modal ModalScreen.new(nav_bar: true), 
    transition_style: UIModalTransitionStyleFlipHorizontal,
    presentation_style: UIModalPresentationFormSheet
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

Any accessors in `screen` can also be set in the `new` hash argument.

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

#### open_split_screen(master, detail)

*iPad apps only*
Opens a UISplitScreenViewController with the specified screens as the root view controller of the current app

```ruby
def on_load(app, options)
  open_split_screen MasterScreen, DetailScreen, 
    icon: "split-icon", title: "Split Screen Title" # optional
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

#### open_tab(tab)

Opens the tab where the "string" title matches the passed in `tab` string. You can also
provide a number (starting at 0) and the tab with that index will be opened.

```ruby
open_tab "About"

open_tab 3 # fourth tab is opened
```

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