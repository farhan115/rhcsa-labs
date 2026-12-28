# RHCSA Lab 71 – Persistent IPv4 Forwarding

## Overview

This lab demonstrates how to configure a Linux
system to forward IPv4 packets between two
different networks using persistent kernel
parameters.

## Environment

- RHEL 9/10
- Linux kernel
- sysctl
- IPv4 networking

## Network Configuration

| Component | Value |
|---|---|
| Network 1 | 172.24.0.0/16 |
| Network 2 | 172.25.0.0/16 |
| Kernel Parameter | net.ipv4.ip_forward |
| Required Value | 1 |

## Objectives

- Understand Linux IP forwarding.
- Inspect runtime kernel parameters.
- Enable IPv4 forwarding immediately.
- Configure persistent kernel settings.
- Verify configuration after reboot.

## Step 1: Check Network Interfaces

```bash
ip -br addr
ip route
```

## Step 2: Check IP Forwarding

```bash
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward
```

## Step 3: Enable IP Forwarding

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

## Step 4: Configure Persistence

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-ip-forward.conf
```

## Step 5: Apply Configuration

```bash
sudo sysctl --system
```

## Step 6: Verify Configuration

```bash
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward
cat /etc/sysctl.d/99-ip-forward.conf
```

## Step 7: Verify After Reboot

```bash
sudo reboot
```

After restarting:

```bash
sysctl net.ipv4.ip_forward
```

## Expected Result

net.ipv4.ip_forward = 1

The kernel forwarding parameter remains
enabled after a system reboot.

## Additional Routing Requirements

Actual communication between networks requires
proper interface addresses, client routes,
and firewall forwarding permissions.

## Skills Practiced

- Linux System Administration
- IPv4 Routing
- Kernel Parameter Management
- Persistent System Configuration
- Network Troubleshooting
- Linux Virtual Filesystems

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 71
