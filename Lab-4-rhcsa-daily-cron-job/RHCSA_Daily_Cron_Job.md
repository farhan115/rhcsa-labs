# RHCSA Daily Cron Job

## Practice question

Configure a recurring task on RHEL that runs `echo hello` every day at **14:23 (2:23 p.m.)**.

## Answer

Open your own crontab from the terminal:

```bash
crontab -e
```

Add this line:

```cron
23 14 * * * /bin/echo hello
```

If the editor is Vim, press **Esc** to leave Visual Block mode, then **i** to enter Insert mode. Type the line, press **Esc**, type **:wq**, and press **Enter** to save and exit. If you need to discard your edits, press **Esc**, type **:q!**, and press **Enter**.

## Why the answer works

| Position | Value | Meaning |
|---|---|---|
| 1 | `23` | Minute 23 |
| 2 | `14` | Hour 14 on a 24-hour clock |
| 3 | `*` | Every day of the month |
| 4 | `*` | Every month |
| 5 | `*` | Every day of the week |
| After the five fields | `/bin/echo hello` | Run the external `echo` command with `hello` as its argument |

A crontab is a schedule. The `crond` service reads it and starts the command when the fields match. The three asterisks leave the date unrestricted. The absolute path `/bin/echo` avoids relying on the scheduler’s `PATH`. You can check the executable with `ls -l /bin/echo`. An interactive shell may also offer `echo` as a built-in command.

## Verify and troubleshoot

After exiting Vim, run these commands at the terminal prompt:

```bash
crontab -l
systemctl is-active crond
date '+%F %T %Z'
```

- `crontab -l` lists your saved jobs. The option is a lowercase **L**. Confirm the entry begins with `23 14`.
- `systemctl is-active crond` should return `active`. If the service is installed but inactive, `sudo systemctl enable --now crond` starts it and enables it at boot.
- `date` shows the VM’s clock and time zone. Cron uses the VM’s system time zone by default. Check for a `CRON_TZ` setting in the crontab if the job runs at an unexpected time.

A saved entry and an active service confirm configuration. To look for evidence of execution after 14:23, check the cron logs with `sudo journalctl -u crond --since today`. If cron messages are written to a log file on your VM, also check `/var/log/cron`. A command launch entry shows that cron started the job.

## Practice Q&A

**Do I need a shebang?**  
No. A line such as `#!/bin/bash` identifies the interpreter for a separate executable script. Here the crontab contains a schedule followed by a command.

**What happens if I write `14 23`?**  
It runs at 23:14, or 11:14 p.m. Cron reads the minute before the hour.

**Should I use `sudo crontab -e`?**  
Use `crontab -e` for your account. Use `sudo crontab -e` when the task explicitly needs to run as root. Each account has its own crontab.

**Do I add my username after the five fields?**  
A personal crontab starts the command immediately after the five fields. System crontabs such as `/etc/crontab` include a username field before the command.

**Why do I see no `hello` in my terminal?**  
Cron runs in the background. Output may be mailed if local mail is configured. For a practice test with visible output, temporarily replace the job line with this version, which appends to a file in your home directory:

```cron
23 14 * * * /bin/echo hello >> "$HOME/cron-hello.log"
```

After the scheduled time, read it with `cat "$HOME/cron-hello.log"`. Restore the original line when you finish the test.

**What happens if the VM is powered off at 14:23?**  
A regular cron job misses that run and waits for the next scheduled match.
