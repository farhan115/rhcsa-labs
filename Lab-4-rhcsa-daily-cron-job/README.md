# RHCSA Daily Cron Job

Schedule `echo hello` to run every day at **2:23 p.m.** on RHEL. Open your user crontab with `crontab -e` and add:

```cron
23 14 * * * /bin/echo hello
```

Cron reads the minute first (`23`), then the hour (`14`). The three asterisks allow every date. Save and verify the entry with `crontab -l`.
