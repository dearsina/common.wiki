To install:
```
sudo apt install exim4-base exim4-daemon-heavy

sudo update-exim4.conf
sudo service exim4 restart
exim -bt somebody@inbox.askopi.co.uk
```
To test an email being sent
```
exim -bh 40.107.18.94
HELO test
MAIL FROM: info@kycdd.co.za
RCPT TO: workflow@inbox.askopi.co.uk
```