```
sudo bash <<'BASH'
LOG=/var/www/tmp/php8.5-fpm-www-slow.log

# Snapshot blocked PHP session locks and remove duplicate rows.
locks=$(
    lslocks -u -n -o PID,COMMAND,TYPE,MODE,BLOCKER,PATH |
    awk '$2 ~ /^php/ && $4 ~ /\*/ &&
         $5 ~ /^[0-9]+$/ && $6 ~ /^\/var\/lib\/php\/sessions\//' |
    sort -u
)

if [ -z "$locks" ]; then
    echo "No blocked PHP session locks found."
    exit 0
fi

echo "=== CURRENT SESSION LOCKS ==="
printf '%s\n' "WAITER_PID COMMAND TYPE MODE HOLDER_PID PATH"
printf '%s\n' "$locks"

# Rank holders by the number of distinct workers they block.
holders=$(
    printf '%s\n' "$locks" |
    awk '{print $5, $1}' |
    sort -u |
    awk '{count[$1]++} END {
        for (pid in count) print count[pid], pid
    }' |
    sort -k1,1nr
)

echo
echo "=== LOCK HOLDERS: MOST WAITERS FIRST ==="
printf '%s\n' "WAITERS HOLDER_PID"
printf '%s\n' "$holders"

while read -r count pid; do
    echo
    echo "============================================================"
    echo "HOLDER $pid — blocking $count worker(s)"
    echo "============================================================"

    ps -ww -p "$pid" -o pid,ppid,stat,etime,wchan:35,args

    echo
    echo "--- Latest two recorded slow traces ---"

    if [ -r "$LOG" ]; then
        awk -v target="$pid" '
        BEGIN { RS=""; ORS="\n\n" }
        $0 ~ ("pid " target "([^0-9]|$)") {
            previous = latest
            latest = $0
        }
        END {
            if (latest == "") {
                print "No matching trace in the current slow log."
            } else {
                if (previous != "") print previous
                print latest
            }
        }
        ' "$LOG"
    else
        echo "Cannot read $LOG"
    fi

    echo "--- Suggested command; NOT executed ---"

    # Only suggest termination for an existing FPM pool worker.
    args=$(ps -ww -p "$pid" -o args=)
    case "$args" in
        *"php-fpm: pool "*)
            printf 'sudo kill -TERM %s\n' "$pid"
            ;;
        *)
            echo "Process exited or is not recognised as an FPM pool worker."
            echo "No kill command suggested."
            ;;
    esac
done <<< "$holders"
BASH
```