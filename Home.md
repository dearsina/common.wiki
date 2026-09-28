Instructions for common tasks managing a Ubuntu 20+ LAMP server with PHP version 7.4.

Restart mySQL
```
sudo service mysql restart
```
Restart Apache2 + FPM
```
sudo systemctl restart apache2
sudo systemctl restart php8.5-fpm
```
Restart WebSockets
```
# Brutal
sudo kill -9 $(sudo lsof -t -i:8080)

# Gentler
pid=$(sudo cat /var/run/swoole-ws.pid)
sudo ps -fp "$pid"
sudo kill -TERM "$pid"
```
Delete temporary files
```
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}.*' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/csv_output_[0-9]+' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/output_[0-9]+.[a-z]+' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/input_[0-9]+.[a-z]+' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/xfa_pdf_conversion_.*' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/.*?Letter.*' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/[0-9]+$' -exec rm {} +


```
Watch the number of users currently logged in
```
watch -n 2 "curl -sk -H 'Host: kycdd.co.za' https://127.0.0.1/server-status?auto | egrep 'BusyWorkers|IdleWorkers|ReqPerSec|DurationPerReq'"
```
Static value
```
 sudo netstat -an | grep :443 | grep ESTABLISHED | wc -l
```
Toggle Xdebug *off*
```
sudo phpdismod xdebug
sudo systemctl restart php8.5-fpm
```
Toggle Xdebug *on*
```
sudo phpenmod xdebug
sudo systemctl restart php8.5-fpm
```
Check if it's enabled
```
php -m | grep xdebug
```
Listen to the queue
```
watch -n 1 'ss -xln | grep -F /run/php/php8.5-fpm.sock'
```
See locks
```
sudo lslocks -u -o PID,COMMAND,TYPE,MODE,BLOCKER,PATH |
  grep -E '(^ *PID|php)'
```
See slow log
```
sudo tail -n 120 /var/www/tmp/php8.5-fpm-www-slow.log
```
See error log
```
sudo tail -n120 -f /var/www/tmp/php8.5-fpm-app-error.log
```