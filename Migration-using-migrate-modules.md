### Modules needed:

`composer require drupal/migrate_plus`
`composer require drupal/migrate_tools`
`composer require drupal/migrate_upgrade:^3`


Add cgov_module: /Users/gaoz/gitgao/cgov-digital-platform/docroot/profiles/custom/cgov_site/modules/custom/cgov_migration/cgov_migration.info.yml

`drush en cgov_migration`

### Migration definitions:
All migration definition files are under /Users/gaoz/gitgao/cgov-digital-platform/docroot/profiles/custom/cgov_site/modules/custom/cgov_migration/config/install

e.g. migrate_plus.migration.sitesectionsql_migration.yml

