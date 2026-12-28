# RHCSA Lab 69 – Static IP and Default Gateway

## Overview

This lab demonstrates how to configure persistent
IPv4 addressing and a default gateway on RHEL
using NetworkManager.

The objective is to establish communication between
two different IPv4 networks.

## Environment

- RHEL 9/10
- NetworkManager
- nmcli
- iproute2
- ICMP

## Network Configuration

| Component | Value |
|---|---|
| Client IP | 172.24.0.5 |
| Subnet Prefix | /16 |
| Subnet Mask | 255.255.0.0 |
| Gateway | 172.24.254.254 |
| Destination | 172.25.254.254 |
| Source Network | 172.24.0.0/16 |
| Destination Network | 172.25.0.0/16 |

## Prerequisites

The gateway and destination must exist in the
lab environment.

The connection name ens160 is an example.
Replace it with the actual connection name.

## Step 1: Identify Network Interfaces

```bash
ip -br addr
nmcli device status
nmcli connection show
```

## Step 2: Configure Static IPv4 Addressing

```bash
sudo nmcli connection modify ens160 \
ipv4.addresses 172.24.0.5/16 \
ipv4.gateway 172.24.254.254 \
ipv4.method manual \
connection.autoconnect yes
```

## Step 3: Activate the Connection

```bash
sudo nmcli connection up ens160
```

## Step 4: Verify Network Configuration

```bash
ip -br addr
ip route
```

## Step 5: Test Gateway Connectivity

```bash
ping -c 4 172.24.254.254
```

## Step 6: Test Destination Connectivity

```bash
ping -c 4 172.25.254.254
```

## Step 7: Verify Routing Decisions

```bash
ip route get 172.25.254.254
```

## Step 8: Verify Persistence

```bash
sudo reboot
```

After restarting:

```bash
ip -br addr
ip route
ping -c 4 172.25.254.254
```

## Alternative Static Route

A specific route can be configured instead of
changing an existing default gateway.

```bash
sudo nmcli connection modify ens160 \
+ipv4.routes "172.25.0.0/16 172.24.254.254"

sudo nmcli connection up ens160
```

## Expected Results

- Static IPv4 address configured successfully.
- Correct /16 subnet prefix assigned.
- Default gateway configured.
- Destination reachable through the gateway.
- Network configuration persists after reboot.
- Routing decisions verified using ip route.

## Skills Practiced

- Linux Network Administration
- NetworkManager Configuration
- Static IPv4 Addressing
- CIDR and Subnetting
- Default Gateway Configuration
- Static Routing
- ICMP Connectivity Testing
- Network Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 69
