# Linux System Backup Automation - Installation Guide

## Table of Contents

- [Prerequisites](#prerequisites)
- [Test Environment](#test-environment)
- [Step 1 - Verify Rocky Linux Environment](#step-1---verify-rocky-linux-environment)
- [Step 2 - Install Required Packages](#step-2---install-required-packages)
- [Step 3 - Create Project Directories](#step-3---create-project-directories)
- [Step 4 - Create Sample Files](#step-4---create-sample-files)
- [Step 5 - Create the Bash Backup Script](#step-5---create-the-bash-backup-script)
- [Step 6 - Configure Script Permissions](#step-6---configure-script-permissions)
- [Step 7 - Execute Backup Manually](#step-7---execute-backup-manually)
- [Step 8 - Verify Backup Logs](#step-8---verify-backup-logs)
- [Step 9 - Test Backup Restoration](#step-9---test-backup-restoration)
- [Step 10 - Configure Cron Service](#step-10---configure-cron-service)
- [Step 11 - Schedule Automatic Backups](#step-11---schedule-automatic-backups)
- [Step 12 - Test Automatic Cron Execution](#step-12---test-automatic-cron-execution)
- [Step 13 - Test Automatic Backup Retention](#step-13---test-automatic-backup-retention)
- [Step 14 - Verify Backup Integrity](#step-14---verify-backup-integrity)
- [Step 15 - Final Verification](#step-15---final-verification)
- [Installation Complete](#installation-complete)

## Prerequisites

- Rocky Linux 9 system with administrator access.
- Network access for package installation.
- Sufficient local storage for test archives.

## Test Environment

| Component | Value |
|---|---|
| OS | Rocky Linux 9 |
| Source | `/backup/source` |
| Archive storage | `/backup/archives` |
| Script | `/usr/local/bin/backup.sh` |
| Log | `/var/log/backup/backup.log` |
| Schedule | Daily 02:00 (server time) |
| Retention | `-mtime +7` |
| Restore | `/tmp/backup-restore` |

## Step 1 - Verify Rocky Linux Environment

Open a terminal and switch to root for this lab.

```bash
sudo -i
cat /etc/os-release
cat /etc/rocky-release
whoami
```

**Expected result:** Rocky Linux 9 and root.

<!-- ![Verify Rocky Linux Environment](screenshots/01-step.png) -->

## Step 2 - Install Required Packages

Update packages and install the required utilities. An empty crontab may report no crontab for root.

```bash
dnf update -y
dnf install tar gzip cronie -y
tar --version
gzip --version
crontab -l
```

**Expected result:** tar and gzip version information.

<!-- ![Install Required Packages](screenshots/02-step.png) -->

## Step 3 - Create Project Directories

Create source, archive and log directories. Restrict access to backup and log directories.

```bash
mkdir -p /backup/source /backup/archives /var/log/backup
chmod 700 /backup/archives /var/log/backup
ls -R /backup
```

**Expected result:** source and archives directories.

<!-- ![Create Project Directories](screenshots/03-step.png) -->

## Step 4 - Create Sample Files

Prepare sample data.

```bash
echo "Rocky Linux Administration" > /backup/source/linux.txt
echo "Linux Backup Automation Project" > /backup/source/project.txt
mkdir -p /backup/source/config
echo "Network Configuration" > /backup/source/config/network.txt
ls -R /backup/source
```

**Expected result:** linux.txt, project.txt and config/network.txt.

<!-- ![Create Sample Files](screenshots/04-step.png) -->

## Step 5 - Create the Bash Backup Script

Run `vi /usr/local/bin/backup.sh`, press `i`, paste the script below, then press Esc and enter `:wq`.

```bash
#!/bin/bash
umask 077
SOURCE_DIR="/backup/source"
BACKUP_DIR="/backup/archives"
LOG_DIR="/var/log/backup"
mkdir -p "$BACKUP_DIR" "$LOG_DIR" || exit 1
LOG_FILE="$LOG_DIR/backup.log"
exec >> "$LOG_FILE" 2>&1
echo "========================================"
echo "Backup started at $(date)"
if [ ! -d "$SOURCE_DIR" ]; then
    echo "ERROR: Source directory does not exist"
    exit 1
fi
DATE=$(date '+%Y%m%d_%H%M%S')
BACKUP_FILE="$BACKUP_DIR/backup_$DATE.tar.gz"
TEMP_FILE="$BACKUP_FILE.tmp"
trap 'rm -f "$TEMP_FILE"' EXIT
if tar -czf "$TEMP_FILE" -C /backup source; then
    if gzip -t "$TEMP_FILE"; then
        mv "$TEMP_FILE" "$BACKUP_FILE" || exit 1
        echo "SUCCESS: Backup created: $BACKUP_FILE"
    else
        echo "ERROR: Backup integrity verification failed"
        exit 1
    fi
else
    echo "ERROR: Backup creation failed"
    exit 1
fi
find "$BACKUP_DIR" -maxdepth 1 -type f -name 'backup_*.tar.gz' -mtime +7 -delete || exit 1
echo "Backup completed at $(date)"
echo "========================================"
```

**Expected result:** Script saved at /usr/local/bin/backup.sh.

<!-- ![Create the Bash Backup Script](screenshots/05-step.png) -->

## Step 6 - Configure Script Permissions

Restrict execution to the owner and check syntax.

```bash
chmod 700 /usr/local/bin/backup.sh
ls -l /usr/local/bin/backup.sh
bash -n /usr/local/bin/backup.sh
```

**Expected result:** Permissions -rwx------; no syntax errors.

<!-- ![Configure Script Permissions](screenshots/06-step.png) -->

## Step 7 - Execute Backup Manually

Run the script and inspect the archive.

```bash
/usr/local/bin/backup.sh
ls -lh /backup/archives
LATEST=$(ls -1t /backup/archives/backup_*.tar.gz | head -n 1)
echo "$LATEST"
tar -tzf "$LATEST"
```

**Expected result:** Timestamped archive containing source files.

<!-- ![Execute Backup Manually](screenshots/07-step.png) -->

## Step 8 - Verify Backup Logs

Inspect the log.

```bash
cat /var/log/backup/backup.log
```

**Expected result:** Start time, SUCCESS message and completion time.

<!-- ![Verify Backup Logs](screenshots/08-step.png) -->

## Step 9 - Test Backup Restoration

Restore into a separate test directory, not over original data.

```bash
mkdir -p /tmp/backup-restore
LATEST=$(ls -1t /backup/archives/backup_*.tar.gz | head -n 1)
tar -xzf "$LATEST" -C /tmp/backup-restore
ls -R /tmp/backup-restore
cat /tmp/backup-restore/source/linux.txt
```

**Expected result:** Rocky Linux Administration.

<!-- ![Test Backup Restoration](screenshots/09-step.png) -->

## Step 10 - Configure Cron Service

Start and enable the scheduler. Press q to exit status.

```bash
systemctl enable --now crond
systemctl status crond
```

**Expected result:** active (running).

<!-- ![Configure Cron Service](screenshots/10-step.png) -->

## Step 11 - Schedule Automatic Backups

Run `crontab -e` as root and add the following line, preserving unrelated jobs. Schedule uses server local time.

```cron
0 2 * * * /usr/local/bin/backup.sh
```

**Expected result:** Verify with `crontab -l`.

<!-- ![Schedule Automatic Backups](screenshots/11-step.png) -->

## Step 12 - Test Automatic Cron Execution

Temporarily replace only the backup entry using `crontab -e`. Wait until the next five-minute boundary.

```cron
*/5 * * * * /usr/local/bin/backup.sh
```

**Expected result:** Check for a new archive and log entry.

```bash
ls -lh /backup/archives
tail -20 /var/log/backup/backup.log
```

Restore the daily entry using `crontab -e`:

```cron
0 2 * * * /usr/local/bin/backup.sh
```

Verify with `crontab -l`.

<!-- ![Test Automatic Cron Execution](screenshots/12-step.png) -->

## Step 13 - Test Automatic Backup Retention

Create a dummy old archive in the dedicated lab directory, then run the script to trigger retention. Do not run against production backups.

```bash
touch -d "10 days ago" /backup/archives/backup_old.tar.gz
/usr/local/bin/backup.sh
ls -l /backup/archives
test ! -e /backup/archives/backup_old.tar.gz && echo "Old dummy archive removed"
```

**Expected result:** Old dummy archive removed. GNU find -mtime +7 matches files at least eight full 24-hour periods old.

<!-- ![Test Automatic Backup Retention](screenshots/13-step.png) -->

## Step 14 - Verify Backup Integrity

Check compressed archives.

```bash
for file in /backup/archives/backup_*.tar.gz; do
  echo "Checking: $file"
  gzip -t "$file" && echo "Backup integrity: OK"
done
```

**Expected result:** Backup integrity: OK for each archive.

<!-- ![Verify Backup Integrity](screenshots/14-step.png) -->

## Step 15 - Final Verification

Review the script, archives, logs, schedule and restored files.

```bash
ls -l /usr/local/bin/backup.sh
ls -lh /backup/archives
tail -20 /var/log/backup/backup.log
crontab -l
systemctl is-active crond
ls -R /tmp/backup-restore
LATEST=$(ls -1t /backup/archives/backup_*.tar.gz | head -n 1)
gzip -t "$LATEST" && echo "Backup is valid"
```

**Expected result:** Active scheduler, daily schedule, restored files and valid archive.

<!-- ![Final Verification](screenshots/15-step.png) -->

## Installation Complete

After verifying all steps, the lab provides scheduled local backups, retention, logs and tested file restoration.
