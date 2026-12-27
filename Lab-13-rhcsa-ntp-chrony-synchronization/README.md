# RHCSA Lab 13 - NTP Time Synchronization Using Chrony

## Overview

This hands-on RHCSA lab demonstrates Linux system
time synchronization using Chrony and a remote
NTP server on Red Hat Enterprise Linux.

## Objectives

- Install and configure Chrony.
- Configure a remote NTP server.
- Enable persistent time synchronization.
- Verify NTP server connectivity.
- Verify system clock synchronization.
- Troubleshoot time synchronization issues.

## Lab Environment

- Operating System: RHEL
- NTP Server: 172.24.40.10
- Protocol: NTP
- Port: UDP 123
- Service: chronyd
- Configuration File: /etc/chrony.conf

## Package Installation

```bash
sudo dnf install -y chrony
```

## Configuration Backup

```bash
sudo cp /etc/chrony.conf /etc/chrony.conf.bak
```

## NTP Configuration

Edit /etc/chrony.conf:

```text
server 172.24.40.10 iburst
```

Disable other time sources if required by the lab.

## Service Configuration

```bash
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
```

## Verification

```bash
systemctl status chronyd
systemctl is-enabled chronyd
chronyc sources -v
chronyc tracking
timedatectl
```

## Troubleshooting

```bash
chronyc activity
sudo journalctl -u chronyd
ping -c 4 172.24.40.10
```

## Expected Results

- Chronyd service is active.
- Chronyd is enabled after reboot.
- Required NTP server is selected.
- System clock is synchronized.
- Time synchronization is persistent.

## Skills Practiced

- Linux system administration
- NTP configuration
- Chrony administration
- Systemd service management
- Network troubleshooting
- System clock synchronization
- Configuration file management
- Security infrastructure management
- RHCSA EX200 preparation

## Author

Farhan Muntasir
