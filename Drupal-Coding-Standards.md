This project follows [Drupal Coding Standards](https://www.drupal.org/docs/develop/standards/coding-standards) and uses the [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) tool to help ensure that our own code conforms to those standards. Here are the instructions for hooking up two of the popular PHP IDEs to the tool, which is installed by `composer install` when you set up your development environment. These instructions assume you have cloned the [repository](git@github.com:bryanpizzillo/cgov-digital-platform.git), run `composer install`, and installed [Visual Studio Code](https://code.visualstudio.com/) or [PHPStorm](https://www.jetbrains.com/phpstorm/).

## Visual Studio Code
1. From the menu, select `View` > `Extensions`
1. Type `phpcs`
1. Click `Install`
1. Click `Reload to Activate`

## PHPStorm