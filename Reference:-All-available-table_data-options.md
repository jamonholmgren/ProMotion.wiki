<strong>Customizing:</strong> if you're getting crazy deep into styling your table cells,
you really should be subclassing them and specifying that new class in <code>:cell_class</code>. But, if you *really* want to know what ProMotion can do, here's an example format using nearly all available options:

```ruby
def table_data
  [{
    title: "Group Title",
    title_view: MyCustomSection, # NOTE: edge feature
    title_view_height: 50,       # NOTE: edge feature
    cells: [{
      # Title
      title: "Full featured cell",
      subtitle: "This is my subtitle",

      # Search: you can specify additional search terms
      search_text: "Will match title and these words too!",

      # Tap action, passed arguments
      action: :tapped_cell_1,
      arguments: { data: [ "lots", "of", "data" ] },

      # The UITableViewCell
      cell_style: UITableViewCellStyleSubtitle,
      cell_identifier: "Cell",
      cell_class: PM::TableViewCell,

      # View attributes. You can pass any attributes you want in here and they'll
      # be applied with `set_attributes`.
      height: 50, # manually changes the cell's height
      masks_to_bounds: true,
      background_color: UIColor.whiteColor, # Creates a UIView for the backgroundView
      selection_style: UITableViewCellSelectionStyleGray,

      # Accessory views (new in 1.0)
      accessory: {
        view: :switch, # UIView or :switch
        value: true, # whether it's "checked" or not
        action: :accessory_switched,
        arguments: { some_arg: true } # :value is passed in if a hash
      },

      # Swipe-to-delete
      editing_style: :delete, # (can be :delete, :insert, or :none)

      # Selection
      keep_selection: true, # specifies whether the cell automatically deselects after touch or not

      # Images
      image: { image: UIImage.imageNamed("something"), radius: 15 }, # radius is optional
      # You can also specify an image with just a UIImage or a String
      # image: UIImage.imageNamed("something"),
      # image: "something",
      remote_image: {  # remote image, requires SDWebImage CocoaPod
        url: "http://placekitten.com/200/300",
        placeholder: "some-local-image", # NOTE: this is required!
        size: 50,
        radius: 15,
        content_mode: :scale_aspect_fill # NOTE: edge feature
      },
 
      # Additional subviews
      subviews: [ @some_view, @some_other_view ] # arbitrary views added to the cell
    }]
  }]
end
```