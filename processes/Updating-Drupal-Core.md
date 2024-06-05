```diff
- ¡¡¡¡¡NEVER RUN `composer update` EVER!!!!!
- ¡¡¡¡¡NEVER try to update a composer package without having done an install first!!!!!
```

## Steps to Update Drupal Core

There are four packages which are meant to be in sync with each other:

- drupal/core
- drupal/core-composer-scaffold
- drupal/core-recommended
- drupal/core-dev  (This is development dependency)

## Step 1. Install Existing Develop
1. [Outside Container] Checkout develop
2. [Outside Container] `composer cgov-clean && composer install`
3. [Inside Container] `blt cgov:reinstall`

## Step 2. Pre-upgrade tasks
1. [Outside Container] Checkout a new branch
2. [Inside Container] `drush features:list:packages` to view which installed modules do not match the features configuration.
3. [Outside Container] Foreach module marked as changed:
   1. `drush features:export <module>`
   2. review the changes that were exported to ensure they make sense. (e.g., you did not just get a bunch of configs for other modules)
   3. Commit the changes. (Yes, commit for each package for sanity)

## Step 3. Upgrading Composer Packages
> [!NOTE]
> The steps below will also bump each module version. You need to carefully look to see what is upgraded when that step is run.

> [!NOTE]
> These steps are here as guidance and are the steps to execute, however, based on dependencies and other issues, you may need to account for those. For example if you are upgrading to a new major version and a module is not supported, you may need to uninstall it before your upgrade, then bump its version with your upgrade command.

1. Open the upgrade ticket and create a new comment with a running list of the steps you are typing. You will most likely need to redo the steps at some point, and you want to be able to copy and paste. Also you want this comment to end up being the actual steps followed for future reference. See [example](https://github.com/NCIOCPL/cgov-digital-platform/issues/3769#issuecomment-1785502036).
2. Review drupal.org issues for each of the patches for core, listed in the composer.json file. Do the following:
   1. If the issue is marked as fixed in the version you are upgrading to: remove the patch from composer.json
   2. If the comments mention that the patch did not work and someone made a new patch for the version you are upgrading to: update the patch url in the composer.json file to use the new patch.
3. Review each drupal.org issues for each module we have patched in composer.json file. Do the following:
   1. If the issue is marked as fixed in the **same major version** we have used you are upgrading to: remove the patch from composer.json
      * Say we are using 3.2.1 of a module and the issue is marked as fixed in 4.0.2, then an update of the module would not bump us to 4.0.2, and thus we still would need the patch.
   2. If the comments mention that the patch did not work, in a new feature/fix to the **same major version** we use, and someone made a new patch for the version you are upgrading to: update the patch url in the composer.json file to use the new patch.
2. Upgrade Composer Packages
   1. Revert any pending git changes (`git status` should say there are no changes)
   2. `composer cgov-clean && composer install`
   3. `composer require drupal/core:~x.y.z drupal/core-composer-scaffold:~x.y.z drupal/core-recommended:~x.y.z  --update-with-dependencies --no-update`
      * where `x.y.z` is the full version number (e.g. `9.2.9`)
   4. `composer require drupal/core-dev:~x.y.z  --dev --update-with-dependencies --no-update`
      * where `x.y.z` is the full version number (e.g. `9.2.9`)
   5. `composer update` to actually download and update the packages.
   > [!WARNING]
   > This is now when things will break. This will most likely be do to a patch that can't be applied.
   > If things break see [Dealing with Bad Patches](#dealing-with-bad-patches)
3. In a new comment on the upgrade ticket, copy the information composer outputted for the upgrade, see https://github.com/NCIOCPL/cgov-digital-platform/issues/3769#issuecomment-1821561918 for an example of the output to look for. THIS IS IMPORTANT FOR TROUBLESHOOTING. If you miss this go back to the beginning.




7. Run `git status` to find out what files were changed other than `composer.lock`. Determine what should be done (keep, discard, some other action) for each of those changes. For example, there are two lines which we have added to .htaccess for allowing access to `apc_rebuild.php`, and those lines will need to be restored.
8. Check the commits between the old version and the patch just applied to determine if modifications have been made to configs we override. If configs have changed, then evaluate what changes need to be applied to our configs. Make new tickets for each config for traceability.
8. Run the test suite (if any tests fail, figure out why and fix the problems).
9. Create a commit and a PR.
10. Update the [core upgrade log](Drupal-Core-Update-Log).

## Dealing with Bad Patches
You will need to re-roll the patch to get it to work, which means, you need to make the patch. More details to come someday.