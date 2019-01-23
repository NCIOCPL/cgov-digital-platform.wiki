# Welcome to the NCI CancerGov Digital Platform team!

To get started:
1. Follow the Mac setup instructions below.
1. Next, read the instructions in the main project [README.md](https://github.com/NCIOCPL/cgov-digital-platform/blob/develop/README.md)
1. Finally, to setup your local dev environment, you'll end up in the [Docker README.md](https://github.com/NCIOCPL/cgov-digital-platform/blob/develop/docker/README.md)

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
    This will prompt you to install the command line developer tools, which you should do. This gets things set up for other command line things later. You can also download the Command Line Tools for Xcode 10.x directly from https://developer.apple.com/download.

* Install Docker: https://docs.docker.com/docker-for-mac/install/

* Install Composer: https://getcomposer.org/download/
    * Note: After run the first three steps in the download process from your home directory, you'll have to move the composer.phar file to a new composer folder within the bin folder. Run the following command to do so:
        ```
        sudo mv composer.phar /usr/local/bin/composer
        ```
    * After this is done, you can run the last step of the download process at the link above.

* Install Visual Studio Code (the suggested IDE): https://code.visualstudio.com/download
    * Install the necessary VS Code plugins for development as well:
        * PHP Intellisense - Allows VSCode to provide intelligent autocompletion and syntax highlighting.
        * phpcs - PHP CodeSniffer to catch coding errors (including coding standards) early in the development process.
        * EditorConfig - Automates some compliance with the Drupal coding standards.