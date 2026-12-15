# Linux System Backup Automation on Rocky Linux 9

![Linux](https://img.shields.io/badge/Linux-Rocky%209-green) ![Bash](https://img.shields.io/badge/Bash-Scripting-blue)

## Project Overview

A hands-on Linux administration lab that backs up sample files using Bash, tar, gzip and Cron. It demonstrates local backup automation, not a full-system or off-site disaster recovery solution.

## Table of Contents

- [Project Objectives](#project-objectives)
- [Architecture](#architecture)
- [Project Configuration](#project-configuration)
- [Technologies Used](#technologies-used)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Workflow](#deployment-workflow)
- [Verification](#verification)
- [Access the Application](#access-the-application)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Cleanup](#cleanup)
- [Learning Outcomes](#learning-outcomes)
- [Future Enhancements](#future-enhancements)

## Project Objectives

- Automate compressed backups with Bash and Cron.
- Verify archive integrity, retention and restoration.
- Restrict access and maintain logs.

## Architecture

```text
Cron Scheduler (Daily 02:00)
        |
        v
Bash Backup Script (/usr/local/bin/backup.sh)
        |
        v
Source Files (/backup/source)
        |
        v
Temporary Archive (tar + gzip)
        |
        v
Integrity Check (gzip -t)
        |
        v
Backup Storage (/backup/archives)
        |
        +--------------------+-------------------+
        v                    v                   v
   Retention Cleanup     Manual Restore      Backup Logs
```

![Backup architecture](diagrams/Architecture.png)

Logging occurs throughout script execution. Retention runs after successful archive creation.

## Project Configuration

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


## Technologies Used

| Technology | Purpose |
|---|---|
| Rocky Linux 9 | Operating system |
| Bash | Automation |
| tar / gzip | Archiving and compression |
| Cron / cronie | Scheduling |
| systemd | Service management |
| find | Retention |

## Repository Structure

```text
linux-system-backup-automation/
├── README.md
├── installation.md
├── diagrams/
│   └── Architecture.png
└── screenshots/
    └── 01-step.png ... 15-step.png (planned)
```


## Prerequisites

- Rocky Linux 9 system with administrator access.
- Network access for package installation.
- Sufficient local storage for test archives.


## Quick Start

```bash
git clone https://github.com/nishanthp03/linux-system-backup-automation.git
cd linux-system-backup-automation
```

Follow [installation.md](installation.md).

## Deployment Workflow

1. Verify Rocky Linux Environment
2. Install Required Packages
3. Create Project Directories
4. Create Sample Files
5. Create the Bash Backup Script
6. Configure Script Permissions
7. Execute Backup Manually
8. Verify Backup Logs
9. Test Backup Restoration
10. Configure Cron Service
11. Schedule Automatic Backups
12. Test Automatic Cron Execution
13. Test Automatic Backup Retention
14. Verify Backup Integrity
15. Final Verification

## Verification

```bash
sudo ls -lh /backup/archives
sudo tail -20 /var/log/backup/backup.log
sudo crontab -l
systemctl is-active crond
```


## Access the Application

This is a command-line project, not a web application. Access backup results through the Rocky Linux terminal.

```bash
sudo ls -lh /backup/archives
sudo cat /tmp/backup-restore/source/linux.txt
```


## Screenshots

Add your own screenshots to the screenshots directory.

<!-- ![Execute Backup Manually](screenshots/07-step.png) -->
<!-- ![Test Backup Restoration](screenshots/09-step.png) -->
<!-- ![Schedule Automatic Backups](screenshots/11-step.png) -->
<!-- ![Final Verification](screenshots/15-step.png) -->

## Troubleshooting

| Issue | Check |
|---|---|
| No scheduled backup | `sudo crontab -l`, `systemctl status crond` |
| Archive failure | Check source, disk space and backup log |
| Restore failure | Verify archive path and `gzip -t` |
| Permission denied | Check ownership and root access |

## Cleanup

Remove only the backup entry with `sudo crontab -e`. Preserve unrelated jobs. Archive or copy any data you need before manually removing the lab script, archives or logs. Do not disable Cron if other jobs use it.

## Learning Outcomes

- Bash scripting and Linux file permissions.
- Cron scheduling and service management.
- Backup verification, retention and restoration.

## Future Enhancements

- Off-host encrypted backup storage.
- Locking to prevent overlapping runs.
- Log rotation and failure alerts.
- Automated restore tests.

