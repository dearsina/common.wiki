```
apt -y update
apt -y upgrade
apt -y install apache2 mysql-server
sudo ufw allow OpenSSH
sudo ufw allow in "Apache Full"
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
sudo ufw allow 4043
sudo ufw enable
sudo a2enmod rewrite
sudo a2enmod ssl
sudo apt-get -y update
sudo apt-get -y install software-properties-common
sudo add-apt-repository universe
sudo apt-get -y update
sudo apt-get -y install certbot python3-certbot-dns-linode
```