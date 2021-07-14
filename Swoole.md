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
Find CLI php.ini
```
php -i | grep php.ini 
```
Go to the folder, most probably `/etc/php/7.4/cli/` and add `extension=swoole.so` to the `php.ini` file
```
cd /etc/php/7.4/cli/
sudo echo "extension=swoole.so" >> php.ini
```
Check that the Swoole extension has been enabled
```
php -m | grep swoole   
```