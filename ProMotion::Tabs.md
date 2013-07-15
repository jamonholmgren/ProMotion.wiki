`ProMotion::Tabs` is a module that is automatically included in `PM::Delegate` and `PM::Screen`. It includes methods and functionality dealing with `UITabBarController` and `UITabBarItem`.

### Methods

### Class Methods

#### tab_bar_item(args={})

Class method that sets the screen's default tab bar item.

```ruby
class TabScreen < PM::Screen
  title "Tab"
  tab_bar_item title: "Tab Item", icon: "list"
end
```