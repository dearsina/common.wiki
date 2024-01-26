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
# grant FILE ON app.* to 'app'@'localhost'; ~ Depreciated 

```
Use This
```
GRANT FILE ON *.* TO 'app'@'localhost';
flush privileges;
exit;
```
### Reset Root password: or any user 
```
mysql -u root -p
SELECT user,plugin,host FROM mysql.user WHERE user = 'root';
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'ENTER_NEW_PASSWORD';
FLUSH PRIVILEGES;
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
grant all privileges on `[ENTER DB NAME HERE]`.* to 'app'@'localhost';
grant FILE on *.* to 'app'@'localhost';
flush privileges;
exit;
```
## Allow for user app to create functions
```
sudo mysql -u root -p
SET GLOBAL log_bin_trust_function_creators = 1;
exit;
```

## Erase old binary logs
```
PURGE BINARY LOGS BEFORE DATE(NOW() - INTERVAL 3 DAY) + INTERVAL 0 SECOND;
```
This will erase all binary logs before midnight 3 days ago.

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

## Edits to the mySQL config file
Set the following values in the `/etc/mysql/mysql.cnf` file:
```
# Set to 1 to check for table corruption if server doesn't start up
innodb_force_recovery = 0

# Solve “MySQL server is running with the –secure-file-priv” error
# when trying to export a file using SELECT * INTO OUTFILE
secure_file_priv=""

# To prevent the logs from filling up the server
# expire_logs_days is depreciated, using seconds instead
# Setting the logs to expire after 3 x 86400 seconds (3 days)
binlog_expire_logs_seconds = 259200

# To prevent "waiting for handler commit" issues
# https://stackoverflow.com/questions/72029457/mysql-waiting-for-handler-commit
replica_parallel_workers = 1
```

## Find any corrupted tables
```
sudo mysqlcheck -u root -p --all-databases
```

## Fix `--read only` error
```
SET GLOBAL read_only = OFF;
```

## Create pseudo-random UUIDs
The first four characters of this UUID value comes from the MD5 hash of the concatenation of the current year and week number. This value is, of course, static over a week. The remaining of the UUID value comes from the MD5 of a random value and the current time at a precision of 1us. The third field is prefixed with a “4” to indicate it is a version 4 UUID type. There are 65536 possible prefixes so, during a week, only 1/65536 of the table rows are required in the memory to avoid a read IOP upon insertion. That’s much easier to manage than mySQLs `UUID()` function output.
```
drop function if exists f_new_uuid; 
delimiter ;;
CREATE FUNCTION `f_new_uuid`() RETURNS char(36)
    DETERMINISTIC
BEGIN
    DECLARE cNewUUID char(36);
    DECLARE cMd5Val char(32);
 
 
    set cMd5Val = md5(concat(rand(),now(6)));
    set cNewUUID = concat(left(md5(concat(year(now()),week(now()))),4),left(cMd5Val,4),'-',
        mid(cMd5Val,5,4),'-4',mid(cMd5Val,9,3),'-',mid(cMd5Val,13,4),'-',mid(cMd5Val,17,12));
 
    RETURN cNewUUID;
END;;
delimiter ;
```
Taken from [this](https://www.percona.com/blog/2019/11/22/uuids-are-popular-but-bad-for-performance-lets-discuss/) website.