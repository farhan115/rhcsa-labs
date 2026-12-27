# RHCSA Lab 50 – Network Routing Between Two Subnets

## Overview

This lab demonstrates how to configure Linux
network routing between two different IPv4
subnets using NetworkManager and nmcli.

## Objectives

- Identify network interfaces.
- Configure a static IPv4 address.
- Configure a default gateway.
- Establish inter-subnet communication.
- Configure persistent static routes.
- Troubleshoot network connectivity.
- Verify configuration after reboot.

## Environment

- Operating System: RHEL 9/10
- Local Network: 192.168.0.0/24
- Remote Network: 192.168.1.0/24
- Client IP: 192.168.0.10
- Local Gateway: 192.168.0.254
- Remote Router IP: 192.168.1.254
- Destination Host: 192.168.1.10
- Example Connection: ens160

## Implementation

### Inspect Network Configuration

```bash
ip -br addr
nmcli device status
nmcli connection show
ip route
```

### Configure Static IPv4 and Gateway

```bash
nmcli connection modify ens160 \
ipv4.method manual \
ipv4.addresses 192.168.0.10/24 \
ipv4.gateway 192.168.0.254 \
connection.autoconnect yes

nmcli connection up ens160
```

### Verify Connectivity

```bash
ip -br addr
ip route
ping -c 4 192.168.0.254
ping -c 4 192.168.1.254
ping -c 4 192.168.1.10
```

### Alternative Persistent Static Route

Instead of changing the default gateway,
configure a destination-specific route.

```bash
nmcli connection modify ens160 \
+ipv4.routes "192.168.1.0/24 192.168.0.254"

nmcli connection up ens160
```

### Verify Routing Decisions

```bash
ip route
ip route get 192.168.1.10
```

### Router Prerequisites

The router must have IPv4 forwarding enabled.
The destination network must have a valid
return route, and firewall rules must permit
the required traffic.

```bash
sysctl net.ipv4.ip_forward
```

### Verify Persistence

```bash
reboot
```

After reboot:

```bash
ip -br addr
ip route
ping -c 4 192.168.1.10
```

## Expected Results

- Static IPv4 configuration is persistent.
- The local gateway is reachable.
- The remote subnet is reachable.
- Network routing survives reboot.
- ICMP connectivity is successfully verified.

## Skills Practiced

- Linux System Administration
- IPv4 Networking
- NetworkManager
- Static Routing
- Default Gateway Configuration
- Subnetting
- Network Troubleshooting
- Persistent Network Configuration

## Real-World Applications

- Enterprise network administration
- Linux server management
- Data center operations
- Cloud infrastructure
- DevOps and SRE
- Network security

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 50
