Upgrading BLT is the most complicated of the composer package updates. BLT will update cloud & factory hooks and other files we may have modified. So the process at a high-level is update BLT and see what changes we need to integrate into our files. Making things more tricky is the fact that our factory-hooks are not in the normal place because of the ACE-ACSF conversion.

## Update steps
1. Create a new branch for the update.
1. `composer cgov-clean && composer install` to install a fresh set of composer packages.
1. `composer update acquia/blt --with-all-dependencies` to update BLT.
1. ...
1. Identify Changes for ACSF
   1. Clone the ACSF artifact repository (ncigov) into a folder. (You can find this path in the cloud.acquia.com dashboard)
   2. Checkout the latest tag that was deployed to prod.
   3. `git checkout -b test-blt-update-<date>` to get a branch to work in.
   1. `composer update acquia/blt --with-all-dependencies` to update BLT.
      * **NOTE:** As this is the build artifact the composer packages are *already correct*. **DO NOT RUN COMPOSER CGOV-CLEAN OR INSTALL** 
   5. Determine what files have changed:
      1. Run `git diff --name-only | grep -v "^vendor"` -- Get a list of non-vendor packages that were updated.
      2. Cross reference that list with our tracked files in the branch from step 1. 
         * You will be most interested in new, modified and **deleted** files in:
           * factory-hooks
           * hooks
           * scripts
           * docroot
           * ANYWHERE ELSE THAT MAY MATTER!
      
   10. `git branch -D test-blt-update-<date>` to clean up after yourself 