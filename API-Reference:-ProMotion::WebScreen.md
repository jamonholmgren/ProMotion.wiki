## WebScreen

*Has all the methods of Screen*

### Example

#### Initializing

```ruby
open MyWebScreen.new nav_bar: true, external_links: false
```
#### Subclass

```ruby
class MyWebScreen < PM::WebScreen

  title "Title of Screen"

  def content
  	# You can return:
  	#  1. A reference to a file placed in your resources directory
  	#  2. An instance of NSURL
    "AboutView.html"
  end

  def load_started
    # Optional
    # Called when the request starts to load
  end

  def load_finished
    # Optional
    # Called when the request is finished
  end

  def load_failed(error)
    # Optional
    # "error" is an instance of NSError
  end

end
```

### Initialization Options

```ruby
external_links: false
```
**Default:** false  
**Behavior:** true causes all links clicked in the `WebScreen` to open in Safari (or Chrome).

```ruby
detector_types: [:phone, :link, :address, :event, :all]
```
**Default:** :none  
**Behavior:** An array of any of the above values to specify what sort of detectors you'd like the webview to auto-link for you. [You can read more about `UIDataDetector`s here](http://developer.apple.com/library/ios/#documentation/uikit/reference/UIKitDataTypesReference/Reference/reference.html).

### Opening External Links in Chrome

If you want your users to have links open in the Google Chrome iOS app, simply add this to your `Rakefile`:

```ruby
app.pods do
  pod 'OpenInChrome'
end
```
This will change the default behavior of your app to check and see if Chroms is installed and if so, open the link in Chrome. Otherwise, the links will open in Safari.

### Methods

`set_content(content)` - forces the `WebScreen` to load new content (where `content` is a string reference to a local file in the `resources` directory or an `NSURL`)

`html` - returns a string of the current HTML continated in the `WebScreen`

`can_go_back` - returns a `boolean` if the user can navigate backwards.

`can_go_forward` - returns a `boolean` if the user can navigate forwards.

`back` - navigates back one page.

`forward` - navigates forward one page.

`refresh` - refreshes the current URL. Alias: `reload`

`stop` - cancels the current URL request and stops loading the page.