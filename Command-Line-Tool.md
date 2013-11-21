### NOTE: This is an `edge` feature and its API may change.

ProMotion comes bundled with an executable called `promotion`. We'll be extending it to include generators and other helpful utilities.

#### promotion new `appname`

Creates a new ProMotion app in a new `appname` folder.

```shell
$ gem install ProMotion
Successfully installed ProMotion
1 gem installed

$ promotion new mytestapp
Creating new ProMotion iOS app mytestapp
From github.com:jamonholmgren/promotion-template
 * branch            master     -> FETCH_HEAD
    Create mytestapp
    Create mytestapp/.gitignore
    Create mytestapp/app/app_delegate.rb
    Create mytestapp/app/models/state.rb
    Create mytestapp/app/screens/help_screen.rb
    Create mytestapp/app/screens/home_screen.rb
    Create mytestapp/app/screens/states_screen.rb
    Create mytestapp/app/styles/home_styles.rb
    Create mytestapp/app/views/.gitkeep
    Create mytestapp/Gemfile
    Create mytestapp/Rakefile
    Create mytestapp/resources/Default-568h@2x.png
    Create mytestapp/spec/main_spec.rb
```
