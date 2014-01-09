### Contents

* [Usage](?#usage)
* [Methods](?#methods)
* [Class Methods](?#class-methods)
* [Accessors](?#accessors)

### Usage

Check out the [Styling Your Views](https://github.com/clearsightstudio/ProMotion/wiki/Guide%3A-Styling-Your-Views) guide.

### Methods

#### add(view, attrs = {})

Adds the view to the screen after applying the attributes. Attributes are converted
to camel case if necessary.

(alias: `add_element`, `add_view`)

```ruby
  add UIInputView.alloc.initWithFrame(CGRectMake(10, 10, 300, 40)), {
    background_color: UIColor.grayColor,
    accessibility_label: "My input view"
  }

  # or use a symbol which calls a method
  def my_input_style
    {
      background_color: UIColor.grayColor,
      accessibility_label: "My input view",
      frame: [[10, 10], [300, 40]],
    }
  end

  add UIInputView.new, :my_input_style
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

#### content_height(view)

Returns the height necessary to contain all of the subviews for `view`.

#### content_width(view) - `edge`

Returns the width necessary to contain all of the subviews for `view`.

### Class Methods

*None for this module*

### Accessors

*None for this module*