`ProMotion::Tabs` is a module that is automatically included in `PM::Delegate` and `PM::Screen`. It includes methods and functionality dealing with `UITabBarController` and `UITabBarItem`.

* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)


### Methods

#### set_tab_bar_item(args)

Creates the tab that is shown in a tab bar item.
Arguments: <code>{ icon: "imagename", system_icon: UITabBarSystemItemContacts, title: "tabtitle" }</code>

It's recommended to use this method in your `on_init` method OR set it using the
class method `tab_bar_item` (below).

```ruby
def will_appear
  set_tab_bar_item icon: "custom_icon_5", title: "Custom"
  set_tab_bar_item system_icon: :more 
  # :more, :favorites, :featured, :top_rated, :recents, :contacts,
  # :history, :bookmarks, :search, :downloads, :most_recent, :most_viewed
end
```

### Class Methods

#### tab_bar_item(args={})

Class method that sets the screen's default tab bar item.

```ruby
class TabScreen < PM::Screen
  title "Tab"
  tab_bar_item title: "Tab Item", icon: "list"
end
```