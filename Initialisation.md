```
apt -y update
apt -y upgrade
sudo add-apt-repository universe
apt -y install apache2 mysql-server software-properties-common certbot python3-certbot-dns-linode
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