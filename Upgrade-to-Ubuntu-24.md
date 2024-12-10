Upgrade to Ubuntu 22
```
sudo apt update
sudo do-release-upgrade --allow-third-party

```
Ensure we have enough space to install Ubuntu 24
```
sudo apt-get clean
df -h
```
Install Ubuntu 24
```
sudo apt update
sudo do-release-upgrade --allow-third-party
```
Install a PHP repository that has PHP7.4, then re-install PHP7.4
```
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt -y install composer libapache2-mod-php7.4 php7.4-mysql php-pear php7.4-dev php7.4-curl libcurl4-openssl-dev php7.4-zip php7.4-intl qpdf libmagickcore-6* php7.4-imagick  libyaml-dev php7.4-gd php7.4-bcmath php-xml php7.4-xml gnuplot
 ```