### Install
Install Swoole.
```
sudo pecl install swoole
```
Say yes to all the options.
```
enable sockets supports? [no] : yes
enable openssl support? [no] : yes
enable http2 support? [no] : yes
enable mysqlnd support? [no] : yes
enable json support? [no] : yes
enable curl support? [no] : yes
```
Go to the PHP folder, most probably `/etc/php/7.4/cli/` and add `extension=swoole.so` to the `php.ini` file, then check that the Swoole extension has been enabled:
```
cd /etc/php/7.4/cli/
sudo echo "extension=swoole.so" >> php.ini
php -m | grep swoole   
```
Some Linux distributions like Debian or Ubuntu use the PHP `mods-available` to load PHP extensions, in this case you can use `phpenmod` to enable Swoole. Follow the commands below to get Swoole enabled on PHP 7.4.

First, create a Swoole extension PHP ini file, letting PHP know which modules to load
```
$ sudo bash -c "cat > /etc/php/<PHP_VERSION>/mods-available/swoole.ini << EOF
; Configuration for Swoole
; priority=25
extension=swoole
EOF"
```
Then, enable the Swoole PHP extension only on CLI mode, and check if the Swoole extension has been enabled
```
sudo phpenmod -s cli swoole
php -m | grep swoole
```