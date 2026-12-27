# RHCSA Lab 33 - NTP Time Synchronization Using Chrony

## Overview

This hands-on RHCSA lab demonstrates Network Time
Protocol (NTP), Chrony configuration, remote time
synchronization, systemd service management,
troubleshooting, and persistent configuration on RHEL.

## Objectives

- Install and configure Chrony.
- Configure a remote NTP server.
- Enable automatic time synchronization.
- Verify NTP source selection.
- Troubleshoot synchronization problems.
- Ensure configuration persists after reboot.

## Environment

- Operating System: RHEL 9/10
- NTP Server: classroom.example.com
- Package: chrony
- Service: chronyd
- Protocol: NTP
- Port: UDP 123
- Configuration: /etc/chrony.conf

The specified classroom server requires a working
lab environment. A public NTP server may be used
for independent home-lab practice.

## Step 1 - Check System Time

```bash
timedatectl status
date
```

## Step 2 - Install Chrony

```bash
sudo dnf install -y chrony
rpm -q chrony
```

## Step 3 - Verify DNS Resolution

```bash
getent hosts classroom.example.com
```

## Step 4 - Back Up Configuration

```bash
sudo cp -a /etc/chrony.conf /etc/chrony.conf.bak
```

## Step 5 - Configure NTP Server

```bash
sudo vim /etc/chrony.conf
```

Add:

```ini
server classroom.example.com iburst
```

Comment out other server and pool directives
if the specified server must be used exclusively.

For independent home-lab practice, an alternative is:

```ini
server time.cloudflare.com iburst
```

## Step 6 - Enable and Start Chrony

```bash
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
```

## Step 7 - Verify Service

```bash
systemctl status chronyd
systemctl is-enabled chronyd
```

## Step 8 - Verify Synchronization

```bash
chronyc sources -v
chronyc tracking
timedatectl status
```

## Step 9 - Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-active chronyd
systemctl is-enabled chronyd
chronyc sources -v
chronyc tracking
timedatectl status
```

## Command Explanation

- dnf install: Installs software packages.
- rpm -q: Queries installed packages.
- getent hosts: Resolves hostnames.
- cp -a: Creates a configuration backup.
- vim: Edits configuration files.
- systemctl enable: Enables startup at boot.
- systemctl restart: Restarts a service.
- chronyc sources: Displays NTP sources.
- chronyc tracking: Displays synchronization details.
- timedatectl: Displays system time information.
- journalctl: Displays system service logs.

## Troubleshooting

```bash
sudo journalctl -u chronyd -b
getent hosts classroom.example.com
chronyc sources -v
chronyc tracking
```

## Expected Results

- Chrony is installed.
- The required NTP server is configured.
- Chronyd is active and enabled.
- The system clock is synchronized.
- The required NTP source is selected.
- Configuration persists after reboot.

## Real-World Applications

- Kerberos authentication
- Active Directory integration
- Security event correlation
- SIEM log management
- Distributed infrastructure
- Scheduled task execution
- Certificate validation

## Skills Practiced

- Linux system administration
- NTP configuration
- Chrony administration
- Systemd service management
- Network troubleshooting
- Infrastructure monitoring
- Configuration management
- RHCSA EX200 preparation

## Author

Farhan Muntasir
