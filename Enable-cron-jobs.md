To enable management of cron jobs from the UI, ensure the following line is added to the 
```
* * * * * php -r 'require "/var/www/html/app/settings.php";$instance = new \App\Common\CronJob\CronJob();$instance->runScheduled();'  1>> /var/log/cron_jobs.log 2>&1
```