### See where space is taken
```
sudo du --max-depth=2 --human-readable / | sort --human-numeric-sort
```

### Use NCDU, visual GUI
```
sudo apt-get install ncdu
sudo ncdu /
```

### The journal
See how much space the journal (`/var/log/journal` folder) is taking:
```
sudo journalctl --disk-usage
```

If too much, shrink journal by following these instructions: [https://unix.stackexchange.com/a/130802](https://unix.stackexchange.com/a/130802) or run the following command:

```
sudo journalctl --vacuum-size=64MB
```

### Restart so syslog files are properly removed
```
systemctl restart rsyslog
```

### 50 biggest dirs
```
du -Sh | sort -rh | head -50
```
 
### 50 biggest files
```
find -type f -exec du -Sh {} + | sort -rh | head -n 5
```

### See files deleted but still stuck in system because process is not ended
```
sudo lsof / | grep deleted
```

### Kill all jobs hold files (not sure if this is a good idea)
```
sudo lsof / | grep deleted | awk ’{ print $2 }’ | xargs kill -9
```