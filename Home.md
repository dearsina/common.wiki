Instructions for common tasks managing a Ubuntu 20+ LAMP server with PHP version 7.4.

Restart mySQL
```
sudo service mysql restart
```
Restart Apache2
```
sudo systemctl restart apache2
```
Restart WebSockets
```
sudo kill -9 $(sudo lsof -t -i:8080)
```