# RHCSA Lab 104 – NTP Client Configuration Using Chrony

## Overview

This lab demonstrates how to configure a Linux system
as an NTP client using Chrony on RHEL 9/10.

Network Time Protocol (NTP) ensures accurate system time,
which is essential for authentication, security monitoring,
log correlation, and enterprise infrastructure.

## Lab Requirements

- Configure the system as an NTP client.
- Use server.domain11.example.com as the NTP server.
- Enable automatic time synchronization.
- Ensure the service remains active after rebooting.
- Verify successful synchronization.

## Step 1: Install Chrony

```bash
sudo dnf install -y chrony
```

Chrony provides network time synchronization services
for modern RHEL systems.

## Step 2: Verify DNS Resolution

```bash
getent hosts server.domain11.example.com
```

This verifies that the NTP server hostname can be
resolved to an IP address.

## Step 3: Back Up the Configuration

```bash
sudo cp /etc/chrony.conf /etc/chrony.conf.bak
```

This creates a backup before modifying the configuration.

## Step 4: Configure the NTP Server

```bash
sudo vim /etc/chrony.conf
```

Comment out existing server and pool entries if the
specified server must be the only time source.

Add the following line:

```ini
server server.domain11.example.com iburst
```

### Explanation

- server: Specifies the remote NTP server.
- server.domain11.example.com: NTP server hostname.
- iburst: Accelerates initial time synchronization.

Save and exit using:

```text
:wq
```

## Step 5: Enable and Start Chronyd

```bash
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
```

- enable: Ensures the service starts after rebooting.
- --now: Starts the service immediately.
- restart: Applies the updated configuration.

## Step 6: Verify NTP Sources

```bash
chronyc sources -v
```

Expected result after successful synchronization:

```text
^* server.domain11.example.com
```

The ^* symbol indicates the currently selected
NTP synchronization source.

## Step 7: Verify Time Synchronization

```bash
chronyc tracking
timedatectl
```

Expected result:

```text
System clock synchronized: yes
NTP service: active
```

## Step 8: Verify Service Persistence

```bash
systemctl is-enabled chronyd
systemctl is-active chronyd
```

Expected output:

```text
enabled
active
```

## Troubleshooting

```bash
chronyc activity
chronyc sources -v
chronyc tracking
sudo journalctl -u chronyd -n 50
```

Common issues include:

- Incorrect DNS configuration.
- Unreachable NTP server.
- UDP port 123 blocked.
- Incorrect Chrony configuration.
- Chronyd service not running.

## Important Commands

| Command | Purpose |
|---|---|
| chronyc sources -v | Display NTP sources |
| chronyc tracking | Check synchronization status |
| timedatectl | Display system time information |
| chronyc activity | Check time source availability |
| systemctl status chronyd | Check service status |
| journalctl -u chronyd | Review Chrony logs |

## Interview Questions and Answers

### 1. What is NTP?

Network Time Protocol synchronizes system clocks
across network-connected devices.

### 2. Which port does NTP use?

UDP port 123.

### 3. What is Chrony?

Chrony is an implementation of NTP used to synchronize
system clocks with remote time sources.

### 4. What is the difference between chronyd and chronyc?

chronyd is the background synchronization service.
chronyc is the command-line management and monitoring tool.

### 5. What is the purpose of iburst?

It accelerates initial time synchronization.

### 6. What does ^* mean in chronyc sources?

It identifies the currently selected NTP source.

### 7. Why is NTP important for cybersecurity?

Accurate timestamps support security investigations,
SIEM monitoring, Kerberos authentication, certificate
validation, and audit log correlation.

### 8. Where is the Chrony configuration file?

/etc/chrony.conf

## Skills Practiced

- Linux system administration
- NTP configuration
- Chrony service management
- DNS verification
- Systemd service management
- Network troubleshooting
- Security log correlation
- Persistent system configuration

## Resume Bullet

After successful lab completion:

- Configured persistent NTP synchronization on RHEL
  using Chrony, validating remote time sources, service
  availability, system clock accuracy, and automated
  service startup to support enterprise authentication
  and security monitoring.

## Lab Completion Checklist

- [ ] Chrony installed
- [ ] NTP server configured
- [ ] DNS resolution verified
- [ ] Chronyd service enabled
- [ ] Chronyd service running
- [ ] Time synchronization verified
- [ ] Configuration verified after reboot

## Lab Environment Note

The specified NTP hostname belongs to a training
environment. Use a reachable NTP server when practicing
outside that environment.

## Technologies Used

- Red Hat Enterprise Linux
- Chrony
- NTP
- Systemd
- DNS
- Linux CLI

## Author

Farhan Muntasir

RHCSA Preparation | Linux Administration | IAM | Cybersecurity
