To use PHPspy, run the following command
```
cd /var/www/tmp/phpspy && sudo ./phpspy -p PID
```

Alternatively, listen to everything:
```
sudo ./phpspy -P php --filter-negate='CronJob'
```
