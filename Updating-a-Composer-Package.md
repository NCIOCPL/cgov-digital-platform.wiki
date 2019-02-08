
```diff
- ¡¡¡¡¡NEVER RUN `composer update` EVER!!!!!
- ¡¡¡¡¡NEVER try to update a composer package without having done an install first!!!!!
```

***

## Steps to Update a Composer Package
1. Checkout your develop branch
2. Make sure your develop branch is up to date (`fetch upstream && merge upstream/develop`)
3. `composer cgov-clean` to remove current packages
4. `composer install` to install a fresh set
5. Checkout a new branch e.g `git checkout -b ticket/123-update-pkg-name`
6. Upgrade your package: `composer require <PACKAGE_NAME>:<VERSION> --update-with-dependencies`
   * E.g. `composer require drupal/acquia_connector:^1.16 --update-with-dependencies`

## Steps to Update Drupal Core

