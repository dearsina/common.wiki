### Install software
All of this should already be installed if the initialisation process has been followed.
```
sudo apt-get -y update
sudo apt-get -y install software-properties-common
sudo add-apt-repository universe
sudo apt-get -y update
sudo apt-get -y install certbot python3-certbot-dns-linode
```

### Install SSL certificates
```
sudo certbot certonly --cert-name [INSERT DOMAIN HERE] --dns-linode --dns-linode-credentials /var/www/linode.ini -d "*.[INSERT DOMAIN HERE]" -d [INSERT DOMAIN HERE]
```
## Update Apache configuration files
### `000-default.conf`
Add the following to `000-default.conf`, it will rewrite all non SSL traffic to `https://`
```
RewriteEngine On
RewriteCond %{HTTP_HOST} ^(.*)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,NE,R=301]
```
### `000-default-le-ssl.conf`
Add the following to `000-default-le-ssl.conf`
```
	<Directory /var/www/html/>
		Options FollowSymLinks
		AllowOverride All
		Require all granted
	</Directory>
```
Add the following line to inside the `<VirtualHost>` tag in `000-default-le-ssl.conf` to [enable AllowEncodedSlashes](https://serverfault.com/a/1030051/527677). This will cause Apache to allow URLs with `%2F` and `%5C` in them, instead of throwing a 404.
```
AllowEncodedSlashes NoDecode
```


## Restart Apache
```
sudo systemctl restart apache2
```
