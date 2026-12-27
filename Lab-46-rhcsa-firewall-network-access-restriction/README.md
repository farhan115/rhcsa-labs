# RHCSA Lab 46 – Firewall Configuration and Network Access Restriction

## Overview

This hands-on Linux administration lab demonstrates
source-based network access control using Firewalld
on RHEL 9/10.

The objective is to reject incoming traffic from
172.25.0.0/16 while preserving existing firewall
policies for other networks.

## Objectives

- Install and configure Firewalld.
- Identify active firewall zones.
- Configure IPv4 source-based filtering.
- Reject traffic from a restricted subnet.
- Configure persistent firewall rules.
- Verify runtime and permanent configurations.
- Validate firewall persistence after reboot.

## Environment

- Operating System: RHEL 9/10
- Firewall: Firewalld
- Firewall Backend: nftables
- Local Network: 172.24.0.0/16
- Restricted Network: 172.25.0.0/16
- Firewall Action: REJECT

## Implementation

### Step 1 – Install Firewalld

```bash
sudo -i
dnf install -y firewalld
systemctl enable --now firewalld
```

### Step 2 – Inspect Firewall Configuration

```bash
firewall-cmd --state
firewall-cmd --get-active-zones
firewall-cmd --list-all
```

### Step 3 – Configure Network Restriction

The following example assumes the incoming
interface belongs to the public zone.

```bash
firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="172.25.0.0/16" reject'
```

### Step 4 – Apply Configuration

```bash
firewall-cmd --reload
```

### Step 5 – Verify Configuration

```bash
firewall-cmd --zone=public --list-rich-rules
firewall-cmd --permanent --zone=public --list-rich-rules
firewall-cmd --zone=public --list-all
```

### Step 6 – Verify Persistence

```bash
reboot
```

After reboot:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --zone=public --list-rich-rules
systemctl is-enabled firewalld
```

## Expected Results

- Firewalld is running and enabled.
- Traffic from 172.25.0.0/16 is rejected.
- Existing access policies are preserved.
- Firewall rules persist after reboot.
- Runtime and permanent rules are consistent.

## Skills Practiced

- Linux System Administration
- Network Security
- Firewalld Administration
- IPv4 Subnet Filtering
- CIDR Addressing
- Rich Rules
- Network Access Control
- Firewall Troubleshooting
- System Hardening
- RHCSA EX200 Preparation

## Real-World Applications

- Enterprise server protection
- Network segmentation
- Restricted subnet access
- Infrastructure security
- Linux security administration
- DevOps and cloud security
- Defense-in-depth implementation

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 46
