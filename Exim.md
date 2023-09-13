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
Will also test, but just repeats messages from log if there is an error
```
echo "Test email" | mail -s "Test subject" workflow@inbox.askopi.co.uk
```
Link keys
```
sudo ln -s /etc/letsencrypt/live/askopi.co.uk/privkey.pem /etc/exim4/exim.key
sudo ln -s /etc/letsencrypt/live/askopi.co.uk/fullchain.pem /etc/exim4/exim.crt
```
An executable script file named /etc/letsencrypt/renewal-hooks/deploy/exim4.sh with the following two lines of content is restarting exim4 whenever a new certificate has been issued:
```
#!/bin/sh
systemctl restart exim4
```
