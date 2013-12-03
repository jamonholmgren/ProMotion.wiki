ProMotion is designed to be as intuitive and Ruby-like as possible. For example, here is a
typical app folder structure:

```shell
app/
  models/
    event.rb
  screens/
    events/
      events_screen.rb
      show_event_screen.rb
      edit_event_screen.rb
    home_screen.rb
    settings_screen.rb
  styles/
    some_stylesheet.rb
  views/
    buttons/
      save_event_button.rb
  app_delegate.rb
```

## Quick Setup (recommended)

Requirements:

* Licensed [RubyMotion](http://rubymotion.com) (2.16+ recommended)
* Xcode with command line tools installed
* Bundler (`gem install bundler`)

```bash
gem install ProMotion
promotion new myapp
cd myapp
bundle
rake
```

You should have a functioning ProMotion app!

## Manual Setup

Create a new RubyMotion project.

`motion create myapp`

Open it in your favorite editor, then go into your Rakefile and modify the top to look like the following:

```ruby
# -*- coding: utf-8 -*-
$:.unshift("/Library/RubyMotion/lib")
require 'motion/project/template/ios'
require 'bundler'
Bundler.require
```


Create a Gemfile and add the following lines:

```ruby
source 'https://rubygems.org'
gem "ProMotion", "~> 1.1.0" 
```

Run `bundle` in Terminal to install ProMotion.

Go into your app/app_delegate.rb file and replace *everything* with the following:

```ruby
class AppDelegate < PM::Delegate
  def on_load(app, options)
    open HomeScreen.new(nav_bar: true)
  end
end
```

Create a folder in `/app` named `screens`. Create a file in that folder named `home_screen.rb`.

Now drop in this code in that file:

```ruby
class HomeScreen < PM::Screen
  title "Home"

  def will_appear
    set_attributes self.view, {
      background_color: hex_color("#FFFFFF")
    }
  end
end
```

Run `rake`. You should now see the simulator open with your home screen and a navigation bar. Congrats!

### Next steps

Next, [learn how to style your screens](https://github.com/clearsightstudio/ProMotion/wiki/Guide%3A-Styling-Your-Views).