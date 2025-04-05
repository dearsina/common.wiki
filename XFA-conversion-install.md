Run the following
```
sudo apt update
sudo apt upgrade
sudo apt install winbind xvfb scrot xdotool imagemagick img2pdf x11-utils x11-xserver-utils -y
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install gnuplot gnuplot-qt libgd3 libgphoto2-6t64 libwine php7.4-gd
sudo apt install aptitude
sudo aptitude install libgd3:i386
sudo apt install wine winetricks wine32
```

Set up an environment for www-data
```
sudo mkdir /home/www-data
sudo chown www-data /home/www-data
echo "www-data ALL=(ALL) NOPASSWD: /bin/kill" | sudo tee /etc/sudoers.d/www-data
sudo chmod 440 /etc/sudoers.d/www-data

sudo -u www-data -H bash
export WINEPREFIX=/home/www-data/.wine32
export WINEARCH=win32
wineboot
HOME=/home/www-data/ WINEPREFIX=~/.wine32 winetricks --unattended msxml6 vcrun2008
```

To test, again as www-data
```
sudo -u www-data WINEPREFIX=/home/www-data/.wine32 wine "/home/www-data/.wine32/drive_c/Program Files/Adobe/Reader 11.0/Reader/AcroRd32.exe" 2>&1 &
