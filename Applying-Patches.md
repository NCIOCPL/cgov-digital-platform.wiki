```diff
- ¡¡¡¡¡NEVER RUN `composer update` EVER!!!!!
- ¡¡¡¡¡NEVER try to update a composer package without having done an install first!!!!!
```
Note: This is for applying to patches to third-party modules. For our code, just fix it directly. 😀

## Steps to Apply a Patch

To add a patch to drupal module foobar:

1. create a branch from `develop`.
3. `composer cgov-clean && composer install`
2. Add the entry to the “patches” section of composer.json
   ```json
   "extra": {
       "patches": {
           "drupal/foobar": {
               "Patch description": "URL or local path to patch"
           }
       }
   }
   ```
3. `composer cgov-clean && composer install`
4. `composer update --lock`
5. Launch container
6. `cgov:rebuild-feq && blt cgov:reinstall --no-interaction`
7. `blt test`
