# RHCSA Lab 76 – Firewall Configuration

## Overview

This lab demonstrates how to enable, configure
and verify the Firewalld service on Red Hat
Enterprise Linux.

## Environment

- RHEL 9/10
- Firewalld
- Systemd
- Linux Terminal

## Objectives

- Verify Firewalld installation.
- Start the firewall service.
- Enable automatic startup at boot.
- Inspect firewall configuration.
- Verify persistence after reboot.

## Step 1: Check Installation

```bash
rpm -q firewalld
```

Install if necessary:

```bash
sudo dnf install firewalld -y
```

## Step 2: Enable and Start Firewalld

```bash
sudo systemctl enable --now firewalld
```

## Step 3: Verify Firewall Status

```bash
sudo firewall-cmd --state
systemctl is-active firewalld
systemctl is-enabled firewalld
```

## Step 4: Inspect Firewall Rules

```bash
sudo firewall-cmd --list-all
sudo firewall-cmd --get-active-zones
```

## Step 5: Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-active firewalld
systemctl is-enabled firewalld
sudo firewall-cmd --state
```

## Expected Results

- Firewall service: active
- Automatic startup: enabled
- Firewall state: running
- Configuration persists after reboot

## Key Concepts

- Linux firewall management
- Network security
- Firewall zones
- Runtime configuration
- Permanent configuration
- Systemd service management

## Skills Practiced

- Linux System Administration
- Firewalld Administration
- Network Security
- Service Management
- Security Hardening
- Configuration Verification

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 76
