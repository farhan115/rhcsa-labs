# RHCSA Lab 41 – Static IPv4, Hostname, Gateway and DNS

## Overview

This lab demonstrates persistent Linux network
configuration using NetworkManager and nmcli.

## Lab Objectives

- Configure a fully qualified hostname.
- Assign a static IPv4 address.
- Configure a default gateway.
- Configure DNS and DNS search domains.
- Enable automatic network connection.
- Verify network connectivity and reboot persistence.

## Environment

- Operating System: RHEL 9/10
- Hostname: dtop5.dn.ws.com
- IPv4 Address: 172.28.10.5/24
- Subnet Mask: 255.255.255.0
- Gateway: 172.28.10.1
- DNS Server: 172.28.10.1
- Search Domain: dn.ws.com

Note: The original question specifies /4, but its
solution uses /24. This lab follows /24.

## Implementation

### Step 1 – Identify Network Interfaces

```bash
sudo -i
nmcli device status
nmcli connection show
ip -br addr
```

### Step 2 – Configure Hostname

```bash
hostnamectl set-hostname dtop5.dn.ws.com
hostnamectl
```

### Step 3 – Configure Static IPv4

Replace ens160 with the actual connection name.

```bash
nmcli connection modify ens160 \
ipv4.method manual \
ipv4.addresses 172.28.10.5/24 \
ipv4.gateway 172.28.10.1 \
ipv4.dns 172.28.10.1 \
ipv4.dns-search dn.ws.com \
connection.autoconnect yes
```

### Step 4 – Activate Connection

```bash
nmcli connection up ens160
```

Use the VM console because changing the IP address
may disconnect remote SSH sessions.

### Step 5 – Verify Configuration

```bash
hostnamectl
ip -4 addr
ip route
cat /etc/resolv.conf
nmcli connection show ens160
```

### Step 6 – Test Connectivity

```bash
ping -c 4 172.28.10.1
getent hosts dtop5.dn.ws.com
```

### Step 7 – Verify Reboot Persistence

```bash
reboot
```

After reboot:

```bash
hostnamectl
ip -4 addr
ip route
cat /etc/resolv.conf
nmcli connection show --active
```

## Expected Results

- Hostname configured successfully.
- Static IPv4 address assigned.
- Default gateway configured.
- DNS server and search domain configured.
- Network connection automatically activates.
- Configuration persists after reboot.

## Interview Questions and Answers

### What is NetworkManager?

A Linux service that manages network devices,
connections, IP addresses, routes, and DNS.

### What is nmcli?

A command-line interface for NetworkManager.

### What is a static IP address?

A manually configured IP address that does not
depend on DHCP for assignment.

### What is a default gateway?

A router used to reach destinations outside
the local network.

### What does /24 mean?

The first 24 bits identify the network.
The subnet mask is 255.255.255.0.

### What is DNS?

DNS translates domain names into IP addresses.

### What is an FQDN?

A Fully Qualified Domain Name identifies a host
within its complete DNS domain.

### What does connection.autoconnect yes do?

It allows NetworkManager to automatically activate
the connection when appropriate, including startup.

### Where are NetworkManager profiles stored?

Modern RHEL systems typically store keyfile profiles
under /etc/NetworkManager/system-connections/.

### How do you verify the default gateway?

Use the ip route command.

## Skills Practiced

- Linux System Administration
- NetworkManager
- nmcli
- Static IPv4 Configuration
- DNS Configuration
- Hostname Management
- Network Troubleshooting
- Persistent Network Configuration
- RHCSA EX200 Preparation

## Real-World Applications

- Enterprise Linux server deployment
- Data center network configuration
- Cloud infrastructure administration
- DevOps infrastructure management
- Network connectivity troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 41
