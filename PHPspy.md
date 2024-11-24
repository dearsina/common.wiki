To use PHPspy, add the following line in the code somewhere to get the PID.
```
$this->log->info("sudo /var/www/tmp/phpspy -p " . getmypid()." -buffer=4000000", true);
```

Alternatively, listen to everything:
```
sudo ./phpspy -P php --filter-negate='CronJob'
```