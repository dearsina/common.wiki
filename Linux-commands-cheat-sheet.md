### Restart Apache2
```
sudo systemctl restart apache2
```
### Find faults with Apache2 config
```
sudo apache2ctl configtest
```
or look in the logs to find lines related to Apache2
```
sudo journalctl -u apache2 -f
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
### See how long a thread has been running for
```
ps -p <PID> -o etime
```
### RAM usage
```
free -h
```
### Kill LibreOffice file locks
```
sudo lsof -u www-data | awk '/soffice.b/ {print $2}' | uniq | sudo xargs -r kill
```
### Duplicate small files across servers, like the vendor folder
```
cd /var/www
sudo tar -czf vendor.tar.gz vendor
```
on the recipient server
```
cd /var/www
tar -xzf vendor.tar.gz
```