To use PHPspy, add the following line in the code somewhere to get the PID.
```
$this->log->info("sudo /var/www/tmp/phpspy -p " . getmypid(), true);
```