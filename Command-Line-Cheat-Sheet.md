Some useful commands

# Outside the container
## Install packages
`composer install`

# Within the web container

## Create a one-use login link
`drush uli`

## Create an admin user
```
drush ucrt [my_user_name]
drush upwd [my_user_name] [my_password]
drush urol administrator [my_user_name]
```

## Reinstall packages
```
blt drupal:install
blt drupal:toggle:modules
drush uli
```

## Import dummy content
```
drush ycim cgov_yaml_content
```