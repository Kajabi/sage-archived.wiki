### Including the Gem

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

# Usage
Mount Sage routes into your routes file:
`mount Sage::Engine => "/sage"`

Import Sage styles in app/assets/stylesheets/application.scss:
`@import "sage";`

# Creating elements, components, modules
See [Generating new items](https://github.com/Kajabi/sage/wiki/Generating-new-items)
