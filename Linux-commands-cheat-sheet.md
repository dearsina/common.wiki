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
### See the command ran for a given pID
```
ps -o cmd fp <PID>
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
### Kill LibreOffice file locks
```
sudo lsof -u www-data | awk '/soffice.b/ {print $2}' | uniq | sudo xargs -r kill
```