Find the right php.ini
```
php -i | grep 'php.ini'
```

### Ensures uploads up to 20M won't bug the system out
```
upload_max_filesize = 20M;
post_max_size = 20M;
```