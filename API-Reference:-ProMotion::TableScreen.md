## TableScreen

ProMotion::TableScreen allows you to easily create lists or "tables" as iOS calls them. It's a subclass of [UITableViewController](http://developer.apple.com/library/ios/#documentation/uikit/reference/UITableViewController_Class/Reference/Reference.html) and has all the goodness of [PM::Screen](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Screen) with some additional magic to make the tables work.

![screen shot 2013-06-25 at 10 14 58 pm](https://f.cloud.github.com/assets/1479215/707518/5ea9291a-de1f-11e2-8186-4c4a02dc04a0.png)

You can use the normal `PM::TableScreen` or `PM::GroupedTableScreen` for the grouped look:

![grouped table screen](https://f.cloud.github.com/assets/1479215/707499/63916eb6-de1e-11e2-90e4-e632202c5da7.png)

#### table_data
      
Method that is called to get the table's cell data and build the table.

It consists of an array of cell groups, each of which contain an array of cells.

```ruby
def table_data
  [{
    title: "Northwest States",
    cells: [
      { title: "Oregon", action: :visit_state, arguments: { state: @oregon },
      { title: "Washington", action: :visit_state, arguments: { state: @washington }
    ]
  }]
end
```

You'll often be iterating through a group of objects. You can use `map` to easily build your table:

```ruby
def table_data
  [{
    title: "States",
    cells:
      State.all.map do |state|
        {
          title: state.name,
          action: :visit_state,
          arguments: { state: state }
        }
      end
  }]
end

def visit_state(args={})
  PM.logger.info args[:state] # => instance of State
end
```

<img src="http://clearsightstudio.github.com/ProMotion/img/ProMotion/full-featured-table-screen.png" />

<strong>Customizing:</strong> if you're getting crazy deep into styling your table cells,
you really should be subclassing them and specifying that new class in <code>:cell_class</code>. But, if you *really* want to know what ProMotion can do, here's an example format using nearly all available options:

```ruby
def table_data
  [{
    title: "Group Title",
    cells: [{
      # Title
      title: "Full featured cell",
      subtitle: "This is my subtitle",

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

      # Images
      image: { image: UIImage.imageNamed("something"), radius: 15 }, # radius is optional
      # You can also specify an image with just a UIImage or a String
      # image: UIImage.imageNamed("something"),
      # image: "something",
      remote_image: {  # remote image, requires SDWebImage CocoaPod
        url: "http://placekitten.com/200/300", placeholder: "some-local-image",
        size: 50, radius: 15
      },
 
      # Additional subviews
      subviews: [ @some_view, @some_other_view ] # arbitrary views added to the cell
    }]
  }]
end
```

#### searchable(placeholder: "placeholder text")
    
Class method to make the current table searchable.

```ruby
class MyTableScreen < PM::TableScreen
  searchable placeholder: "Search This Table"
end
```

![Searchable Image](https://f.cloud.github.com/assets/1479215/707490/ba750216-de1d-11e2-9594-0880b12f8ffe.png)

You can prevent any table cell from being included in search results by setting the cell attribute `searchable` to `false` like this:

```ruby
[{
  title: "This cell will appear in the search",
},{
  title: "This cell will not",
  searchable: false
}]
```

You can supply additional textual data that you want to be searchable but not display anywhere on the cell by setting the cell attribute `search_text` to a `String`. Cells with `search_text` will display in search results if the search term matches either the `title` *or* the `search_text` attributes.

```ruby
[{
  title: "Searchable via Title"
},{
  title: "Searchable via Title",
  search_text: "and will match these words too!"
}]
```

If you need to know if the current table screen is being searched, `searching?` will return `true` if the user has entered into the search bar (even if there is no search results yet)

#### refreshable(options = {})

Class method to make the current table have pull-to-refresh. All parameters are optional.
If you do not specify a callback, it will assume you've implemented an <code>on_refresh</code>
method in your tableview. 

<img src="https://f.cloud.github.com/assets/139261/472574/af268e52-b735-11e2-8b9b-a9245b421715.gif" />

```ruby
class MyTableScreen < PM::TableScreen
  
  refreshable callback: :on_refresh,
    pull_message: "Pull to refresh",
    refreshing: "Refreshing data…",
    updated_format: "Last updated at %s",
    updated_time_format: "%l:%M %p"
    
  def on_refresh
    MyItems.pull_from_server do |items|
      @my_items = items
      end_refreshing
      update_table_data
    end
  end
  
end
```

#### Accessory Views

`TableScreen` supports the `:switch` accessory and custom accessory views.

![Switch](https://f.cloud.github.com/assets/1479215/707499/63916eb6-de1e-11e2-90e4-e632202c5da7.png)

Using Switches:

```ruby
{
  title: "Switch With Action",
  accessory: {
    view: :switch,
    action: :foo
  }
}, {
  title: "Switch with Action and Parameters",
  accessory: {
   view: :switch,
   action: :foo,
   arguments: { bar: 12 }
 }
}, {
  title: "Switch with Cell Tap, Switch Action and Parameters",
  accessory: {
    view: :switch,
    action: :foo,
    arguments: { bar: 3 },
  },
  action: :fizz,
  arguments: { buzz: 10 }
}
```

Using a custom `accessory`:

```ruby
button = UIButton.buttonWithType(UIButtonTypeRoundedRect).tap{|b| b.titleLabel.text = "ACC" }
# …
[{
  title: "", 
  cells: [
    { 
	  title: "My Cell with custom button", 
	  accessory: button
	}
  ]
}]
# OR
[{
  title: "", 
  cells: [
	{ 
	  title: "My Cell with custom button", 
	  accessory: {
	    view: button
	  }
	}
  ]
}]
```

#### update_table_data

Causes the table data to be refreshed, such as when a remote data source has
been downloaded and processed.

```ruby
class MyTableScreen < PM::TableScreen

  def on_load
    MyItem.pull_from_server do |items|
      @table_data = [{
        cells: items.map do |item|
          {
            title: item.name,
            action: :tapped_item,
            arguments: { item: item }
          }
        end
      }]
      
      update_table_data
    end
  end
  
  def table_data
    @table_data ||= []
  end
  
  def tapped_item(item)
    open ItemDetailScreen.new(item: item)
  end

end
```

#### table_data_index

This method allows you to create a "jumplist", the index on the right side of the table

```ruby
def table_data_index
  # Ruby magic to make an alphabetical array of letters.
  # Try this in Objective-C and tell me you want to go back.
 return ("A".."Z").to_a
end
```

Or just grab the first letter of the title of each section:

```ruby
def table_data_index
  # Returns an array of the first letter of the title of each section.
  table_data.collect{|section| section[:title][0] }
end
```

#### on_cell_deleted(cell)

If you specify `editing_style :delete` in your cell, you can swipe to reveal a delete button on that cell. When you tap the button, the cell will be removed in an animated fashion and the cell will be removed from its respective `table_data` section.

If you need a callback for every cell that's deleted, you can implement the `on_cell_deleted(cell)` method, where `cell` is the attributes form the original cell data object. Returning `false` will cancel the delete
action. Anything else will allow it to proceed.

Example:

```ruby
def on_cell_deleted(cell)
  if cell[:arguments][:some_value] == "something"
    App.alert "Sorry, can't delete that row." # assuming BubbleWrap here
    false
  else
    RemoteObject.find(cell[:arguments][:id]).delete_remotely
    true # return anything *but* false to allow deletion in the UI
  end
end
```

#### delete_row(indexpath, animation=nil)

You can call `delete_row(indexpath, animation)` to delete. Both the UI and the internal
data hash are updated when you do this.

```ruby
def my_delete_method(section, row)
  # the 2nd argument is optional. Defaults to UITableViewRowAnimationAutomatic
  delete_row(NSIndexPath.indexPathForRow(row, inSection:section), UITableViewRowAnimationFade)
end
```

```ruby
  # UITableViewRowAnimation options:
  # typedef enum {
  #    UITableViewRowAnimationFade,
  #    UITableViewRowAnimationRight,
  #    UITableViewRowAnimationLeft,
  #    UITableViewRowAnimationTop,
  #    UITableViewRowAnimationBottom,
  #    UITableViewRowAnimationNone,
  #    UITableViewRowAnimationMiddle,
  #    UITableViewRowAnimationAutomatic = 100
  # } UITableViewRowAnimation;
```

## Gotchas, Hints, Tips

#### Cell Reuse

**NOTE: In version 1.0, cells automatically get a customized cell identifier based on their attributes, eliminating most of the cell reuse issues. This section applies to PM < 1.0**

Since ProMotion uses the Objective-C UITableViewCell creation paradigm where cell identifiers are initialized and the cells are re-used, you may have trouble in large tableviews with unwanted cell reuse. For instance, you may set the `image` property on one cell and as you scroll, that image cell gets reused on a cell that doesn't have the `image` property set. Setting `image: nil` on the cells that aren't supposed to have images may not always work.

To get around this, as you're generating different types of cells, make sure to specify a `cell_identifier` for your cell types like this:

```ruby
  def table_data
    s = []

    s << introduction_section
    s << judging_tools_section
    s << bibliography_section
  end

  def judging_tools_section
    {
      title: "Judging Tools",
      cells:
      [{
        title: "Flavor Wheel",
        cell_identifier: "ImageCell",
        image: { image: UIImage.imageNamed("flavor_wheel_thumb.png") },
      }]
    }
  end

  def introduction_section
    {
      title: nil,
      cells:
      [{
        title: "Introduction",
        cell_identifier: "ImageCell",
        image: { image: UIImage.imageNamed("ba_logo_thumb.png") },
      }]
    }
  end

  def bibliography_section
    {
      title: "Extras",
      cells:
      [{
        title: "Bibliography",
        cell_identifier: "NonImageCell",
      }]
    }
  end
```

Specifying the `cell_identifier` will make sure that a cell only reuses the memory of that same kind of cell when scrolling.