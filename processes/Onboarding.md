# Welcome to the NCI CancerGov Digital Platform team!

>**Please also be aware of the [Project Git Process](Project-Git-Process).**

> [!CAUTION]
> DO NOT INSTALL ANY WEB SERVERS OR MYSQL INSTANCES ON YOUR MACHINE.
> IF ANY ARE RUNNING STOP THEM NOW. 
> THE DDEV DOCKER CONTAINER BINDS TO PORT 80, 443 and 3306!!!
>
> ONLY RUN BLT, COMPOSER DRUSH, AND NPM USING DDEV (i.e. inside your container)
> ONLY RUN GIT OUTSIDE OF THE CONTAINER

## 1. Install Software
Here's where to start when you get your Mac. (Right now, that is all we support...)

## Prerequisites
1. Create a Personal Access Token in GitHub for composer and npm authentication. Save this for later.
   * Generate a Personal Access Token(PAT) for use as your password for logging in.  Follow github's documentation for [creating a personal access token](https://docs.github.com/en/enterprise-server@3.4/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).  
   * Create your PAT with the **repo** scope checked. (If you work on other projects you may need other permissions which you should add at this time, such as  **write:packages** + **read:packages** if you will be publishing packages)
   * You **MUST** Authenticate token with SSO for NCIOCPL

### Mac Software
1. Change your terminal to run bash instead of sh:
    1) Launch the Terminal application
    2) Go to preferences (Menu > Terminal > Preferences — or just [Cmd] [Comma])
    3) Mid-screen, change “Shells open with” to “Command (complete path)” and enter the value /bin/bash.
    4) Note:  The "typical" command to change the default shell (`chsh`) will not work.
2. Enable the Mac developer tools so you can actually use Git and other command line things.
   1. Open a terminal and run the following command:
      ```
      sudo xcodebuild -license
      ```
3. Install [Homebrew](https://brew.sh/). The most up to date instructions are on that page, but they currently are:
   1. Open a terminal and run the following command:
      ```
      /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
      ```
   2. Be certain to execute the two "follow up" commands the script presents.  These are necessary in order to put brew on your file path. (You may need to open a new terminal window in order for it to become available.)
4. Install Docker for Mac
   1. Go to https://docs.docker.com/desktop/mac/install/
   2. Select the right binary for your Mac's architecture.
   3. Follow the instructions to install. (You may need to create an account. As of 10/2021, you know, just do that)
   4. Once installed you most likely want to increase the memory and cores of the Linux virtual machine Docker for Mac creates.
      1. Find the docker icon in the system tray at the top right of your window
      2. Left-click and select "preferences". This will open the Docker preferences panel.
      3. Select "Resources" on the left side of the panel.
         * **CPUs:** The number of CPUs are defined as the number of cores/hyperthreads. So a 8 core i7 processor has about 12 "CPUs" available. The default 2 is probably too low, but do not go soo high that you cannot run anything. I
         * **Memory:** I would give the machine *at least* 6GB of RAM. Anything more than 8GB is probably unnecessary.
           * NOTE 1: You still need to make sure your computer has enough resources to run things. However, newer Macs on the team are coming with 16GB RAM, so 8 would not be too much.
           * NOTE 2: This is the configuration for ALL the docker containers. So I am accounting for any other containers running with CGDP.
         * **SWAP:** Leave it at 2 GB. I have not tried to increase it, but I also did not see a need.
         * **Disk image size:** Personally I have ramped up my Disk image size to 128GB just to be on the safe side. Some CGDP site backups are large. Additionally the VM also holds all the Docker images, which can start taking up space as well. Currently I am only using 68GB of 128GB, but that is more than what the default is. 
           * NOTE: The CGDP with the default content **will fit** in the default image size with a few other docker images.
5. Install DDev and setup DDev cert
   1. `brew install ddev/ddev/ddev`
   2. `brew install mkcert nss`
   3. Install self-signed cert with `mkcert -install` -- you WILL be prompted for sudo access multiple times
5. Install PHP
   1. Run `brew install php@8.3` (note had to use `brew upgrade php` to make it work.
   2. Follow any additional instructions on the screen. One of this set is adding PHP to your path. Make sure you do that.
   3. Edit `/opt/homebrew/etc/php/8.3/php.ini` or `/usr/local/etc/php/8.3/php.ini` and set `memory_limit = -1`
      * This removes any memory limits, which `composer install` usually hits.
      * `/opt/homebrew` seems to be the location for newer home brew installs.
6. Install Composer
   1. Run `curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer --2`
      * You should have write access to `/usr/local/bin` if you can do brew.
7. Authenticate Composer to NCIOCPL Github
   3. Make sure that `~/.composer` is owned by your user. (Mine was owned by `root`)
      * If not `sudo chown -R <your_user> ~/.composer` should fix it
   2. Run `composer config --global github-oauth.github.com <TOKEN>` where TOKEN is your PAT.
8. Install Visual Studio Code (the suggested IDE): https://code.visualstudio.com/download
   1. Install the necessary VS Code plugins for development as well:
      * PHP Debug (felixfbecker.php-pack)
      * PHP Intelephense (bmewburn.vscode-intelephense-client)
        * Search extensions for `@builtin php` and disable extension PHP Language Features (vscode.php-language-features)
        * Add the following to your settings.json:
          ```
          "intelephense.files.associations": [
            "*.module",
            "*.theme",
            "*.php",
            "*.phtml"
          ],
          "intelephense.environment.phpVersion": "8.0.0",
          "intelephense.maxMemory": 4000,
          "intelephense.files.exclude": [
            "**/.git/**",
            "**/.svn/**",
           "**/.hg/**",
           "**/CVS/**",
           "**/.DS_Store/**",
           "**/node_modules/**",
           "**/bower_components/**",
           "**/vendor/**/{Tests,tests}/**",
           "**/.history/**",
           "**/vendor/**/vendor/**",
           "**/nano/**",
           "**/rare-brain-spine-tumor/**",
           "**/pediatric-adult-rare-tumor/**",
           "**/automation-installed/**",
           "**/automation-refreshed/**",
           "**/ccg/**",
           "**/connect-prevention-study/**"
          ],
          ```
      * phpcs (ikappas.phpcs)
      * Prettier (esbenp.prettier-vscode)
      * Live Share (ms-vsliveshare.vsliveshare)
      * EditorConfig (editorconfig.editorconfig)
      * YAML (redhat.vscode-yaml)
9. [Install NVM](https://github.com/nvm-sh/nvm) by following the instructions at https://github.com/nvm-sh/nvm. Roughly this should be:
   1. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash`
   2. Add the following to the end of your ~/.bashrc file:
      ```
      export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
      [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
      ```
   3. Create a `.npmrc` file directly in your $HOME directory with the following contents: (Where AUTH_TOKEN_HERE is your PAT)
      ```
      @nciocpl:registry=https://npm.pkg.github.com/
      //npm.pkg.github.com/:_authToken=<AUTH_TOKEN_HERE>
      @NCIOCPL:registry=https://npm.pkg.github.com/
      ```

## 2. Get your Drupal Site Up and Running
> [!NOTE]
> `ddev <command>` is used to run commands INSIDE your docker container. They are run inside with the same folder path as they are outside. (e.g. running a ddev command in `<repo_root>/docroot/profiles/custom/cgov_site` will run it inside the container as `/var/www/html/docroot/profiles/custom/cgov_site`)
> This includes:
> * `ddev npm`
> * `ddev composer`
> * `ddev drush`
> * `ddev blt`
> * `ddev php`
> 
> You may find it best to just `ddev ssh` to get a terminal within the docker container so you do not have to remember to always use `ddev` 
1. Clone this repo
2. Start the container and setup for Drupal work. Anytime you make a new clone of this repo you must do these steps.
   1. `cd <repo_root>`
   2. Run `ddev start` to start the containers.
   3. Run `ddev composer install` to install php packages.
       * If you have a slow internet connection (e.g. satellite) you may need to run this as:
          ```
          COMPOSER_PROCESS_TIMEOUT=600 ddev composer install
          ```
   4. Run `ddev blt blt:init:settings` to setup db connection information for Drupal
   5. Copy `<repo_root>/docroot/sites/default/settings/default.local.settings.php` to `<repo_root>/docroot/sites/default/settings/local.settings.php`
      * We thought BLT used Drupal Recommended Settings files from the settings directory, but it seems it has its own outdated version it throws in.
   5. Run `ddev blt blt:init:git-hooks` to install the pre-commit git hook.
   6. Run `ddev blt cgov:reinstall --no-interaction` to install the site and its dev content.
   7. Run `ddev blt cgov:rebuild-feq` to build all of our front-end packages.
   8. Run `ddev launch` to launch a browser with the project's unique domain and see the installed site.
### Start Developing
Important Links:
1. [Our Git Process, i.e. how commits and PRs should be done](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Project-Git-Process)
2. [Debugging with XDebug](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Debugging-in-VSCode) - You should know how to debug BLT, Drush, and the website with XDebug
3. [Technical Design Notes](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Drupal-Design-Overview) - which may have some incorrect info as time has passed, but is usually correct.
4. [Drupal Content Model](https://github.com/NCIOCPL/cgov-digital-platform/wiki/Content-Model-Overview) - Our content types, media, taxonomies, etc. This is mostly kept up to date by our Information Architects who own this model.