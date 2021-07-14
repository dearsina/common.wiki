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
### Install everything else
Follow the below pages to install the different components
* [SSL](https://github.com/dearsina/common/wiki/SSL-with-Certbot)
* [mySQL](https://github.com/dearsina/common/wiki/mySQL)