# RHCSA Lab 29 - User-Specific Cron Job Scheduling

## Overview

This hands-on RHCSA lab demonstrates Linux task
automation, user-specific cron job scheduling,
crontab configuration, systemd service management,
and persistent scheduled command execution.

## Lab Requirements

- User: natasha
- Command: /bin/echo hiya
- Execution Time: 14:23
- Frequency: Every day
- Service: crond
- Persistence: Required
- Operating System: RHEL

## Objectives

- Configure user-specific scheduled tasks.
- Understand cron expression syntax.
- Manage the crond service.
- Verify scheduled command execution.
- Configure persistent service startup.
- Troubleshoot Linux task scheduling.

## Verify User Account

```bash
id natasha
```

## Verify Cron Package

```bash
rpm -q cronie
```

Install if necessary:

```bash
sudo dnf install -y cronie
```

## Enable and Start Cron

```bash
sudo systemctl enable --now crond
systemctl status crond
```

## Verify System Time

```bash
timedatectl
date
```

## Configure Natasha's Crontab

```bash
sudo crontab -u natasha -e
```

Add the following entry without removing
existing scheduled tasks:

```cron
23 14 * * * /bin/echo hiya
```

## Cron Expression Explanation

- 23: Minute
- 14: Hour
- First asterisk: Every day of the month
- Second asterisk: Every month
- Third asterisk: Every day of the week
- /bin/echo hiya: Command to execute

## Verify Scheduled Task

```bash
sudo crontab -u natasha -l
```

## Test Command Execution

```bash
sudo -u natasha /bin/echo hiya
```

Expected output:

```text
hiya
```

## Verify Scheduled Execution Logs

After the scheduled execution time:

```bash
sudo journalctl -u crond --since today
```

If traditional cron logging is configured:

```bash
sudo grep natasha /var/log/cron
```

## Verify Service Persistence

```bash
systemctl is-enabled crond
systemctl is-active crond
```

## Command Explanation

- crontab: Manages scheduled tasks.
- -u: Selects a specific user.
- -e: Edits a crontab.
- -l: Lists scheduled tasks.
- systemctl: Manages systemd services.
- enable: Enables automatic startup.
- --now: Starts the service immediately.
- journalctl: Displays system service logs.
- sudo -u: Executes commands as another user.

## Expected Results

- Natasha has a configured cron job.
- The command executes daily at 14:23.
- The crond service is active.
- The crond service is enabled at boot.
- The scheduled task persists after reboot.
- Scheduled execution can be verified in logs.

## Skills Practiced

- Linux system administration
- Cron job scheduling
- Task automation
- User-specific task management
- Systemd service administration
- Linux log analysis
- Scheduled task troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
