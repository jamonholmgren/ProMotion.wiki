Sometimes you want to inherit from a different UIViewController other than that provided by ProMotion.
**RubyMotion doesn't currently allow us to override built-in methods when including them as a module.**
And we really need to override `viewDidLoad` and others.

### Formotion

**Deprecation warning: FormotionScreen will be removed in 2.0. It's been extracted back to the original source, https://github.com/rheoli/ProMotion-formotion.**

If you're including [Formotion](https://github.com/clayallsopp/formotion), just use the built-in
`PM::FormotionScreen` and provide a `table_data` method or a `form:` object on instantiation.

```ruby
class MyFormScreen < PM::FormotionScreen
  title "My Form"
  
  def table_data
    {
      sections: [{
        title: "Register",
        rows: [{
          title: "Email",
          key: :email,
          placeholder: "me@mail.com",
          type: :email,
          auto_correction: :no,
          auto_capitalization: :none
        }, {
          title: "Password",
          key: :password,
          placeholder: "required",
          type: :string,
          secure: true
        }]
      }]
    }
  end
end

# elsewhere...

  open MyFormScreen.new(nav_bar: true)
```

You can also instantiate the form screen with the form hash like Formotion is usually used:

```ruby
  open MyFormScreen.new nav_bar: true, form: {
      sections: [{
        title: "Register",
        rows: [{
          title: "Email",
          key: :email,
          placeholder: "me@mail.com",
          type: :email,
          auto_correction: :no,
          auto_capitalization: :none
        }, {
          title: "Password",
          key: :password,
          placeholder: "required",
          type: :string,
          secure: true
        }]
      }]
    }
```

To handle submittals, `PM::FormotionScreen` will call `on_submit(form)` in your screen.

```ruby
class MyFormScreen < PM::FormotionScreen
  title "My Form Screen"

  def table_data
    # ... formotion hash
  end

  def on_load
    self.form.on_submit do |form|
      # form.render
    end
  end
end
```

### Custom UIViewController

Due to a RubyMotion limitation, we can't override built-in methods with a module. Here are the main methods you'll want to override. You should be able to just copy & paste most of the code below (customize the `self.new` method).

```ruby
  class EventsScreen < JHAwesomeViewController
    def self.new(args = {})
      s = self.alloc.initWithAwesomeName("Jamon Holmgren")
      s.on_create(args) if s.respond_to?(:on_create)
      s
    end

    def loadView
      super
      self.send(:on_load) if self.respond_to?(:on_load)
    end

    def viewDidLoad
      super
      self.view_did_load if self.respond_to?(:view_did_load)
    end

    def viewWillAppear(animated)
      super
      self.view_will_appear(animated) if self.respond_to?("view_will_appear:")
    end

    def viewDidAppear(animated)
      super
      self.view_did_appear(animated) if self.respond_to?("view_did_appear:")
    end

    def viewWillDisappear(animated)
      self.view_will_disappear(animated) if self.respond_to?("view_will_disappear:")
      super
    end

    def viewDidDisappear(animated)
      if self.respond_to?("view_did_disappear:")
        self.view_did_disappear(animated)
      end
      super
    end

    def shouldAutorotateToInterfaceOrientation(orientation)
      self.should_rotate(orientation)
    end

    def shouldAutorotate
      self.should_autorotate
    end

    def willRotateToInterfaceOrientation(orientation, duration:duration)
      self.will_rotate(orientation, duration)
    end

    def didRotateFromInterfaceOrientation(orientation)
      self.on_rotate
    end
  end
```