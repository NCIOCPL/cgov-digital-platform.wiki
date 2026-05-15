# THIS IS A WORK IN PROGRESS

Removing a composer package is a multi-step process across multiple deployments.  At a high-level, the steps are:

1. Uninstall the package from Drupal
2. Deploy Drupal with the uninstall
3. Remove the package from Composer
4. Deploy Drupal again

The reason multiple deployments are required is that removing the package from Composer also removes the code needed to remove the package from the Drupal database.

## 1. Uninstalling a package from Drupal

1. Examine the `composer.lock` file to find any modules the package requires. Look for the `"name": "PACKAGE_NAME"` property, and then find the `"require"` property.  In this example, the `drupal/acsf` package requires `drupal/acsf_theme`, `drupal/acsf_variables`, `drupal/core`, `ext-json`, and `symfony/process`.  The `drupal/acsf_theme` and `drupal/acsf_variables` packages are used only by `drupal/acsf` and must be removed at the same time. (The other packages are referenced by many other modules. You will almost certainly never remove `drupal/core`!)
   ```json
        {
            "name": "drupal/acsf",
            "version": "2.83.0",
            "source": {
                "type": "git",
                "url": "https://git.drupalcode.org/project/acsf.git",
                "reference": "8.x-2.83"
            },
            "dist": {
                "type": "zip",
                "url": "https://ftp.drupal.org/files/projects/acsf-8.x-2.83.zip",
                "reference": "8.x-2.83",
                "shasum": "e439720325482196eed2cc4ec16f7cd0c9d07f66"
            },
            "require": {
                "drupal/acsf_theme": "*",
                "drupal/acsf_variables": "*",
                "drupal/core": "^8 || ^9 || ^10 || ^11",
                "ext-json": "*",
                "symfony/process": "^4|^5|^6|^7.1"
            },
    ```
2. Edit `blt.yml`. In the `modules` key, add the package(s) to be removed to the `uninstall` array for all environments.
3. `composer cgov-clean && composer install`
4. `blt cgov:reinstall --no-interaction`
5. Use `drush pm:list` to be certain the packages are disabled.

## 2. Deploy Drupal with the uninstall

## 3. Remove the package from Composer

1. `composer cgov-clean && composer install`
2. `composer remove LIST_OF_MODULES_TO_REMOVE`
3. `git diff composer.lock`
   - Examine the list of modules which have been removed.
   - If any modules were removed which were not included in the list to be uninstalled, use `drush pm:list` to discover whether they are still enbled.
     - ⚠️⚠️⚠️ If a module was removed by composer but is still enabled, then **STOP: Something was missed** and this package must also be uninstalled.

## 4. Deploy Drupal again
