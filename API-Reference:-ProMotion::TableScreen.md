## TableScreen

*Has all the methods of Screen*

#### searchable(placeholder: "placeholder text")
    
Class method to make the current table searchable.

```ruby
class MyTableScreen < PM::TableScreen
  searchable placeholder: "Search This Table"
end
```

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

#### table_data
      
Method that is called to get the table's cell data and build the table.
Example format using nearly all available options.

<strong>Customizing:</strong> if you're getting crazy deep into styling your table cells,
you really should be subclassing them and specifying that new class in <code>:cell_class</code>.

<strong>Performance note:</strong> It's best to build this array in a different method
and store it in something like <code>@table_data</code>. Then your <code>table_data</code>
method just returns that.

<strong>Cell identifiers:</strong> If you have different "types" of cells, provide a common `cell_identifier:`
in a type so they retain their properties as the user scrolls.

<img src="http://clearsightstudio.github.com/ProMotion/img/ProMotion/full-featured-table-screen.png" />

```ruby
def table_data
  [{
    title: "Table cell group 1",
    cells: [{
      title: "Simple cell",
      action: :this_cell_tapped,
      arguments: { id: 4 }
    }, {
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

      # Accessory views
      accessory: :switch, # currently only :switch is supported
      accessory_view: @some_accessory_view,
      accessory_checked: true, # whether it's "checked" or not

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
  }, {
    title: "Table cell group 2",
    cells: [{
      title: "Log out",
      action: :log_out
    }]
  }]
end
```

##### Accessory Views

`TableScreen` supports the `:switch` accessory and custom accessory views.

Using Switches:

```ruby
{
  title: "Switch With Action",
  accessory: {
    view: :switch,
    action: :foo
  }
}, {
  title: "Switch With Action And Parameters",
  accessory: {
   view: :switch,
   action: :foo,
   arguments: { bar: 12 }
 }
}, {
  title: "Switch With Cell Tap, Switch Action And Parameters",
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
	  title: "My Cell with custom button"", 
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
            arguments: item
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
But you'll more likely want to do something like this:
```ruby
def table_data_index
  # Returns an array of the first letter of the title of each section.
  table_data.collect{|section| section[:title][0] }
end
```

## Deleting table cells

### Just get it gone:

You can immediately delete a cell by doing this:

```ruby
def delete_cell_at(section, row)
  @data[section][:cells].delete_at row
  update_table_data
end
```

### Deleting a cell with a pretty animation

Call `delete_row(indexpath, animation=nil)`. The cell will be deleted in an animated way and the internal table_data object is updated for the next time you call `update_table_data`

```ruby
def delete_cell_at(section, row)
  # the 2nd argument is optional. Defaults to UITableViewRowAnimationAutomatic
  # Animation options take a UITableViewRowAnimation:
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

  delete_row(NSIndexPath.indexPathForRow(row, inSection:section), UITableViewRowAnimationFade)
end
```

## Gotchas

#### Cell Reuse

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