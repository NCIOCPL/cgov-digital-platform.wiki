
>**_NOTE:_** PHP Debugging add an overhead to requests that we do not want under every day development activities. So we have disabled it in the normal config, but you can temporarily enable it with a couple of small changes.

# Debugging Apache in VS Code
1. [Configure VSCode](#Configure-VSCode)
1. Enter into a shell in your container
1. Run `phpenmod -s apache2 xdebug` to enable the xdebug module for the command line.
1. Run `service apache2 reload`
1. Set breakpoint and start `Listen for XDebug` debug configuration.
1. Load the web page you are debugging
1. Run `phpdismod -s apache2 xdebug` to stop xdebug when done.
1. Run `service apache2 reload`

# Debugging Drush on the Command Line in VS Code
1. [Configure VSCode](#Configure-VSCode)
1. Enter into a shell in your container
1. Run `phpenmod -s cli xdebug` to enable the xdebug module for the command line.
1. Set breakpoint and start `Listen for XDebug` debug configuration.
1. Run `DRUSH_ALLOW_XDEBUG=1 drush [command]` to start debugging.
1. Run `phpdismod -s cli xdebug` to stop xdebug when done.

# Debugging BLT on the Command Line in VS Code
1. [Configure VSCode](#Configure-VSCode)
1. Enter into a shell in your container
1. Run `phpenmod -s cli xdebug` to enable the xdebug module for the command line.
1. Set breakpoint and start `Listen for XDebug` debug configuration.
1. Run `BLT_ALLOW_XDEBUG=1 blt [command]` to start debugging.
1. Run `phpdismod -s cli xdebug` to stop xdebug when done.

# Configure VSCode
1. open Visual Studio Code and install PHP Debug (the one created by Felix Becker)
1. click on the debug symbol in the left sidebar (⇧⌘D)
1. click on "Show all automatic debug configurations" 
   1. click on "Add Configuration"
   1. click on "PHP"
      * A launch.json file should be created for you and the editor should appear
1. modify the newly created launch.json file to remove all configurations but "Listen for Xdebug". At the time of writing, these are the configurations that needed to be removed:
   * "Launch currently open script"
   * "Launch Built-in web server"
1. edit the `Listen for XDebug` configuration to:
   1. Ensure the port is set to `9000`
   1. set `pathMappings` so that it maps `"/var/www/docroot"` to the location of `docroot` on your host machine
      ```
      "pathMappings": {
        "/var/www/docroot": "${workspaceRoot}/docroot",
        "/var/www/vendor": "${workspaceRoot}/vendor"
      }
      ```

# Configure PHPStorm

See here: https://thecodingmachine.io/configuring-xdebug-phpstorm-docker
