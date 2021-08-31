# Welcome to the NCI CancerGov Digital Platform team!

To get started:
1. Follow the Mac setup instructions below.
1. Next, read the instructions in the main project [README.md](https://github.com/NCIOCPL/cgov-digital-platform/blob/develop/README.md)
1. Finally, to setup your local dev environment, you'll end up in the [Docker README.md](https://github.com/NCIOCPL/cgov-digital-platform/blob/develop/docker/README.md)

Please also be aware of the [Project Git Process](Project-Git-Process).

## Mac Setup
Here's where to start when you get your Mac.

* Change your terminal to run bash instead of shell:
    1) Launch the Terminal application
    2) Go to preferences (Menu > Terminal > Preferences — or just [Cmd] [Comma])
    3) Mid-screen, change “Shells open with” to “Command (complete path)” and enter the value /bin/bash.
    4) Note:  The "typical" command to change the default shell (chsh) will not work.

* Open a terminal and run the following command:
    ```
    sudo xcodebuild -license
    ```
  This will allow you to build MacOS apps

* Install [Homebrew](https://brew.sh/) by running the command
  ```
  /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  ```
  The above command is deprecated and has been rewritten for bash.  Run the following command
  instead:
  ```
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
  ```

* Install dnsmasq. This will allow http://*.devbox to resolve to your docker container.
  1. `brew install dnsmasq`
  1. `sudo echo 'address=/devbox/127.0.0.1' >> /usr/local/etc/dnsmasq.conf`
  1. `sudo mkdir -p /etc/resolver`
  1. `echo 'nameserver 127.0.0.1' | sudo tee /etc/resolver/devbox` to setup DNS for the sites
  1. `brew services restart dnsmasq`
     * This may not work anymore. If it does not work, `grep dnsmasq /var/log/system.log` and look for `Service exited with abnormal code: 2`. This means you need to follow alternative measures:
       * Alternative way to run: https://medium.com/@narakuw/brew-install-dnsmasq-in-macos-sierra-26021c824be8
* Install Docker: https://docs.docker.com/docker-for-mac/install/

* Install Composer: https://getcomposer.org/download/
    * Important: We are at the time of this writing (August 2021) still using version 1 of Composer. When you run the `php composer-setup.php` command, you'll need to include the `--1 option` or else version 2 will be installed.
    * Note: After running the first three steps in the download process from your home directory, you'll have to move the composer.phar file to `/usr/local/bin` and rename it to `composer`. Do this by running the command:
        ```
        sudo mv composer.phar /usr/local/bin/composer
        ```
    * After this is done, you can run the last step of the download process at the link above.

* Remove limit on PHP usage by adding `memory_limit = -1` to /etc/php.ini (create the file if it isn't there).

* Install Visual Studio Code (the suggested IDE): https://code.visualstudio.com/download
    * Install the necessary VS Code plugins for development as well:
        * PHP Intellisense - Allows VSCode to provide intelligent autocompletion and syntax highlighting.
        * phpcs - PHP CodeSniffer to catch coding errors (including coding standards) early in the development process.
        * EditorConfig - Automates some compliance with the Drupal coding standards.
