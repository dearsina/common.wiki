### Restart Apache2
```
sudo systemctl restart apache2
```
### Restart mySQL
```
sudo service mysql restart
```
### Task manager
```
sudo htop
```
### See what's installed
```
dpkg -l | grep "what I am looking for"
```
### See PHP threads running
```
ps ax | grep php
```
### RAM usage
```
free -h
```