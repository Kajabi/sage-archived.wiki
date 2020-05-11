### Use Your Local Sage Gem In Kajabi-Products

This is a non-destructive way to use your currently checked out local Sage branch within your local Kajabi-Products app. It avoids updating Kajabi-Products' gemfile directly which can create extra commits and noisy merge conflicts within `gemfile.lock`.

### How It Works

The function sets a global Bundler config that will use your local Sage gem in place of the current release of the Sage gem (https://github.com/Kajabi/sage).

**These settings are global and will apply anywhere `bundle` is run. [Remove the configuration](#remove-configuration) when bundling other repos to prevent unexpected behavior.**


## Install
Depending on your shell (`zsh`/`bash`), add this function to your `~/.zshrc` or `~/.bashrc`:

``` shell
kajabi-sage-local()
{
  if [ "$1" = "false" ]; then
    echo "REMOVING: Bundle config Sage local gem definition"
    bundle config --delete disable_local_branch_check
    bundle config --delete local.sage
    bundle install
  else
    echo "SETTING: Bundle config to default to the Sage gem local location $1, using the current checked out branch."
    bundle config disable_local_branch_check true
    bundle config local.sage $1
    bundle install
  fi;
}
```

## Use Configuration
To set the local location, pass the relative path as an argument.
``` shell
$ kajabi-sage-local RELATIVE_PATH_TO_LOCAL_SAGE_GEM # ../sage
```


Kajabi-Products will now use the currently checked out branch of your local Sage gem. 🥳 
You can confirm your preferences are active by running `bundle config`.
``` shell
$ bundle config

# Settings are listed in order of priority. The top value will be used.
# github.com
# Set for the current user (/Users/~/~/.bundle/config): "XXX:x-oauth-basic"

# disable_local_branch_check
# Set for the current user (/Users/~/~/.bundle/config): true

# local.sage
# Set for the current user (/Users/~/~/.bundle/config): "/Users/~/~/sage"

# gems.contribsys.com
# Set for your local app (/Users/~/~/kajabi-products/.bundle/config): "XXX"

# bootboot_env_prefix
# Set for your local app (/Users/~/~/kajabi-products/.bundle/config): "KAJABI_DEPENDENCIES"


```

Run Kajabi-Products how you normally would.


## Remove Configuration
To unset the configuration:
``` shell
$ kajabi-sage-local false
```