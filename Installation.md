### Including Gem

Add this line to your application's Gemfile:
```
gem 'sage', git: 'https://github.com/Kajabi/sage.git'
```

And then execute:
```
$ bundle
```
Or install it yourself:
```
$ gem install sage_design_system
```

### Update Routes
Mount Sage routes into your routes file:
```
mount Sage::Engine => "/sage"
```
### Include Styles
Import Sage styles in app/assets/stylesheets/application.scss:
```
@import "sage";
```
