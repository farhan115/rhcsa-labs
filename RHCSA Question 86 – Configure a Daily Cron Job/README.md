# RHCSA Lab 86 – Daily Cron Job Scheduling

## Lab Overview

This lab demonstrates how to configure a persistent scheduled task for a specific user using cron on Red Hat Enterprise Linux (RHEL 9/10).

## Lab Question

Configure a scheduled task for the user `mary` that executes the following command every day at 14:23 local system time:

```bash
echo "Hello World."
```

## Lab Objectives

- Manage user-specific scheduled tasks.
- Understand cron scheduling syntax.
- Configure the crond service.
- Ensure scheduled tasks persist after reboot.
- Verify cron configuration and execution.

## Environment

- Red Hat Enterprise Linux 9/10
- Bash
- Cronie
- Systemd

## Step 1: Verify the User

```bash
id mary
```

If the user does not exist, create the account:

```bash
sudo useradd mary
```

### Explanation

- `id`: Displays user and group information.
- `useradd`: Creates a new Linux user.

## Step 2: Install Cronie

```bash
sudo dnf install cronie -y
```

### Explanation

- `dnf`: RHEL package manager.
- `install`: Installs the specified package.
- `cronie`: Provides cron scheduling functionality.
- `-y`: Automatically confirms installation.

## Step 3: Start and Enable Cron

```bash
sudo systemctl enable --now crond
```

### Explanation

- `systemctl`: Manages systemd services.
- `enable`: Configures the service to start automatically at boot.
- `--now`: Starts the service immediately.
- `crond`: Cron scheduling daemon.

Verify the service:

```bash
systemctl status crond
```

## Step 4: Check the System Time

```bash
timedatectl
```

This command displays the local system time and timezone.

## Step 5: Configure Mary's Cron Job

```bash
sudo crontab -u mary -e
```

### Explanation

- `crontab`: Manages scheduled tasks.
- `-u mary`: Specifies the user Mary.
- `-e`: Opens the crontab for editing.

Add the following entry:

```bash
23 14 * * * echo "Hello World."
```

Save and exit the editor.

## Step 6: Understand Cron Syntax

| Field | Value | Description |
|-------|-------|-------------|
| Minute | 23 | Minute 23 |
| Hour | 14 | 2 PM |
| Day of Month | * | Every day |
| Month | * | Every month |
| Day of Week | * | Every day of the week |

General cron syntax:

```text
MIN HOUR DAY MONTH WEEKDAY COMMAND
```

The asterisk (*) represents every allowed value.

## Step 7: Verify the Cron Job

```bash
sudo crontab -u mary -l
```

Expected output:

```text
23 14 * * * echo "Hello World."
```

Verify service availability and persistence:

```bash
systemctl is-active crond
systemctl is-enabled crond
```

Expected output:

```text
active
enabled
```

## Step 8: Test Automated Execution

To test cron without waiting until 14:23, temporarily add:

```bash
* * * * * echo "Hello World." >> "$HOME/hello.log"
```

Wait approximately one minute and verify:

```bash
sudo cat /home/mary/hello.log
```

Expected output:

```text
Hello World.
```

Remove the temporary test entry after successful verification. Keep the original scheduled task.

## Step 9: Monitor Cron Logs

```bash
sudo journalctl -u crond --since today
```

Alternatively, if traditional cron logging is configured:

```bash
sudo grep mary /var/log/cron
```

These commands help verify scheduled command execution and troubleshoot cron-related issues.

## Why This Lab Is Important

Cron is widely used in Linux system administration and DevOps to automate recurring operational tasks, including:

- Automated backups
- System health checks
- Security monitoring
- Log cleanup
- Scheduled maintenance
- Report generation
- Infrastructure monitoring

Automation reduces manual work and improves operational consistency.

## Interview Questions and Answers

### Q1. What is cron?

Cron is a Linux scheduling service that automatically executes commands and scripts at specified times.

### Q2. What is crontab?

Crontab is a configuration table and command used to manage scheduled tasks.

### Q3. How do you configure a cron job for another user?

```bash
sudo crontab -u mary -e
```

### Q4. How do you list another user's cron jobs?

```bash
sudo crontab -u mary -l
```

### Q5. Where are user crontabs stored in RHEL?

```text
/var/spool/cron/
```

### Q6. What is the difference between cron and at?

Cron schedules recurring tasks, while at schedules one-time tasks.

### Q7. Do cron jobs survive a reboot?

Yes. Crontab configurations are persistent, and scheduling resumes when the crond service starts.

### Q8. Does crond need to restart after editing a crontab?

No. Cron automatically detects changes made through the crontab command.

### Q9. How do you troubleshoot a failed cron job?

Check the service status, cron syntax, system timezone, user permissions, command paths, environment variables, and system logs.

### Q10. Why does cron output not appear in the terminal?

Cron executes commands in the background. Unredirected output is normally delivered through local mail if configured.

## Skills Practiced

- Linux System Administration
- Cron Job Scheduling
- User Administration
- Systemd Service Management
- Linux Automation
- Log Monitoring
- Troubleshooting
- Persistent System Configuration

## Resume Bullet Point

- Configured persistent user-specific task automation on RHEL using five-field cron expressions, systemd service management, and journal-based execution monitoring.

## Expected Results

- Mary has a scheduled cron job.
- The command executes daily at 14:23 local time.
- The crond service is active and enabled.
- The scheduled task persists after system reboot.

## Author

**Farhan Muntasir**

## Lab Series

**RHCSA EX200 Practice Labs – Lab 86**
