# If installing on cloned environment that was previously on 7.5
### Update the domain in all the relevant places
1. Apache2 config files
2. `.htaccess` file
3. Update the certificates
4. Update Linode domain registration details to the new IP address
# Install the PHP 8.5 and all its extensions
```
sudo apt install -y php8.5 php8.5-bcmath php8.5-cli php8.5-common php8.5-curl php8.5-dev php8.5-fpm php8.5-gd php8.5-imagick php8.5-intl php8.5-mbstring php8.5-mysql php8.5-readline php8.5-xdebug php8.5-xml php8.5-zip php8.5-swoole php8.5-yaml libapache2-mod-php8.5 php8.5-http
```
 
## Disable old modules for Apache
```
sudo a2dismod php7.4
sudo a2dismod mpm_prefork
sudo a2dismod mpm_worker
```

## Enable relevant extensions
```
sudo a2enmod mpm_event proxy_fcgi setenvif 
sudo a2enconf php8.5-fpm
```

## Update mpm event
Open the following file
```
/etc/apache2/mods-available/mpm_event.conf
```

Update the following settings to reflect this:
```
StartServers             4
MinSpareThreads         75
MaxSpareThreads        250
ThreadLimit             64
ThreadsPerChild         64
ServerLimit             64
MaxRequestWorkers     4096
MaxConnectionsPerChild   0
```
## php.ini updates
#### Updates to /etc/php/8.5/apache2/php.ini
These fields were previously customised:
```
; Default has no functions disabled
disable_functions = pcntl_alarm,pcntl_fork,pcntl_waitpid,pcntl_wait,pcntl_wifexited,pcntl_wifstopped,pcntl_wifsignaled,pcntl_wifcontinued,pcntl_wexitstatus,pcntl_wtermsig,pcntl_wstopsig,pcntl_signal,pcntl_signal_get_handler,pcntl_signal_dispatch,pcntl_get_last_error,pcntl_strerror,pcntl_sigprocmask,pcntl_sigwaitinfo,pcntl_sigtimedwait,pcntl_exec,pcntl_getpriority,pcntl_setpriority,pcntl_async_signals,pcntl_unshare,

; Default is 8M, uploaded to 20M from 2021, then uppped to 30M in 2025
post_max_size = 30M

; Increased from default 2M
upload_max_filesize = 30M

; Changed from default /tmp
sys_temp_dir = "/var/www/tmp"

; Made active
session.cookie_secure = 1

: Made active
session.cookie_httponly = 1

; Effectively disabled
session.gc_probability = 0

; No default on 8.5
session.sid_length = 26
session.sid_bits_per_character = 5

```

These extensions are explicitly made active in the .ini file
```
extension=yaml.so
extension=raphf
extension=propro
extension=http.so
```

#### Updates to CLI, /etc/php/8.5/cli/php.ini
These are the custom values for CLI
```
; Defualt is -1 (Effective disable) memory_limit is set to 1G in settings.php
max_memory_limit = 1G

; Default error_reporting = E_ALL & ~E_DEPRECATED
; Overridden in settings.php
error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT

; Default value in 7.4, no default in 8.5
log_errors_max_len = 1024
report_memleaks = On
mysqli.reconnect = Off
session.sid_length = 26
session.sid_bits_per_character = 5

; Default value is On
register_argc_argv = Off

; Default is 8M, then uppped to 30M in 2025
post_max_size = 30M

; Changed from default /tmp
sys_temp_dir = "/var/www/tmp"

; Increased from default 2M
upload_max_filesize = 30M
```

These extensions are explicitly made active in the .ini file
```
extension=yaml.so
extension=raphf
extension=propro
extension=http.so
```
#### Updates to FPM; /etc/php/8.5/fpm/php.ini
For the FPM .ini copy the changes that were made to the Apache2 .ini file

Include the following changes as well:
```
request_terminate_timeout = 120s
pm.status_path = /fpm-status
```

Update the FPM config
edit the file at `/etc/php/8.5/fpm/pool.d/www.conf`

Update/add the following: 
```
pm = dynamic
pm.max_children = 200
pm.start_servers = 20
pm.min_spare_servers = 20
pm.max_spare_servers = 60
pm.max_requests = 1000
```
## Restart everything
```
sudo systemctl restart apache2
sudo systemctl restart php8.5-fpm
```

Ensure that all the files have been updated. Start by manually updating the main project

## Run composer update (this includes the UI and Common packages)
`composer -vv`

## If there are issues PHP-FPM check the following
1. Which user PHP-FPM is running under -> Change the FPM user to match the once previously used for apache2
2. Permissions for /var/lib/php/sessions -> Change the permissions and ownership to match the user that is used for FPM

## After updates verify that there are no issues with the following
1. Uploads to Azure
2. Uploads to S3 and the S3 like services
3. Document generation
4. Web sockets