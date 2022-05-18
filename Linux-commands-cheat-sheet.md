### Restart mySQL and Apache2
```
sudo service mysql restart
sudo systemctl restart apache2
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