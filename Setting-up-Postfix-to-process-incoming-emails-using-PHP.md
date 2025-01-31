## Install
To install Postfix you will need to run the following commands:
```
sudo apt-get install postfix
sudo apt install postfix-pcre
```
The first line installs base Postfix, the second installs a plugin required for the rest of the system to work.
## General Setup
Make sure that the following lines are setup as per below in ``main.cf``
```
myhostname = sitename.host.com
myorigin = /etc/mailname
mydomain = sitename.com
mydestination = $myhostname, localhost.$mydomain, mail.$mydomain, localhost, $mydomain
relayhost =
```
## Filtering Emails
Add the following line into ``main.cf``
```
virtual_alias_maps = hash:/etc/postfix/virtual
virtual_mailbox_domains = pcre:/etc/postfix/vdomains
virtual_mailbox_maps = pcre:/etc/postfix/vmailbox
```

Edit the following settings inside of main.cf to reflect the below:
```
smtpd_relay_restrictions =
	check_recipient_access hash:/etc/postfix/recipient_access
    permit_mynetworks,
    permit_sasl_authenticated,
    defer_unauth_destination,
    permit
recipient_delimiter = +forwarded
local_recipient_maps =
```

Create the following files:
```
sudo touch /etc/postfix/recipient_access
sudo touch /etc/postfix/virtual
sudo touch /etc/postfix/vdomains
sudo touch /etc/postfix/vmailbox
```
Inside of ``recipient_access`` add the following content:
```
# Allow dor@kycdd.co.uk to be delivered normally
user@example.com OK

# Redirect all other emails to dor@kycdd.co.uk
@example.com REDIRECT user@example.com
```

Inside of ``virtual`` add the following line for a catch all:
```
# Catch All
@example.com user
```

Inside of ``vdomains`` add the following to make sure that all subdomains are accepted to be processed:
```
/@((\w[\w\-]*)\.)+example\.com/ OK
```

Inside of ``vmailbox`` add the following to make sure that all subdomains are processed by a mailbox
```
/@((\w[\w\-]*)\.)+example\.com/ vmail
```

Run the following code to make sure that ``virtual`` is mapped correctly:
```
sudo postmap /etc/postfix/virtual
```
## Processing emails with PHP
In master.cf add the following lines:
```
maildrop  unix  -       n       n       -       -       pipe
  flags=Rq   user=systemUser argv=/usr/bin/php /path/to/script/php
```
The above snippet describes how the system show to treat emails once they hit a mailbox.

In main.cf ensure that the following settings have configured to reflect the same as the below:
```
mailbox_command = /usr/bin/procmail
virtual_transport = maildrop
```
The ``mailbox_command`` ensures that all incoming mail gets processed as a normal email so that it doesn't override any other required behaviours

The ``virtual_transport`` ensures that mail is delivered using the maildrop functionality which will allow the piped script inside of the 
## Final steps

After going through the above steps ensure that you restart the Postfix as otherwise the changes that were implemented would not reflect:
```
sudo systemctl reload postfix
```

## Monitoring
Errors and general logs are kept in ``/var/log/mail.err`` and ``/var/log/mail.log`` respectively

---
#PHP #Postfix #Linux #ServerManagement #Mailbox


