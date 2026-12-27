# RHCSA Lab 24 - User-Specific Cron Job Scheduling

## Overview

This hands-on RHCSA lab demonstrates Linux task
automation, user-specific cron job scheduling,
background service management, and persistent
scheduled command execution.

## Lab Requirements

- User: natasha
- Command: echo "file"
- Scheduled Time: 14:23
- Frequency: Every day
- Service: crond
- Operating System: RHEL

## Objectives

- Configure user-specific scheduled tasks.
- Understand cron expression syntax.
- Manage the crond service.
- Verify scheduled job configuration.
- Understand persistent Linux task automation.

## Verify User Account

```bash
id natasha
```

## Install Cron Package

```bash
sudo dnf install -y cronie
```

## Enable Cron Service

```bash
sudo systemctl enable --now crond
systemctl is-active crond
systemctl is-enabled crond
```

## Verify System Time

```bash
timedatectl
date
```

## Configure User Crontab

```bash
sudo crontab -u natasha -e
```

Add the following entry:

```text
23 14 * * * /bin/echo "file"
```

## Cron Expression Explanation

| Field | Value | Description |
|---|---|---|
| Minute | 23 | Minute 23 |
| Hour | 14 | 2 PM |
| Day | * | Every day of the month |
| Month | * | Every month |
| Weekday | * | Every day of the week |

## Verify Configuration

```bash
sudo crontab -u natasha -l
```

Expected output:

```text
23 14 * * * /bin/echo "file"
```

## Alternative Configuration

```bash
sudo su - natasha
crontab -e
```

Add the same cron expression.

```bash
crontab -l
exit
```

## Troubleshooting

```bash
systemctl status crond
sudo journalctl -u crond
sudo crontab -u natasha -l
timedatectl
```

## Expected Results

- Natasha's cron job is configured.
- The command executes daily at 14:23.
- The cron daemon is active and enabled.
- Scheduled task configuration persists after reboot.
- The task executes with Natasha's user permissions.

## Skills Practiced

- Linux system administration
- Cron job scheduling
- Task automation
- Systemd service management
- User-specific task execution
- Linux troubleshooting
- Persistent system configuration
- RHCSA EX200 preparation

## Author

Farhan Muntasir
