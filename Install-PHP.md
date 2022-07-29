### Install PHP 7.4
Current supported version is 7.4.
```
sudo apt -y install php7.4
sudo apt -y install composer libapache2-mod-php php-mysql php-pear php-dev php-curl libcurl4-openssl-dev php-zip php-intl qpdf libmagickcore-6* php-imagick php-pear libyaml-dev php7.4-gd gnuplot
```
### Install YAML
```
pecl install yaml
cd /etc/php/7.4/apache2/
sudo echo "extension=yaml.so" >> php.ini
cd /etc/php/7.4/cli/
sudo echo "extension=yaml.so" >> php.ini
php -m | grep yaml
```