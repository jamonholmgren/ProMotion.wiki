This is a reverse-chronological changelog for ProMotion, starting at 1.0.x. For pre-1.0.x releases, please view the respective READMEs.

## [Version 1.1.0](https://github.com/clearsightstudio/ProMotion/releases/tag/v1.1.0)

* Added a [ProMotion executable](https://github.com/clearsightstudio/ProMotion/wiki/Command-Line-Tool) called `promotion`. You can type `promotion new <myapp>` and it will create a ProMotion-specific app. We will be adding more functionality in the future.
* Can now pass a symbol to `add`, `add_to`, and `set_attributes` to call a method with that name to get styles.
* Added `button_title:` to `open_split_screen` to [customize the auto-generated button title](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::SplitScreen#open_split_screenmaster-detail-args--)
* Updates to [set_tab_bar_button](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Tabs#set_tab_bar_itemargs)
* Added to PM::Delegate [`on_open_url(args = {})`](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Delegate#on_open_urlargs--) where `args` contains `:url`, `:source_app`, and `:annotation`
* Added to PM::Delegate [`tint_color`](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Delegate#tint_color) to customize the application-wide tint color
* Added to [PM::MapScreen annotations](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::MapScreen) the ability to set an image
* Removed legacy `navigation_controller` references which were causing confusion.
* Allowed setting a `custom_view` for `bar_button_item`s.
* Added `will_begin_search` and `will_end_search` callbacks to PM::TableScreen.
* Added `title_view` and `title_view_height` to sections in PM::TableScreen.
* Updated screenshots for iOS 7
* Refactored code and lots of new passing tests

## [Version 1.0.3](https://github.com/clearsightstudio/ProMotion/releases/tag/v1.0.3)

* Fixed badge number issue with `set_tab_bar_badge` method
* Added NSAttributedString capability to table view cells
* Added `search_string` and `original_search_string` accessors to searchable table screens
* Fixed an issue with opening links in Chrome with WebScreens
* Fixed an issue with the timing of setting up table views
* Added MIT license to gemspec

## [Version 1.0.2](https://github.com/clearsightstudio/ProMotion/releases/tag/v1.0.3)

This version doesn't have a GitHub release (I forgot).

1. Fixed table screen bugs

## [Version 1.0.1](https://github.com/clearsightstudio/ProMotion/releases/tag/v1.0.1)

* Fixes `on_load` not firing for TableScreen
* Fixes GroupedScreen crash

Thanks to @AndrewGertig for these fixes.

## [Version 1.0.0](https://github.com/clearsightstudio/ProMotion/releases/tag/v1.0.0)

* **New Screen** [`PM::MapScreen`](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::MapScreen)
* **New Screen** [`PM::WebScreen`](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::WebScreen)
* Added [`indexable`](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::TableScreen#indexable) as a `PM::TableScreen` feature
* Added `PM::SplitViewController` and the ability to open a screen `in_detail:` or `in_master:`. [More info here.](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Screen#openscreen-args--)
* Added `PM::TabBarController` and `PM::Tabs` and refactored the `open_tab_bar` code
* **IMPORTANT:** Changed `on_load` to fire more consistently. You are now encouraged to put your view setup code in here rather than `will_appear`.
* Many methods that used to require long UIKit constants now take short :symbols. Check documentation.
* Simpler `PM::Delegate` code, added `will_load(app, options)` and others. [See the documentation.](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Delegate)
* [Added a few keys and improvements](https://github.com/clearsightstudio/ProMotion/wiki/Reference%3A-All-available-table_data-options) to table_data
* Removed `PM::SectionedTableScreen` (`PM::TableScreen` is already a sectioned table)
* Removed any last UIKit monkeypatching. Everything is a subclass now. ProMotion is probably the least invasive RubyMotion gem in common use.
* Push Notification updates
* Renamed `PM::ViewHelper` to `PM::Styling` and [added some common helpers](https://github.com/clearsightstudio/ProMotion/wiki/API-Reference:-ProMotion::Screen#hex_colorstr)
* Added `will_present`, `on_present`, `will_dismiss`, `on_dismiss` to screens
* Major internal refactors everywhere
* Lots of new unit & functional tests
* Removed deprecations, cleaned up a lot of code
* Huge improvements to the [wiki](https://github.com/clearsightstudio/ProMotion/wiki)






