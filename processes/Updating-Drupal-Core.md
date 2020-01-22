```diff
- ¡¡¡¡¡NEVER RUN `composer update` EVER!!!!!
- ¡¡¡¡¡NEVER try to update a composer package without having done an install first!!!!!
```

## Steps to Update Drupal Core
1. Checkout a new branch
3. `composer cgov-clean && composer install` to install a fresh set of composer packages.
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
8. Check the commits between the old version and the patch just applied to determine if modifications have been made to configs we override. If configs have changed, then evaluate what changes need to be applied to our configs. Make new tickets for each config for traceability.
8. Run the test suite (if any tests fail, figure out why and fix the problems).
9. Create a commit and a PR.
10. Update the [core upgrade log](Drupal-Core-Update-Log).