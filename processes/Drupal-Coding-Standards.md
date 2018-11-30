This project follows [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards/coding-standards) and uses the [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) tool to help ensure that our own code conforms to those standards. Here are the instructions for hooking up two of the popular PHP IDEs to the tool, which is installed by `composer install` when you set up your development environment. These instructions assume you have cloned the [repository](git@github.com:bryanpizzillo/cgov-digital-platform.git), run `composer install`, and installed [Visual Studio Code](https://code.visualstudio.com/) or [PhpStorm](https://www.jetbrains.com/phpstorm/).

_(N.B.: The code sniffer is looking at the code in the file system, not at what you have staged for commit. So if you do the following:_

1. _edit your code in your IDE_
1. _see that the IDE is reporting violations of the coding standards in your code_
1. _stage the changes anyway (`git add ...`)_
1. _fix the coding standard violation but do not stage those fixes_
1. _commit what you staged in step 3_

_... the `pre-commit` hook will not be able to prevent the commit from proceeding. Later on the pipeline will catch the problems and fail the build. You can avoid this annoyance by making sure you only commit code which your IDE determines is clean. If you do not use an IDE capable of checking for coding standards violations, you probably shouldn't commit staged code which differs from unstaged versions of that code in the file system._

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
