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