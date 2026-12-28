# RHCSA Lab 64 – Persistent DNS Configuration

## Overview

This lab demonstrates how to configure persistent
DNS name resolution on RHEL 9/10 using
NetworkManager and nmcli.

## Lab Requirements

- Network: 192.168.0.0/24
- DNS Server: 192.168.0.254
- Target Hostname: server1.example.com
- Configuration must persist after reboot.

## Objectives

- Identify active network connections.
- Configure a custom DNS nameserver.
- Ignore DHCP-provided IPv4 DNS servers.
- Apply persistent network configuration.
- Verify hostname resolution.
- Troubleshoot DNS connectivity.

## Step 1: Identify Network Connections

```bash
ip -br addr
nmcli connection show --active
```

## Step 2: Configure DNS

Replace ens160 with the actual connection name.

```bash
sudo nmcli con mod ens160 ipv4.dns 192.168.0.254
sudo nmcli con mod ens160 ipv4.ignore-auto-dns yes
```

## Step 3: Apply Configuration

```bash
sudo nmcli con up ens160
```

## Step 4: Verify DNS Settings

```bash
cat /etc/resolv.conf
nmcli device show | grep DNS
```

## Step 5: Install DNS Utilities

```bash
sudo dnf install -y bind-utils
```

## Step 6: Test Name Resolution

```bash
host server1.example.com
dig server1.example.com
dig @192.168.0.254 server1.example.com
getent hosts server1.example.com
```

## Step 7: Verify Persistence

```bash
sudo reboot
```

After restarting:

```bash
cat /etc/resolv.conf
host server1.example.com
```

## Expected Results

- The required DNS server is configured.
- DNS configuration persists after reboot.
- The target hostname resolves successfully
  when the DNS server and record are available.

## Skills Practiced

- Linux System Administration
- NetworkManager
- nmcli
- DNS Configuration
- TCP/IP Networking
- Hostname Resolution
- Network Troubleshooting
- Persistent System Configuration

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 64
