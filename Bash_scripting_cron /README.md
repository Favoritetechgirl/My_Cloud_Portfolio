# Week 02: Bash Scripting and Automation

This week I learned to write Bash scripts that are safe to run on their own, and to schedule them. The main task was a **backup script** and a **health check script** for a web server that had no backups and no monitoring.

## What is in this folder

| File | What it is |
|------|------------|
| `sysinfo.sh` | Prints a short summary of the server (Lab 02.1) |
| `cleanup-old.sh` | Deletes old files, with a dry-run mode (Lab 02.2) |
| `backup.sh` | Makes a checked, rotated backup (main task) |
| `healthcheck.sh` | Checks disks, memory, load, services and URLs (main task) |
| `crontab.txt` | The cron lines that schedule the two main scripts |

---

## 1. backup.sh

It backs up one or more folders into a `.tar.gz` file, creates a checksum for it, and keeps only the newest backups.

### How to use it

```bash
backup.sh -s SRC [-s SRC ...] -d DEST [-k KEEP] [-n NAME] [-l LOGFILE] [-x] [-v] [-h]
```

| Flag | What it does |
|------|--------------|
| `-s SRC` | What to back up. Use it more than once for more folders. Required. |
| `-d DEST` | Where the backups are stored. Required. |
| `-k KEEP` | How many backups to keep (default 7) |
| `-n NAME` | Name that starts each backup file (default `backup`) |
| `-l LOGFILE` | Also save the log messages to this file |
| `-x` | Dry run: shows what would happen without doing it |
| `-v` | Verbose: shows extra detail |
| `-h` | Help |

Example:

```bash
sudo backup.sh -s /srv/site -s /etc/nginx -d /var/backups/site -k 7 -n site -l /var/log/backup.log
```

This creates two files:

```
site-20261128-021500.tar.gz
site-20261128-021500.tar.gz.sha256
```

The numbers are the date and time of the backup.

### What makes it safe

- **No half-finished backups.** The archive is first written as a `.partial` file. It is only renamed after `tar -tzf` confirms it can be read. If the script fails or I press Ctrl+C, the `.partial` file is deleted.
- **Only one at a time.** `flock` stops two backups from running together. The second one exits with code 3.
- **Space check.** Before starting, it checks there is enough free space.
- **Careful cleanup.** It only deletes old backups with the same name prefix and the exact date-time pattern. Other files are never touched.
- **Strict mode.** `set -Eeuo pipefail` stops the script on errors, and an `ERR` trap logs which line and command failed.

### Exit codes

| Code | Meaning |
|------|---------|
| 0 | Everything worked |
| 1 | Something went wrong while running |
| 2 | Wrong usage (bad flag, missing source, and so on) |
| 3 | Another backup is already running |
| 130 | Stopped with Ctrl+C |

---

## 2. healthcheck.sh

It checks the server and prints one line per check, then a summary.

### How to use it

```bash
healthcheck.sh [-s SERVICE ...] [-u URL ...] [-w PCT] [-c PCT] [-q] [-l FILE] [-h]
```

| Flag | What it does |
|------|--------------|
| `-s SERVICE` | A service that must be running (can repeat) |
| `-u URL` | A URL that must answer with HTTP 2xx or 3xx (can repeat) |
| `-w` / `-c` | Disk warning and critical levels in percent used (default 80 and 90) |
| `-q` | Quiet: only show problems |
| `-l FILE` | Add the results, with timestamps, to a file |
| `-h` | Help |

What it checks:

- Disk usage for each mounted disk
- Memory still available (warning below 20%, critical below 10%)
- The 1-minute load compared with the number of CPUs
- Each service given with `-s`
- Each URL given with `-u`

Example output:

```
OK disk:/ 42% used
OK memory 93% available
OK load 1-min load 0.15 on 1 CPU(s) = 0.15x
CRIT service:nginx inactive
CRIT url:http://localhost/ HTTP 000 (no 2xx/3xx answer)
SUMMARY CRIT: 8 checks, 6 ok, 0 warn, 2 crit
```

When something is a WARN or CRIT, the script also writes a message to syslog. I can read it with:

```bash
journalctl -t healthcheck -n 5 --no-pager
```

### Exit codes

| Code | Meaning |
|------|---------|
| 0 | All OK |
| 1 | Worst result is a warning |
| 2 | Worst result is critical |
| 3 | Wrong usage |

---

## 3. Scheduling

The schedule is saved in `crontab.txt`. I installed it in root's crontab because backing up `/etc/nginx` and writing to `/var/log` needs root:

```bash
sudo crontab -e
```

```
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
MAILTO=""
15 2 * * *  backup.sh -s /srv/site -s /etc/nginx -d /var/backups/site -k 7 -n site -l /var/log/backup.log
*/5 * * * * healthcheck.sh -q -s nginx -u http://localhost/ -l /var/log/healthcheck.log
```

- The backup runs every day at 02:15 and keeps the newest 7.
- The health check runs every 5 minutes.
- `PATH` is set at the top because cron starts with a very small environment and would not find the scripts otherwise.

### Cron vs systemd timer

In Lab 02.3 I scheduled the same job both ways:

| | cron | systemd timer |
|---|---|---|
| **Logging** | Nothing automatic. I redirect output myself (`>> file 2>&1`). | Automatic, in the journal (`journalctl -u`). |
| **Missed runs** | Skipped if the machine was off. | `Persistent=true` runs it when the machine is back. |
| **Overlap protection** | Manual, with `flock`. | systemd will not start a service that is still running. |
| **Environment** | Very small and surprising. | Clean and set in the unit file. |
| **Reading the schedule** | Five cryptic fields, and `%` has a special meaning. | Readable `OnCalendar`, and `systemd-analyze calendar` can check it. |

---

## 4. How to restore from a backup

1. List the backups:
   ```bash
   ls -l /var/backups/site/
   ```
2. Check the checksum first (use a real file name from the list above):
   ```bash
   cd /var/backups/site
   sha256sum -c site-20261128-021500.tar.gz.sha256
   ```
   It must say `OK`. If it does not, do not use that backup.
3. Look inside without extracting:
   ```bash
   tar -tzf site-20261128-021500.tar.gz | head
   ```
4. Extract into a temporary folder:
   ```bash
   mkdir -p /tmp/restore
   sudo tar -xzf site-20261128-021500.tar.gz -C /tmp/restore
   ```
5. Copy back what is needed:
   ```bash
   sudo cp -a /tmp/restore/srv/site/. /srv/site/
   ```
   The paths inside the archive have no leading `/`, which is why the files appear under `/tmp/restore/srv/...`.
6. Check that it works, then delete `/tmp/restore`.

---

## 5. How I tested it

```bash
# 10 backups with -k 3 should leave exactly 3 archives and 3 checksums
for i in $(seq 1 10); do sudo backup.sh -s ~/backup-test -d /var/backups/site -k 3 -n test; done
ls /var/backups/site | grep '^test-'
cd /var/backups/site && for f in test-*.sha256; do sha256sum -c "$f"; done

# A second backup while one is running should exit with 3

# Stopping nginx should make the health check exit with 2 and write to syslog
sudo systemctl stop nginx
healthcheck.sh -s nginx -u http://localhost/; echo "exit=$?"
journalctl -t healthcheck -n 3 --no-pager
sudo systemctl start nginx
```

## What I learned

- Strict mode (`set -Eeuo pipefail`) stops a script from carrying on after a mistake.
- A dry-run flag makes scripts that delete things much safer.
- `trap ... EXIT` cleans up temporary files however the script ends.
- Cron runs with a tiny environment, so I set `PATH` and use full paths.
- Good exit codes let other tools tell what happened without reading the output.
