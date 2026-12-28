# RHCSA Lab 70 – DNS Client Configuration

## Overview

This lab demonstrates persistent DNS client
configuration and hostname resolution on RHEL
using NetworkManager.

## Objectives

- Configure a DNS server.
- Make DNS configuration persistent.
- Resolve a fully qualified domain name.
- Verify DNS records.
- Troubleshoot DNS connectivity.
- Verify configuration after reboot.

## Environment

- RHEL 9/10
- NetworkManager
- nmcli
- bind-utils

## Configuration

| Component | Value |
|---|---|
| DNS Server | 172.24.254.254 |
| Hostname | server1.example.com |
| DNS Port | 53 UDP/TCP |
| Connection | ens160 (example) |

## Prerequisites

The DNS server must be reachable and contain
or resolve the requested DNS record.

Replace ens160 with the actual connection name.

## Step 1: Identify Network Connections

```bash
nmcli connection show
nmcli device status
```

## Step 2: Check Existing DNS Settings

```bash
cat /etc/resolv.conf
nmcli device show | grep DNS
```

## Step 3: Install DNS Utilities

```bash
sudo dnf install bind-utils -y
```

## Step 4: Configure Persistent DNS

```bash
sudo nmcli connection modify ens160 \
ipv4.dns "172.24.254.254" \
ipv4.ignore-auto-dns yes
```

## Step 5: Activate the Connection

```bash
sudo nmcli connection up ens160
```

## Step 6: Verify DNS Configuration

```bash
cat /etc/resolv.conf
nmcli device show | grep DNS
```

## Step 7: Test Hostname Resolution

```bash
host server1.example.com
nslookup server1.example.com
dig server1.example.com
```

## Step 8: Query DNS Server Directly

```bash
dig @172.24.254.254 server1.example.com
```

## Step 9: Test Connectivity

```bash
ping -c 4 172.24.254.254
ping -c 4 server1.example.com
```

## Step 10: Verify Persistence

```bash
sudo reboot
```

After restarting:

```bash
cat /etc/resolv.conf
host server1.example.com
```

## Expected Results

- Required DNS server configured.
- Hostname resolves successfully.
- DNS queries return valid records.
- DNS configuration persists after reboot.

## Skills Practiced

- Linux Network Administration
- DNS Client Configuration
- NetworkManager
- Hostname Resolution
- DNS Troubleshooting
- Persistent Network Configuration
- Network Connectivity Testing

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 70
