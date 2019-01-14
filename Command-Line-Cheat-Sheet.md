Some useful commands

# Outside the container
## Install packages
`composer install`

# Within the web container

## Create a one-use login link
`drush uli`

## Reinstall packages
```
blt drupal:install
blt drupal:toggle:modules
drush uli
```