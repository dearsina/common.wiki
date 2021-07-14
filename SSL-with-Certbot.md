## Install
### Software
All of this should already be installed if the initialisation process has been followed.
```
sudo apt-get -y update
sudo apt-get -y install software-properties-common
sudo add-apt-repository universe
sudo apt-get -y update
sudo apt-get -y install certbot python3-certbot-dns-linode
```
### SSL certificates
```
sudo certbot certonly --cert-name [INSERT DOMAIN HERE] --dns-linode --dns-linode-credentials /var/www/linode.ini -d "*.[INSERT DOMAIN HERE]" -d [INSERT DOMAIN HERE]
```
## Update Apache configuration files
### `000-default.conf`
Add the following to `/etc/apache2/sites-enabled/000-default.conf`, it will rewrite all non SSL traffic to `https://`
```
RewriteEngine On
RewriteCond %{HTTP_HOST} ^(.*)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,NE,R=301]
```
### `000-default-le-ssl.conf`
Add the following to `/etc/apache2/sites-enabled/000-default-le-ssl.conf`
```
	<Directory /var/www/html/>
		Options FollowSymLinks
		AllowOverride All
		Require all granted
	</Directory>
```
Add the following line to inside the `<VirtualHost>` tag in `/etc/apache2/sites-enabled/000-default-le-ssl.conf` to [enable AllowEncodedSlashes](https://serverfault.com/a/1030051/527677). This will cause Apache to allow URLs with `%2F` and `%5C` in them, instead of throwing a 404.
```
AllowEncodedSlashes NoDecode
```
## Enable auto-renew
Enable auto-renew so that the SSL certificate never expires. First, ppen the crontab as root.
```
export EDITOR=nano && sudo crontab -e
```
Then add the following line to the crontab
```
30 3 * * 0 PATH=/usr/local/bin:/bin && cd /etc/letsencrypt/ && date >> /var/log/certbot-renew.cronlog && certbot renew >> /var/log/certbot-renew.cronlog 2>&1 && /etc/init.d/apache2 restart >> /var/log/certbot-renew.cronlog 2>&1
```
Explanation
```
30 3 * * 0		                                            # At 03:30 on Sunday
PATH=/usr/local/bin:/bin                                            # Set the PATH variable, as it's not set when running a cron job
cd /etc/letsencrypt/                                                # Go the relevant folder
date >> /var/log/certbot-renew.cronlog                              # Store the date in the log
certbot renew >> /var/log/certbot-renew.cronlog 2>&1                # Renew the SSL certificate, log everything
/etc/init.d/apache2 restart >> /var/log/certbot-renew.cronlog 2>&1  # Restart apache, log everything
```
## Restart Apache
```
sudo systemctl restart apache2
```
