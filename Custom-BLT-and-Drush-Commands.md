This page contains a listing of all of the custom BLT and Drush commands created for the Cgov Digital Platform.

# BLT Commands

### cgov:user:load-all
Purpose: Reloads all the users and resets the admin username/password based on the cgov.drupal_users_file key in the blt.yml file. In the repository this is set to {repo.root}/cgov-drupal-users.yml; in cloud environments it is overwritten to be something in the ncigovcd user's home directory.

### cgov:reinstall
Purpose: Reinstalls the web site (install, toggle modules, load users, import content).

### cgov:rebuild-feq
Purpose: Does the rebuild of the front-end. Yes, I called it FEQ - that is stupid. Deal.


# Drush Commands