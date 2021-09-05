## Initialise
Change user access for root
```
sudo mysql -u root -p
UPDATE mysql.user SET plugin='mysql_native_password' WHERE User='root';
FLUSH PRIVILEGES;
exit;
sudo service mysql restart
```
### Harden mySQL
```
sudo mysql_secure_installation
```

### Answer the following:
* Would you like to setup VALIDATE PASSWORD plugin? [Y/n]: n
* Set root password? [Y/n]: Y
* New password: [Enter root password]
* Re-enter new password: [Repeat root password]
* Remove anonymous users? [Y/n]: Y
* Disallow root login remotely? [Y/n]: Y
* Remove test database and access to it? [Y/n]:  Y
* Reload privilege tables now? [Y/n]:  Y

### Create `app` DB and `app` user with password
Create a strong password [here](https://passwordsgenerator.net/).
```
sudo mysql -u root -p
create database `app`;
create user 'app'@'localhost' identified by '[ENTER PASSWORD HERE]';
grant all privileges on app.* to 'app'@'localhost';
flush privileges;
exit;
```
### Re-install mySQL
In case you get stuck
```
sudo apt-get purge mysql-*
sudo rm -rf /etc/mysql /var/lib/mysql
sudo apt-get autoremove -y
sudo apt-get autoclean -y
sudo apt install mysql-server -y
```
## Create additional databases, give `app` user access
```
sudo mysql -u root -p
create database `[ENTER DB NAME HERE]`;
grant all privileges on [ENTER DB NAME HERE].* to 'app'@'localhost';
flush privileges;
exit;
```
## Allow for user app to create functions
```
sudo mysql -u root -p
SET GLOBAL log_bin_trust_function_creators = 1;
exit;
```

## Find mySQL error log locations
```
sudo mysql -u root -p -se "SHOW VARIABLES" | grep -e log_error -e general_log -e slow_query_log
```

## Log every single query
Not a great idea as it will take up a lot of space.
```
set global general_log = 'ON';
set global slow_query_log = 'ON';
```
And to turn off
```
set global general_log = 'OFF';
set global slow_query_log = 'OFF';
```

## If database corrupts or doesn't start
Set the following value in the `/etc/mysql/my.cnf` file:
```
innodb_force_recovery = 1
```
## Find any corrupted tables
```
sudo mysqlcheck -u root -p --all-databases
```

## Fix `--read only` error
```
SET GLOBAL read_only = OFF;
```