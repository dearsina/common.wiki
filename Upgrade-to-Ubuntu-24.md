Upgrade to Ubuntu 22
```
sudo apt update
sudo apt install update-manager-core
sudo apt upgrade -y

# The above command may require a reboot, in which case:
sudo reboot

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
sudo apt remove php*
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt -y install composer libapache2-mod-php7.4 php7.4-mysql php-pear php7.4-dev php7.4-curl libcurl4-openssl-dev php7.4-zip php7.4-intl qpdf libmagickcore-6* php7.4-imagick  libyaml-dev php7.4-gd php7.4-bcmath php-xml php7.4-xml php7.4-mbstring gnuplot
 ```

Check the php7.4 is being used as default for CLI & apache
```
# apache
sudo a2enmod php7.4
systemctl restart apache2

# cli
sudo update-alternatives --config php
```

Downgrade to GCC12 (from 14) so that Swoole will compile without issue:
```
sudo apt remove gcc -y
sudo apt autoremove -y
sudo apt install gcc-12 g++-12 -y
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 14
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 12
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-14 14
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-12 12
```
Install Swoole
```
cd /tmp
git clone https://github.com/swoole/swoole-src.git
cd swoole-src
git checkout v4.7.0
phpize
./configure --with-php-config=/usr/bin/php-config${i} --with-openssl-dir=$(openssl version -d | cut -d' ' -f 2) --enable-openssl
make
sudo make install
```
Check if ImageMagick works fine:
```
convert --version
```
if ImageMagick is giving issues, make sure you're running the latest version of ImageMagick by running the following command to force the system to use the new versions of ImageMagic:
```
for f in /usr/local/bin/*; do
  [ -f "/usr/bin/$(basename "$f")" ] && sudo mv "$f" "$f-old"
done
hash -r
```
Alternatively, update image package links:
```
sudo ln -s /usr/lib/x86_64-linux-gnu/libwebp.so.7 /usr/lib/x86_64-linux-gnu/libwebp.so.6
sudo ln -s /usr/lib/x86_64-linux-gnu/libIlmImf-2_5.so.25 /usr/lib/x86_64-linux-gnu/libIlmImf-2_3.so.24
sudo ln -s /usr/lib/x86_64-linux-gnu/libx265.so.199 /usr/lib/x86_64-linux-gnu/libx265.so.179
sudo ldconfig
```