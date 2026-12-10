# DevOps Scripting Tasks

## Task 1: Log rotation (`log_rotate.sh`)

Compresses `.log` files older than 7 days, deletes `.gz` files older than 30 days, and prints the counts. It exits with an error if the directory does not exist.

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <log_directory>" >&2
    exit 1
fi

LOG_DIR="$1"

if [[ ! -d "$LOG_DIR" ]]; then
    echo "Error: directory does not exist." >&2
    exit 1
fi

compressed=0
deleted=0

for file in "$LOG_DIR"/*.log; do
    if [[ -n $(find "$file" -mtime +7) ]]; then
        gzip "$file"
        compressed=$((compressed + 1))
    fi
done

for file in "$LOG_DIR"/*.gz; do
    if [[ -n $(find "$file" -mtime +30) ]]; then
        rm "$file"
        deleted=$((deleted + 1))
    fi
done

echo "Files compressed: $compressed"
echo "Files deleted: $deleted"
```

**Usage:**

```bash
chmod +x log_rotate.sh
sudo ./log_rotate.sh /var/log/nginx
```

> Note: the delete loop uses `rm`, not `gzip`. Using `gzip` there would compress the files again instead of deleting them.

---

## Task 2: Backup (`backup.sh`)

Create the backup folder first:

```bash
mkdir -p /home/ubuntu/backups
```

Script:

```bash
#!/bin/bash
set -e

echo "Starting backup"

SOURCE_DIR="/home/ubuntu/scripts"
BACKUP_DIR="/home/ubuntu/backups"
TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
BACKUP_FILE_NAME="$BACKUP_DIR/backup_$TIMESTAMP.tar.gz"

tar -czf "$BACKUP_FILE_NAME" "$SOURCE_DIR"

echo "Backup done"
```

---

## Task 3: Cron syntax and entries

```
* * * * *  command
| | | | |
| | | | +-- Day of week (0-7)
| | | +---- Month (1-12)
| | +------ Day of month (1-31)
| +-------- Hour (0-23)
+---------- Minute (0-59)
```

```cron
0 2 * * * /home/ubuntu/scripts/log_rotate.sh /var/log/nginx
0 3 * * 0 /home/ubuntu/scripts/backup.sh /home/ubuntu/scripts /home/ubuntu/backups
*/5 * * * * /home/ubuntu/scripts/health_check.sh
```

| Entry | Schedule |
|---|---|
| Line 1 | Log rotation at 2 AM every day |
| Line 2 | Backup at 3 AM every Sunday |
| Line 3 | Health check every 5 minutes |

---

## Task 4: Maintenance script (`maintenance.sh`)

```bash
#!/bin/bash

LOG_FILE="/var/log/maintenance.log"

log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') $1" >> "$LOG_FILE"
}

rotate_logs() {
    log "Starting log rotation"
    find /var/log/nginx -name "*.log" -mtime +7 -exec gzip {} \;
    find /var/log/nginx -name "*.gz" -mtime +30 -delete
    log "Log rotation done"
}

run_backup() {
    log "Starting backup"
    mkdir -p /home/ubuntu/backups
    tar -czf /home/ubuntu/backups/backup-$(date +%Y-%m-%d).tar.gz /home/ubuntu/scripts
    find /home/ubuntu/backups -name "backup-*.tar.gz" -mtime +14 -delete
    log "Backup done"
}

rotate_logs
run_backup
```

Cron entry (daily at 1 AM, add with `sudo crontab -e`):

```cron
0 1 * * * /home/ubuntu/scripts/maintenance.sh
```
