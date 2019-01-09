Welcome to the NCI CancerGov Digital Platform team!

Here's where to start when you get your Mac.

* Change your terminal to run bash instead of shell:
    # Launch the Terminal application
    # Go to preferences (Menu > Terminal > Preferences — or just [Cmd] [Comma])
    # Mid-screen, change “Shells open with” to “Command (complete path)” and enter the value /bin/bash.
    # Note:  The "typical" command to change the default shell (chsh) will not work.
* Open a terminal and run the following command:
```
sudo xcodebuild -license
```
This will prompt you to install the command line developer tools, which you should do. This gets things set up for other command line things later.

* Install Docker: https://docs.docker.com/docker-for-mac/install/