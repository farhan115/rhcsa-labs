# RHCSA Lab 48 – Static Routing and Default Gateway

## Overview

This lab demonstrates how to configure persistent
IPv4 routing between two different networks using
NetworkManager on RHEL 9/10.

## Objectives

- Understand Linux routing tables.
- Configure a temporary static route.
- Configure persistent static routing.
- Configure a default gateway.
- Verify communication between different subnets.
- Troubleshoot network connectivity.
- Verify configuration persistence after reboot.

## Network Configuration

| Component | IP Address |
|---|---|
| Source Network | 192.168.0.0/24 |
| Destination Network | 192.168.1.0/24 |
| Source Host | 192.168.0.10 |
| Router Interface 1 | 192.168.0.254 |
| Router Interface 2 | 192.168.1.254 |
| Destination Host | 192.168.1.10 |

Host addresses and connection names are examples.
The router is assumed to be configured already.

## Implementation

### Step 1 – Inspect Network Configuration

```bash
sudo -i
ip -br addr
ip route
nmcli connection show --active
```

### Step 2 – Verify Gateway Connectivity

```bash
ping -c 4 192.168.0.254
```

### Step 3 – Configure Temporary Static Route

```bash
ip route add 192.168.1.0/24 via 192.168.0.254
```

### Step 4 – Configure Persistent Static Route

```bash
nmcli connection modify ens160 \
+ipv4.routes "192.168.1.0/24 192.168.0.254"

nmcli connection modify ens160 \
connection.autoconnect yes

nmcli connection up ens160
```

### Step 5 – Verify Routing

```bash
ip route
ip route get 192.168.1.10
ping -c 4 192.168.1.10
```

### Alternative – Default Gateway

```bash
nmcli connection modify ens160 \
ipv4.gateway 192.168.0.254

nmcli connection up ens160
```

### Step 6 – Verify Persistence

```bash
reboot
```

After reboot:

```bash
ip route
ping -c 4 192.168.1.10
```

## Expected Results

- Persistent IPv4 route configured.
- Communication established between two subnets.
- Correct next-hop router selected.
- Network configuration retained after reboot.

## Skills Practiced

- Linux System Administration
- IPv4 Networking
- TCP/IP
- Static Routing
- Default Gateway Configuration
- NetworkManager
- Subnetting
- ICMP Troubleshooting
- Persistent Network Configuration

## Real-World Applications

- Enterprise network segmentation
- Data center networking
- Linux server administration
- Cloud infrastructure
- DevOps infrastructure management
- Network security troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 48
