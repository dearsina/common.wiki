### Install PHP 7.4 ~ Not Maintained anymore
Current supported version is 7.4.
```
sudo apt -y install php7.4
sudo apt -y install composer libapache2-mod-php7.4 php7.4-mysql php-pear php7.4-dev php7.4-curl libcurl4-openssl-dev php7.4-zip php7.4-intl qpdf libmagickcore-6* php7.4-imagick  libyaml-dev php7.4-gd php7.4-bcmath gnuplot
```
### Install latest PHP version [or specify sudo apt install php8.1] 
```
sudo apt update
sudo apt install PHP
sudo apt -y --dry-run install composer libapache2-mod-php php-mysql php-pear php-dev php-curl libcurl4-openssl-dev php-zip php-intl qpdf libmagickcore-6* php-imagick php-pear libyaml-dev php8.1-gd gnuplot
php -v #Check PHP version installed
```
### Install YAML ~ PHP 7.4 Only
```
pecl install yaml
cd /etc/php/7.4/apache2/
sudo echo "extension=yaml.so" >> php.ini
cd /etc/php/7.4/cli/
sudo echo "extension=yaml.so" >> php.ini
php -m | grep yaml

```
### Installing YAML (PHP 8.1+) 
```
sudo apt install php-yaml
sudo nano /etc/php/8.1/cli/php.ini
sudo nano /etc/php/8.1/apache2/php.ini
sudo systemctl restart apache2
php -m | grep yaml
```
### Composer
Install the following packages:
```
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/dearsina/common.git"
    },
    {
      "type": "vcs",
      "url": "https://github.com/dearsina/ui.git"
    }
  ],
  "require": {
    "psr/log": "^1.1",
    "vlucas/phpdotenv": "4.*",
    "swiftmailer/swiftmailer": "^6.2",
    "peppeocchi/php-cron-scheduler": "3.*",
    "pelago/emogrifier": "*",
    "egulias/email-validator": "^2.1",
    "aws/aws-sdk-php": "*",
    "ramsey/uuid": "^4.0",
    "google/recaptcha": "^1.2",
    "erusev/parsedown": "^1.7",
    "hanneskod/classtools": "^1.2",
    "dearsina/common": "dev-master",
    "dearsina/ui": "dev-master",
    "box/spout": "^3.3",
    "microsoft/azure-storage-blob": "*",
    "microsoft/azure-storage-table": "*",
    "microsoft/azure-storage-queue": "*",
    "microsoft/azure-storage-file": "*",
    "ext-mysqli": "*",
    "ext-sodium": "*",
    "ext-dom": "*",
    "ext-libxml": "*",
    "ext-json": "*",
    "ext-openssl": "*",
    "ext-yaml": "*",
    "ext-fileinfo": "*",
    "ext-imagick": "*",
    "knplabs/knp-snappy": "^1.2",
    "contao/imagine-svg": "^1.0",
    "mossadal/math-parser": "^1.3",
    "yidas/google-maps-services": "^1.0",
    "mikehaertl/php-pdftk": "^0.10.0",
    "phpoffice/phpspreadsheet": "^1.18",
    "cebe/php-openapi": "^1.5",
    "enshrined/svg-sanitize": "^0.14.0",
    "whichbrowser/parser": "^2.1",
    "dsiddharth2/php-zxing": "^1.0",
    "mhauri/base45": "^0.1.1",
    "spomky-labs/cbor-php": "^2.0",
    "xeroapi/xero-php-oauth2": "^2.8",
    "khanamiryan/qrcode-detector-decoder": "1.0.5.2",
    "league/color-extractor": "^0.3.2",
    "chillerlan/php-qrcode": "^4.3",
    "smalot/pdfparser": "^2.2",
    "league/oauth2-google": "^4.0",
    "google/apiclient": "^2.12.1",
    "thenetworg/oauth2-azure": "^2.1",
    "microsoft/microsoft-graph": "^1.73",
    "zf1/zend-pdf": "^1.12",
    "defuse/php-encryption": "^2.3",
    "nullpunkt/lz-string-php": "^1.3",
    "http-interop/http-factory-guzzle": "^1.2",
    "guzzlehttp/guzzle": "^7.5",
    "spomky-labs/otphp": "10.0.3",
    "twilio/sdk": "^6.42",
    "ext-curl": "*",
    "ext-mbstring": "*",
    "ext-zip": "*"
  },
  "scripts": {
    "pre-autoload-dump": "Google\\Task\\Composer::cleanup"
  },
  "extra": {
    "google/apiclient-services": [
      "Drive",
      "Gmail"
    ]
  },
  "autoload": {
    "psr-4": {
      "App\\": "app/",
      "API\\": "api/",
    }
  }
}
