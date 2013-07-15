### Contents

* [Usage](?#usage)
* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)

### Usage

*Coming soon*

### Methods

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

#### hex_color(str)

Creates a UIColor from a hex string. The # is optional.

```ruby
hex_color("#75D155") # => UIColor instance
```

#### rgb_color(r, g, b)

Creates a UIColor from red, green, and blue levels.

#### rgba_color(r, g, b, a)

Creates a UIColor with alpha setting from red, green, blue, and alpha levels.

### Class Methods

*None for this module*

### Accessors

*None for this module*