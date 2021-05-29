### Managing space
See how much space the journal (`/var/log/journal` folder) is taking:
```
journalctl --disk-usage
```
If too much, shrink journal by following these instructions: [https://unix.stackexchange.com/a/130802](https://unix.stackexchange.com/a/130802)

### 50 biggest dirs
```
du -Sh | sort -rh | head -50
```
 
### 50 biggest files
```
find -type f -exec du -Sh {} + | sort -rh | head -n 5
```