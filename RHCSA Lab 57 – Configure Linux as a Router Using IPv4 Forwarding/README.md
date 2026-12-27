# RHCSA Lab 57 – IPv4 Forwarding and Linux Routing

## Overview

This lab demonstrates how to configure a Linux
system as a router between two IPv4 networks
by enabling persistent IP forwarding.

## Environment

- Operating System: RHEL 9/10
- Network 1: 192.168.0.0/24
- Network 2: 192.168.1.0/24
- Kernel Parameter: net.ipv4.ip_forward
- Required Value: 1

## Objectives

- Understand IPv4 packet forwarding.
- Configure Linux as a router.
- Modify kernel parameters using sysctl.
- Configure persistent kernel parameters.
- Verify routing and configuration persistence.

## Implementation

### 1. Check Network Interfaces

```bash
ip -br addr
ip route
```

### 2. Check IP Forwarding

```bash
sysctl net.ipv4.ip_forward
```

### 3. Enable IP Forwarding

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

### 4. Configure Persistence

```bash
sudo vim /etc/sysctl.d/99-ip-forward.conf
```

Add the following configuration:

```ini
net.ipv4.ip_forward = 1
```

### 5. Apply Configuration

```bash
sudo sysctl --system
```

### 6. Verify Configuration

```bash
sysctl net.ipv4.ip_forward
cat /proc/sys/net/ipv4/ip_forward
```

### 7. Verify After Reboot

```bash
sudo reboot
```

After logging in:

```bash
sysctl net.ipv4.ip_forward
```

## Expected Results

- IPv4 forwarding is enabled.
- The kernel parameter value is 1.
- Configuration persists after reboot.
- Packet forwarding between both networks
  works when routing and firewall requirements
  are satisfied.

## Skills Practiced

- Linux System Administration
- IPv4 Networking
- Network Routing
- Kernel Parameter Management
- Sysctl Configuration
- Network Troubleshooting
- Persistent System Configuration
- Packet Forwarding

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 57
