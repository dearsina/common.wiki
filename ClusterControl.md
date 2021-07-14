### Log in and run the below as root

Go to https://severalnines.com/download-clustercontrol-database-management-system and follow download instructions for section 1:
```
wget -O install-cc https://severalnines.com/scripts/install-cc?CHMbuIMptH4nf5JzEAIhVdueOreUqi7Gw_PKv9SFFjw,
sudo S9S_CMON_PASSWORD=l7kmNs8b S9S_ROOT_PASSWORD=ImkL2cwf ./install-cc
```

### Set up passwordless SSH to mySQL
```
ssh-keygen -t rsa
ssh-copy-id -i ~/.ssh/id_rsa [DOMAIN IP ADDRESS HERE]
```

### Change the bind-address in the /etc/mysql/my.cnf file and restart mySQL:
```
bind-address		= 127.0.0.1,[DOMAIN IP ADDRESS HERE]
sudo service mysql restart
```

### Go to and follow instructions to set up a cluster
```
[DOMAIN URL HERE]/clustercontrol/
```

### Uninstall
If you want to uninstall ClusterControl then run `install-cc --uninstall`.