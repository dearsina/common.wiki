## Install
Install Swoole.

Ubuntu 22+:
```
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:openswoole/ppa -y
sudo apt install -y php7.4-openswoole
```
If that fails, try PECL:
```
sudo wget http://pear.php.net/go-pear.phar
sudo php go-pear.phar
sudo pecl install openswoole-22.0.0
```
Say yes to all the options except Postgres. - 
```
enable sockets supports? [no] : yes
enable openssl support? [no] : yes
enable http2 support? [no] : yes
enable mysqlnd support? [no] : yes
enable json support? [no] : yes
enable curl support? [no] : yes
enable postgres support? [no] : no
```
### DEPRECATED
- Go to the PHP folder, most probably `/etc/php/7.4/cli/` and add `extension=swoole.so` to the `php.ini` file, then check that the Swoole extension has been enabled:
```
cd /etc/php/7.4/cli/
sudo echo "extension=swoole.so" >> php.ini
php -m | grep swoole   
```
#NEW PHP 8.1
- Go to the PHP folder, most probably `/etc/php/8.1/cli/` and add `extension=swoole.so` to the `php.ini` file, then check that the Swoole extension has been enabled:
```
cd /etc/php/8.1/cli/
sudo echo "extension=swoole.so" >> php.ini
php -m | grep swoole   

``` 
Some Linux distributions like Debian or Ubuntu use the PHP `mods-available` to load PHP extensions, in this case you can use `phpenmod` to enable Swoole. Follow the commands below to get Swoole enabled on PHP 7.4.

First, create a Swoole extension PHP ini file, letting PHP know which modules to load, then enable the Swoole PHP extension only on CLI mode, and check if the Swoole extension has been enabled:
```
sudo bash -c "cat > /etc/php/7.4/mods-available/swoole.ini << EOF
; Configuration for Swoole
; priority=25
extension=swoole
EOF"
sudo phpenmod -s cli swoole
php -m | grep swoole
```
## Ensure WebSockets Server is always on
Open the crontab:
```
export EDITOR=nano && sudo crontab -e
```
Enter the following line on a new line in the crontab
```
* * * * * php -r 'require "/var/www/html/app/settings.php";$instance = new \App\Common\CronJob\CronJob();$instance->runScheduled();'  1>> /var/log/cron_jobs.log 2>&1
```
Save and exit (`Ctrl + X`).
### Kill the WebSockets Server
At times, the server will act up and not accept any new connections. To identify and kill it, run the following command:
```
sudo netstat -anp|grep 8080
```
You will get an answer like this:
```
tcp        0      0 127.0.0.1:8080          0.0.0.0:*               LISTEN      3924043/php
```
Alternatively, you can run the following command to get more detail about the process:
```
sudo netstat -anp | grep ':8080' | grep -v 'ESTABLISHED -' | awk '{print $7}' | cut -d'/' -f1 | uniq | xargs -I {} ps -o pid,lstart,cmd -p {}
```
Find the PID, which in the example above is `3924043`, and kill the process:
```
sudo kill -9 3924043
```
This will trigger a restart of the cronjob job and the server should bounce back. If there are many PIDs, and you need to kill them all, run:
```
sudo netstat -anp | grep ':8080' | grep -v 'ESTABLISHED -' | awk '{print $7}' | cut -d'/' -f1 | uniq | xargs -I {} sudo kill -9 {}
```
A one-line way of killing:
```
sudo kill -9 $(sudo lsof -t -i:8080)
```
Checking how many connections the server has running:
```
sudo ss -tnp '( sport = :8080 or dport = :8080 )' | grep apache2 | wc -l
```

## WebSockets on port 443
Ensure the required Apache modules are enabled:
```
sudo a2enmod ssl
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
sudo systemctl restart apache2
```

Create a separate VirtualHost *:443, which is only relevant for requests to the ws subdomain. Websockets requests need to have their own section so that there is a section dedicated to https, otherwise we get a 500 error.
```
<VirtualHost *:443>
	ServerAdmin [EMAIL]
	ServerName ws.[DOMAIN]
	DocumentRoot /var/www/html

	ErrorLog ${APACHE_LOG_DIR}/error_ws.log
	CustomLog ${APACHE_LOG_DIR}/access_ws.log combined

	SSLCertificateFile /etc/letsencrypt/live/[DOMAIN]/fullchain.pem
	SSLCertificateKeyFile /etc/letsencrypt/live/[DOMAIN]/privkey.pem
	Include /etc/letsencrypt/options-ssl-apache.conf
	AllowEncodedSlashes NoDecode

	# Enable SSL Proxy Engine
	SSLEngine On
	SSLProxyEngine On
	SSLProxyVerify none
	# Either one of these being off is sufficient, but we're including both just in case
	SSLProxyCheckPeerCN off
	SSLProxyCheckPeerName off

	# Ensure this is a WebSocket connection
	RewriteEngine On
	RewriteCond %{REQUEST_SCHEME} ^wss$ [NC]  # Check for wss scheme
	RewriteCond %{HTTP:Upgrade} =websocket [NC]  # Check for Upgrade header
	RewriteRule ^(.*)$ wss://localhost:8080/$1 [P,L]

	# Proxy WebSocket requests
	ProxyPass "/" "wss://localhost:8080/"
	ProxyPassReverse "/" "wss://localhost:8080/"
	# ProxyPass cannot be filtered for subdomains, only paths after the domain
</VirtualHost>
```