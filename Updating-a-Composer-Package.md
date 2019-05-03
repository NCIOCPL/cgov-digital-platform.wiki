
```diff
- ¡¡¡¡¡NEVER RUN `composer update` EVER!!!!!
- ¡¡¡¡¡NEVER try to update a composer package without having done an install first!!!!!
```

***

## Steps to Update a Composer Package
1. Make sure the package that you are updating does not have any patches defined in our composer.json.
   * If it does, abort and document how to re-roll the patch...
1. Checkout your develop branch
2. Make sure your develop branch is up to date (`fetch upstream && merge upstream/develop`)
3. `composer cgov-clean` to remove current packages
4. `composer install` to install a fresh set
5. Checkout a new branch e.g `git checkout -b ticket/123-update-pkg-name`
6. Upgrade your package: `composer require <PACKAGE_NAME>:<VERSION> --update-with-dependencies`
   * E.g. `composer require drupal/acquia_connector:^1.16 --update-with-dependencies`
7. Test, including, but not limited to:
   * Review the changes to `composer.lock.json` at a high-level. Check and see if only those items you expected were updated. (e.g. if you update the acquia connector module you should not see an update to Drupal core.)
   * `blt cgov:rebuild-feq && blt cgov:reinstall --no-interaction`
     * Did drupal install correctly, did the content load?
     * Does the site look like a web site?
   * `blt test`
     * Did the tests pass?
8. If testing works, commit your code and submit a PR

## Steps to Update Drupal Core (*for dev branch*)
1. Checkout your develop branch
2. Make sure your develop branch is up to date (`git fetch upstream && git merge upstream/develop`)
3. `composer cgov-clean` to remove current packages
4. `composer install` to install a fresh set
5. Checkout a new branch e.g `git checkout -b ticket/123-update-core`
6. `composer update drupal/core webflo/drupal-core-require-dev --with-dependencies`
   * if you see `The package has modified files:` answer *y* to discard the changes. These were most likely files that patched after the last update. (I assume you did not edit your core by hand...)
   * IF A PATCH CANNOT BE APPLIED:
     1. Find the issue for the patch
     2. See if there is an updated patch on the issue
        * If there is a patch:
          1. Rollback any changes so far in your branch. We will need to start fresh.
          1. `composer cgov-clean` && `composer install`
          1. Update the URL of the patch file in composer.json
          2. Now try `composer update drupal/core webflo/drupal-core-require-dev --with-dependencies`
        * If there is no updated patch:
          1. [log the outcome with details](Drupal-Core-Update-Log)
          1. Wait for an updated patch
        * If the patch did not work
          * Try and apply the patch to a clone of https://github.com/drupal/core in a separate folder.
            1. `mkdir drupal-test`
            1. `cd drupal-test`
            1. `clone https://github.com/drupal/core.git`
            1. Download the patch file to `drupal-test`
            1. `git apply --check -v XXXXXX.patch`
               * See https://www.drupal.org/patch/apply for more information. Also `git help apply`.
          * If you have errors, then it won't ever work. Stop.
            1. [log the outcome with details](Drupal-Core-Update-Log)
            1. Wait for an updated patch
          * If you do not have errors:
            1. Comment out the original patch in the composer.json
            1. `composer cgov-clean && composer install`
            1. Add in the new version of the patch 
            1. `composer cgov-clean && composer install`
          * if it still does not work. Stop.
            1. [log the outcome with details](Drupal-Core-Update-Log)
            1. Wait for an updated patch
7. Run `git status` to find out what files were changed other than `composer.lock`. Determine what should be done (keep, discard, some other action) for each of those changes. For example, there are two lines which we have added to .htaccess for allowing access to `apc_rebuild.php`, and those lines will need to be restored.
8. Run the test suite (if any tests fail, figure out why and fix the problems).
9. Create a commit and a PR.
10. Update the [core upgrade log](Drupal-Core-Update-Log).

## Composer failure - memory exhausted
Composer may sometimes fail on some commands with this message:
`PHP Fatal error: Allowed memory size of XXXXXX bytes exhausted <...>`
In this case, the PHP memory_limit should be increased:
1. Find `php.ini`. It _should_ be in `/usr/local/etc/php/7.2/php.ini`, but to be sure, run `php -i | grep php.ini` to find the path. 
1. Open php.ini and find the line that says `memory_limit = <some_number>`. Change the number to the desired value or `-1` for unlimited.
