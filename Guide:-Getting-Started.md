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

* Functioning RubyMotion 2.3+
* Xcode with command line tools installed
* Bundler

```bash
rm -rf ~/Library/RubyMotion/template/promotion-template/
motion create --template=git@github.com:jamonholmgren/promotion-template.git myapp
cd myapp
bundle
rake
```

You should have a functioning ProMotion app!

**Note:** The template adds an RVM-compatible ruby and gemset directive to your Gemfile, with ruby 2.0.0 and the name of the app, respectively. If you don't want to use those, just remove those lines.

**Note 2:** If you've already used the template and want the latest changes to it, we recommend running this first (RubyMotion [doesn't appear to pull updates from the repo](https://github.com/HipByte/RubyMotion/pull/128), despite what it claims when you run it):

```terminal
rm -rf ~/Library/RubyMotion/template/promotion-template/
```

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
 gem "ProMotion", "~> 1.0.3" 
```

Run `bundle install` in Terminal to install ProMotion.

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
      backgroundColor: UIColor.whiteColor
    }
  end
end
```


Run `rake`. You should now see the simulator open with your home screen and a navigation bar like the image below. Congrats!

![ProMotion Home Screen](http://clearsightstudio.github.com/ProMotion/img/ProMotion/home-screen.png)

### Next steps

Next, [learn how to style your screens](https://github.com/clearsightstudio/ProMotion/wiki/Guide%3A-Styling-Your-Views).