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
open /var/www/ and create/edit file "linode.ini", inside it add your linode DNs key
```
cd /var/www/
sudo nano linode.ini
# Add the following:
# Linode API credentials used by Certbot
dns_linode_key = [YOUR_API_KEY]
```
Where to find the Linode key? = On your Linode account on the user profile look for [API Tokens], make sure to have full permissions for the token https://cloud.linode.com/profile/tokens.

### Make sure /var/www/linode.ini has permissions right
```
sudo chmod 600 /var/www/linode.ini
```
### Install SSL 
Install SSL using the linode-DNS method
```
sudo certbot certonly --cert-name [INSERT DOMAIN HERE] --dns-linode --dns-linode-credentials /var/www/linode.ini -d "*.[INSERT DOMAIN HERE]" -d [INSERT DOMAIN HERE]
```
### Error note:

When adding a certificate you might come across an error like this: 
```
IMPORTANT NOTES:
 - The following errors were reported by the server:

   Domain: kycdd.dev
   Type:   unauthorized
   Detail: No TXT record found at _acme-challenge.kycdd.dev

   Domain: kycdd.dev
   Type:   unauthorized
   Detail: No TXT record found at _acme-challenge.kycdd.dev

   To fix these errors, please make sure that your domain name was
   entered correctly and the DNS A/AAAA record(s) for that domain
   contain(s) the right IP address.
```
To resolve this, please double-check your DNS records and make sure they are pointing to the right server. do a ping or use online tools 

## Update SSL configuration
Update the following settings in `/etc/letsencrypt/options-ssl-apache.conf`
```
SSLProtocol             all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLCipherSuite		TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4
```
## Update Apache configuration files
### `000-default.conf`
Add the following to `/etc/apache2/sites-enabled/000-default.conf`, it will rewrite all non-SSL traffic to `https://`
```
RewriteEngine On
RewriteCond %{HTTP_HOST} ^(.*)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,NE,R=301]
```
### `000-default-le-ssl.conf`
Add the following to `/etc/apache2/sites-enabled/000-default-le-ssl.conf`
```
<IfModule mod_ssl.c>
    <VirtualHost *:443>
        ServerName [DOMAIN NAME]
        
        DocumentRoot /var/www/html
        
        <Directory /var/www/html/>
            Options FollowSymLinks
            AllowOverride All
            Require all granted
        </Directory>

        AllowEncodedSlashes NoDecode

        SSLEngine on
        SSLCertificateFile /etc/letsencrypt/live/[DOMAIN NAME]/fullchain.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/[DOMAIN NAME]/privkey.pem

        Include /etc/letsencrypt/options-ssl-apache.conf
    </VirtualHost>
</IfModule>
```
## Enable auto-renew
Enable auto-renew so that the SSL certificate never expires. First, open the crontab as root.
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
Double-check if certbot is installed and run the request certificate command 
```
sudo apt-get install python3-certbot-dns-linode
```
Request the certificate, state the correct domain to pull the certificate from the Linode records
```
sudo certbot certonly
```
## Restart Apache
```
sudo systemctl restart apache2
```
