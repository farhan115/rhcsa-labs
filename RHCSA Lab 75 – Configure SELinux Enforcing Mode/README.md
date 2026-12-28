# RHCSA Lab 75 – SELinux Enforcing Mode

## Overview

This lab demonstrates how to configure SELinux
in enforcing mode on Red Hat Enterprise Linux
and ensure the configuration persists after reboot.

## Environment

- RHEL 9/10
- SELinux
- Linux Terminal
- Vim Editor

## Objectives

- Understand SELinux security modes.
- Verify the current SELinux status.
- Enable enforcing mode immediately.
- Configure persistent enforcing mode.
- Verify configuration after reboot.

## Step 1: Check SELinux Status

```bash
getenforce
sestatus
```

## Step 2: Enable Enforcing Mode

```bash
sudo setenforce 1
```

## Step 3: Configure Persistent Mode

```bash
sudo vim /etc/selinux/config
```

Set the following configuration:

```ini
SELINUX=enforcing
SELINUXTYPE=targeted
```

## Step 4: Verify Configuration

```bash
getenforce
sestatus
grep '^SELINUX=' /etc/selinux/config
```

## Step 5: Verify After Reboot

```bash
sudo reboot
```

After logging in:

```bash
getenforce
sestatus
```

## Expected Result

- SELinux status: enabled
- Current mode: enforcing
- Mode from config file: enforcing
- Loaded policy: targeted

## Troubleshooting

If SELinux is disabled, enable permissive mode,
check kernel boot arguments, schedule filesystem
relabeling and reboot before enabling enforcing mode.

## Key Concepts

- Mandatory Access Control (MAC)
- Discretionary Access Control (DAC)
- SELinux security policies
- Runtime configuration
- Persistent configuration
- Security hardening

## Skills Practiced

- Linux System Administration
- SELinux Administration
- Linux Security Hardening
- Access Control Management
- Configuration Management
- Security Verification

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 75
