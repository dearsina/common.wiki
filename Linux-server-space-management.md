### How much space is left on the drive
```
df -h
```
The list of filesystems includes your physical hard drive, as well as virtual hard drives:

* **/dev/sda2** – This is your physical hard drive. It may be listed as /sda1, /sda0, or you may even have more than one. /dev stands for device.
* **udev** – This is a virtual directory for the /dev directory. This is part of the Linux operating system.
* **tmpfs** – You may have several of these. These are used by /run and other Linux processes as temporary filesystems for running the operating system. For example, the tmpfs /run/lock is used to create lockfiles. These are the files that prevent multiple users from changing the same file at the same time.

### Get just the size of a file
```
wc -c filename.ext | awk '{print $1}'
```

### See where space is taken
```
sudo du --max-depth=5 --human-readable / | sort --human-numeric-sort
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
sudo lsof / | grep deleted | awk '{ print $2 }' | sudo xargs kill -9
```

### Create a buffer file
Buffer files are useful in cases where the mySQL binary log becomes so big it becomes impossible to restart mySQL to remove the logs.
```
fallocate -l 500M /var/www/tmp/Buffer
```

### Delete all UUID files in a folder
Deletes all files where the entire filename is a UUID.
```
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}.*' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/csv_output_[0-9]+' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/output_[0-9]+.[a-z]+' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/input_[0-9]+.[a-z]+' -exec rm {} +
sudo find . -maxdepth 1 -type f -regextype posix-extended -regex '.*/xfa_pdf_conversion_.*' -exec rm {} +
```
## Erase all binary logs
```
PURGE BINARY LOGS BEFORE NOW();
```