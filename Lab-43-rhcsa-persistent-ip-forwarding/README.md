# RHCSA Lab 43 – Persistent IPv4 Forwarding

## Overview

This hands-on lab demonstrates Linux kernel parameter
management, IPv4 packet forwarding, and persistent
network configuration using sysctl on RHEL 9/10.

## Lab Objectives

- Check the current IPv4 forwarding status.
- Enable IPv4 forwarding immediately.
- Configure persistent kernel parameters.
- Apply sysctl configuration files.
- Verify configuration after reboot.

## Environment

- Operating System: RHEL 9/10
- Kernel Parameter: net.ipv4.ip_forward
- Required Value: 1
- Configuration File:
  /etc/sysctl.d/99-ip-forward.conf

## Implementation

### Step 1 – Check Current Configuration

```bash
sudo -i
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward
```

### Step 2 – Enable IPv4 Forwarding

```bash
sysctl -w net.ipv4.ip_forward=1
```

This enables IPv4 forwarding immediately.

### Step 3 – Configure Persistence

```bash
vim /etc/sysctl.d/99-ip-forward.conf
```

Add:

```text
net.ipv4.ip_forward = 1
```

### Step 4 – Apply Configuration

```bash
sysctl --system
```

Alternatively:

```bash
sysctl -p /etc/sysctl.d/99-ip-forward.conf
```

### Step 5 – Verify Configuration

```bash
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward
cat /etc/sysctl.d/99-ip-forward.conf
```

### Step 6 – Verify Reboot Persistence

```bash
reboot
```

After reboot:

```bash
sysctl net.ipv4.ip_forward
```

Expected output:

```text
net.ipv4.ip_forward = 1
```

## Expected Results

- IPv4 forwarding successfully enabled.
- Kernel parameter applied immediately.
- Persistent configuration file created.
- IPv4 forwarding remains enabled after reboot.

Actual packet forwarding also requires appropriate
network interfaces, routes, and firewall rules.

## Interview Questions and Answers

### What is IP forwarding?

IP forwarding allows a Linux system to forward
network packets between different networks.

### What is sysctl?

A Linux utility used to read and modify kernel
parameters at runtime.

### What does sysctl -w do?

It modifies a kernel parameter immediately.

### Is sysctl -w persistent?

No. Persistent configuration requires a suitable
sysctl configuration file.

### What does sysctl --system do?

It loads system-wide sysctl configuration files.

### What is /proc/sys?

A virtual filesystem interface that exposes
configurable Linux kernel parameters.

### What is the difference between IP forwarding
and NAT?

IP forwarding routes packets between networks.
NAT modifies source or destination addresses.

### Does enabling IP forwarding bypass the firewall?

No. Firewall rules still control forwarded traffic.

## Skills Practiced

- Linux System Administration
- Kernel Parameter Management
- IPv4 Networking
- IP Forwarding
- Linux Routing Fundamentals
- Persistent System Configuration
- Network Security
- Linux Troubleshooting
- RHCSA EX200 Preparation

## Real-World Applications

- Linux routers
- VPN gateways
- Kubernetes networking
- Container networking
- Cloud infrastructure
- Network security appliances
- DevOps infrastructure administration

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 43
