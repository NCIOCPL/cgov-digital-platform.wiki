## 2019-02-03
Tried upgrading.

### Steps:
1. `composer cgov-clean`
1. `composer install`
1. Updated patch `https://www.drupal.org/files/issues/2019-01-23/2599228-128_.patch`
1. `composer update drupal/core`

### Results
Tons of errors:
`Warning: Unexpected character in input:  ' in /var/www/vendor/doctrine/annotations/lib/Doctrine/Common/Annotations/TokenParser.php on line 56` 

Image browser does not work -- this was one of the reasons for updating. To remove all the errors for our language  filter on the media view.

### Outcome
Abandoned update for now.

## 2019-02-11
Updated to [bf90583](https://github.com/drupal/core/commit/bf90583df029f8c6ecdf06cd3f4707a06dad815c)

Steps:
1. `composer cgov-clean`
1. `composer install`
1. Found new patch for issue 2599228
1. `composer require drupal/core:^8.7.0 --update-with-dependencies`

## 2019-03-12
Updated to [8e41d63](https://github.com/drupal/core/commit/8e41d63c4396647d7b5782b8522ddecb10fd70b0)
Steps:
1. `composer cgov-clean`
1. `composer install`
1. Commented out old patch from composer.json
1. `composer cgov-clean`
1. `composer install`
1. `composer require drupal/core:^8.7.0 --update-with-dependencies`
1. Found new patch for issue 2599228
1. Added new patch to composer.json
1. `composer cgov-clean`
1. `composer install`

The normal steps from 2/11 kept saying the patch could not be applied. Additionally, due to an issue in Twig, the core update bumped up the version (v1.38.0), but that had an issue. So we had to downgrade to 1.37.1.

## 2019-05-02

Updated to [5da135a](https://github.com/drupal/core/commit/5da135abcf5dbc0204e9a75c87381c7553a74d5e)

### Steps:
1. `composer cgov-clean`
1. Edited `composer.json`, removing the requirement line for `drupal/core` and adding `"webflo/drupal-core-require-dev": "^8.7.0"`
1. `composer install`
1. `composer update drupal/core webflo/drupal-core-require-dev --with-dependencies`
