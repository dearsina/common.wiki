To enable management of cron jobs from the UI, open the cron tab
```
export EDITOR=nano && sudo crontab -e
```
Add the following line
```
* * * * * php -r 'require "/var/www/html/app/settings.php";$instance = new \App\Common\CronJob\CronJob();$instance->runScheduled();'  1>> /var/log/cron_jobs.log 2>&1
```