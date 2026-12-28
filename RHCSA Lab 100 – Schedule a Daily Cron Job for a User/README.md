# RHCSA Lab 100 - Schedule a Daily Cron Job

## Lab Overview

This lab demonstrates how to configure a
user-specific scheduled task using crontab
on Red Hat Enterprise Linux.

The objective is to schedule a command for
the user natasha that executes automatically
every day at 14:23.

## Environment

- Operating System: RHEL 9/10
- Category: Linux Task Automation
- Service: crond
- User: natasha
- Schedule: Daily at 14:23
- Estimated Duration: 5-10 minutes

## Lab Objectives

- Configure user-specific cron jobs.
- Understand cron scheduling syntax.
- Manage the crond service.
- Configure persistent scheduled tasks.
- Verify scheduled task configurations.
- Understand Linux task automation.

## Step 1: Verify the User

```bash
id natasha
```

If the user does not exist:

```bash
sudo useradd natasha
```

## Step 2: Install Cron

```bash
sudo dnf install cronie -y
```

The cronie package provides the cron daemon
and crontab utilities.

## Step 3: Enable the Cron Service

```bash
sudo systemctl enable --now crond
```

This starts the cron service immediately
and ensures it starts automatically
after a system reboot.

## Step 4: Configure the Cron Job

```bash
sudo crontab -u natasha -e
```

Add the following entry:

```cron
23 14 * * * /bin/echo hiya
```

Save and exit the editor.

## Cron Syntax Explanation

| Field | Value | Meaning |
|-------|-------|---------|
| Minute | 23 | 23rd minute |
| Hour | 14 | 2 PM |
| Day | * | Every day |
| Month | * | Every month |
| Weekday | * | Every weekday |

The command executes every day at 2:23 PM
using the system's local time.

## Step 5: Verify the Cron Job

```bash
sudo crontab -u natasha -l
```

Expected output:

```text
23 14 * * * /bin/echo hiya
```

## Step 6: Verify the Cron Service

```bash
systemctl is-active crond
systemctl is-enabled crond
```

Expected output:

```text
active
enabled
```

## Step 7: Check Cron Logs

```bash
sudo journalctl -u crond
```

Alternatively, if cron logging is configured:

```bash
sudo tail -f /var/log/cron
```

## Optional: Save Command Output

To save the output for verification, use
the following entry instead of the original:

```cron
23 14 * * * /bin/echo hiya >> /home/natasha/cron.log
```

The output will be appended to cron.log
each time the scheduled task executes.

## Why Cron Is Important

Cron allows Linux administrators to automate
repetitive tasks without manual intervention.

Common enterprise use cases include:

- Automated backups
- Log maintenance
- System health monitoring
- Security reporting
- File synchronization
- Scheduled maintenance
- Automated script execution

## Interview Questions and Answers

### Q1: What is cron?

Cron is a Linux scheduling service that
automatically executes commands or scripts
at specified times.

### Q2: What is crontab?

Crontab is a configuration table containing
scheduled commands for a specific user.

### Q3: How do you edit another user's crontab?

```bash
sudo crontab -u username -e
```

### Q4: How do you list another user's cron jobs?

```bash
sudo crontab -u username -l
```

### Q5: What does an asterisk mean in cron?

It represents every valid value for
the corresponding scheduling field.

### Q6: Where are user crontabs stored on RHEL?

```text
/var/spool/cron/
```

### Q7: Do cron jobs survive a reboot?

Yes. Crontab entries are persistent, provided
the crond service is running after reboot.

### Q8: What is the difference between cron and at?

Cron schedules recurring tasks, while at
typically schedules one-time tasks.

### Q9: Does cron execute missed jobs after shutdown?

Standard cron generally does not execute
jobs missed while the system was powered off.

### Q10: Why use absolute command paths in cron?

Cron runs with a limited environment.
Absolute paths help prevent command lookup
and PATH-related errors.

## Skills Demonstrated

- Linux System Administration
- Cron Job Scheduling
- Task Automation
- User Account Management
- Systemd Service Management
- Persistent Configuration
- Log Monitoring
- Linux Troubleshooting

## Expected Lab Outcome

The user natasha has a persistent cron job
configured to execute /bin/echo hiya every
day at 14:23.

The configuration can be verified using
crontab and systemctl commands.

## Author

Farhan Muntasir

RHCSA EX200 Hands-On Practice Series
