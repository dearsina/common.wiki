### Update
```
sudo apt -y update
sudo apt -y upgrade
sudo add-apt-repository universe
```
### Install LAMP
```
sudo apt -y install apache2 mysql-server software-properties-common certbot python3-certbot-dns-linode
```
### Set up the firewall, allow OpenSSH, turn on SSL, open Apache ports (80, 443), WebSockets port (4043)
```
sudo ufw allow OpenSSH
sudo ufw allow in "Apache Full"
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
sudo ufw allow 4043
sudo ufw enable
sudo a2enmod rewrite
sudo a2enmod ssl
```
### Install SSL certificates
```
certbot certonly --cert-name [INSERT DOMAIN HERE] --dns-linode --dns-linode-credentials /var/www/linode.ini -d "*.[INSERT DOMAIN HERE]" -d [INSERT DOMAIN HERE]
```