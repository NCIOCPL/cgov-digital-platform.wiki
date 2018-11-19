This project follows [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards/coding-standards) and uses the [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) tool to help ensure that our own code conforms to those standards. Here are the instructions for hooking up two of the popular PHP IDEs to the tool, which is installed by `composer install` when you set up your development environment. These instructions assume you have cloned the [repository](git@github.com:bryanpizzillo/cgov-digital-platform.git), run `composer install`, and installed [Visual Studio Code](https://code.visualstudio.com/) or [PhpStorm](https://www.jetbrains.com/phpstorm/).

## Visual Studio Code
1. From the menu, select `View` > `Extensions`
1. Type `phpcs`
1. Click `Install`
1. Click `Reload to Activate`

VS Code takes care of the rest.

## PhpStorm
1. From the menu, select `File` > `Settings` (on Mac, `PhpStorm` > `Preferences`)
1. In the `Preferences` dialog window, select `Languages & Frameworks` > `PHP` > `Code Sniffer`
1. Set the `Configuration` dropdown field to `Local`
1. Click the ellipsis next to the `Configuration` field and enter the full path to `vendor/bin/phpcs` (`vendor\squizlabs\php_codesniffer\bin\phpcs.bat` in Windows) in the repository
1. Click `Validate` to verify that the code sniffer script is found correctly
1. Click `OK`
1. Return to the `Preferences` dialog window (see earlier steps), select `Editor` > `Inspections`
1. In the right panel, expand `PHP`
1. Under `PHP`, expand `Quality Tools`
1. Under `Quality Tools`, select `PHP Code Sniffer Validation`
1. Click the checkbox next to this selection to turn on the use of  the coding standards checking tool
1. Optionally turn on `Show sniff name`
1. Click the circular arrows icon next to the `Coding standard` field to refresh the list of available standards
1. Select `Drupal` from the field's dropdown list
1. Click `OK`
1. Exit from `PhpStorm`
1. Open `<repository-root>/.idea/inspectionProfiles/Project_Default.xml` in an editor
1. Replace "Drupal" with "Drupal,DrupalPractice" in the `value` attribute of the `CODING_STANDARD` `option` element
1. Save the file
1. Launch the `PhpStorm` program again
1. Return to `PHP` > `Quality Tools` > `PHP Code Sniffer Validation` in the `Editor` > `Inspections` panel of the `Preferences` dialog window, following the navigation steps provided above
1. Verify that the `Coding standard` field now shows `Drupal,DrupalPractice`
1. Click `OK` to close the `Preferences` dialog window

## Test
To verify that your IDE is correctly configured, add a new file `test.php` in the `blt/src` directory of the repository, with the following content:

```
<?php
/**
 * @file
 * @author Klem Kadiddlehopper
 */
```

Hover your mouse over the `@author` tag. If your editing environment is correctly configured, you should see a popup which says `@author tags are not usually used in Drupal, because over time multiple contributors will touch the code anyway`.

## Global installation

If you prefer to use `phpcs` without the project's `vendor` directory installed, follow the instructions on the [Installing Coder Sniffer](https://www.drupal.org/docs/8/modules/code-review-module/installing-coder-sniffer) page to install the tool globally and to register the `Drupal` and `DrupalPractice` coding standards. Then run the following command from any directory in the project's repository tree to install the `git` `pre-commit` hook used by the project:

`git config --local core.hooksPath scripts/hooks`