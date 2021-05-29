### Create a folder:
```
/var/www/tmp
```
### Set permissions to everything goes
```
0777
```
### Update php.ini, set the following line:
```
sys_temp_dir = "/var/www/tmp"
```


Further reading: [https://www.the-art-of-web.com/php/where-is-tmp/](https://www.the-art-of-web.com/php/where-is-tmp/)