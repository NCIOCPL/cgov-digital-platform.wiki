In order to debug in your IDE you will need to first build and install `xdebug` in the container:

```
apt update -y
apt install -y wget gcc make libedit-dev php-dev
cd
wget https://xdebug.org/files/xdebug-2.6.1.tgz
tar xf xdebug-2.6.1.tgz
cd xdebug-2.6.1
phpize
./configure --with-libedit
make install
echo "[xdebug]" > /etc/php/7.2/apache2/conf.d/20-xdebug.ini
echo zend_extension=xdebug.so >> /etc/php/7.2/apache2/conf.d/20-xdebug.ini
echo xdebug.remote_enable=1 >> /etc/php/7.2/apache2/conf.d/20-xdebug.ini
echo xdebug.remote_connect_back=0 >> /etc/php/7.2/apache2/conf.d/20-xdebug.ini
echo xdebug.max_nesting_level=250 >> /etc/php/7.2/apache2/conf.d/20-xdebug.ini
echo xdebug.remote_host=host.docker.internal >> /etc/php/7.2/apache2/conf.d/20-xdebug.ini
/etc/init.d/apache2 reload
```

To configure VSCode:

1. open Visual Studio Code and install PHP Debug (press `F1` and type `ext install php-debug`)
1. click on the debug symbol in the left sidebar (⇧⌘D)
1. click on the dropdown in the "Debug" panel in the upper left portion of the application window
1. select `Listen for Debug`
1. click on the gear icon in the "Debug" panel to bring up `launch.json` for editing
1. edit the `Listen for Debug` configuration to set `pathMappings` so that it maps `"/var/www/docroot"` to the location of `docroot` on your host machine
1. bring up a PHP source code file and set a breakpoint by left-clicking to the left of the line number (a red dot will appear to indicate that the breakpoint is enabled)
1. click the green arrow to start listening for debugging information
1. load the page being debugged in your browser, adding `XDEBUG_SESSION_START=VSCODE` as a URL parameter
