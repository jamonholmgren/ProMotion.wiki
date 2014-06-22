### Contents

* [Usage](?#usage)
* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)

### Usage

```ruby
class AppDelegate < PM::Delegate
  def on_load(app, options)
    open_split_screen MenuScreen.new(nav_bar: true), DetailScreen.new
  end
end
```

### Methods

#### open_split_screen(master, detail, args = {})

*iPad apps only*
Opens a UISplitScreenViewController with the specified screens as the root view controller of the current app

```ruby
def on_load(app, options)
  open_split_screen MasterScreen, DetailScreen, {
    icon: "split-icon",
    title: "Split Screen Title",
    button_title: "Some other title"
  }
end
```

### Class Methods

*None for this module*

### Accessors

#### split_screen

References the containing split screen, if any.

```ruby
open_split_screen LeftScreen, RightScreen

# ...

class LeftScreen < PM::Screen
  def on_appear
    self.split_screen # => PM::SplitViewController instance
    self.split_screen.master_screen # => LeftScreen
    self.split_screen.detail_screen # => RightScreen
  end
end
```