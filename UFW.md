Blocking IPs
```
LOG=/var/log/apache2/access.log
MINUTE=$(date -d '1 minute ago' '+%d/%b/%Y:%H:%M')

sudo awk -v minute="$MINUTE" '
index($4, "[" minute ":") == 1 {
    hits[$1]++
}
END {
    for (ip in hits)
        print hits[ip], ip
}' "$LOG" |
sort -rn |
awk '
$1 > 600 &&
$2 != "127.0.0.1" &&
$2 ~ /^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$/ {
    printf "sudo ufw insert 1 deny proto tcp from %s to any port 80 comment \"auto-block >600/min; %d hits\"\n", $2, $1
    printf "sudo ufw insert 1 deny proto tcp from %s to any port 443 comment \"auto-block >600/min; %d hits\"\n", $2, $1
}'
```