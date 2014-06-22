ProMotion 2.0 is mostly backwards-compatible to ProMotion 1.2, but there are a few things to look for in your app when you upgrade. Follow this guide and you shouldn't have any issues.

First, update your Gemfile:

```ruby
gem "ProMotion", "~> 2.0"
```

You may have to specify `"~> 2.0.0.rc1"` if you're an early adopter and if ProMotion 2.0.0 isn't out yet.

### PM::MapScreen and PM::PushNotification

If you're using a MapScreen or push notifications in your app, add either or both of these gems to your Gemfile right after ProMotion:

```ruby
gem "ProMotion-map"
gem "ProMotion-push"
```

If you were using PM::FormotionScreen, you can try using the ProMotion-formotion gem. Some people have had trouble with this third party gem, so if you have difficulty, feel free to open an issue there (I watch that repo).

### PM::Screen: Check to make sure your `title`s are only strings

* `title` now only accepts a string. If you want to set an image or view, use `title_image` and `title_view`.

```ruby
class MyScreen < PM::Screen
  title UILabel.new # don't do this
  title UIImage.imageNamed("my-title") # don't do this
  title "String" # good
  title_view UILabel.new # good
  title_image UIImage.imageNamed("my-title") # good
end
```

### Look for `on_create` and change to `on_init`

* Don't use `on_create` anymore. `on_init` is called about the same time that `on_create` used to be.
* Remove any calls to `super` in the new `on_init`.

```ruby
class MyScreen < PM::Screen
  # bad
  def on_create
    # other stuff
    super
  end

  # good
  def on_init
    # other stuff
  end
end
```






