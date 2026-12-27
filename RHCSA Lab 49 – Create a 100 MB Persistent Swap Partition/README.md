# RHCSA Lab 49 – Persistent 100 MB Swap Partition

## Overview

This lab demonstrates how to create and configure
a persistent 100 MiB swap partition on RHEL 9/10.

## Objectives

- Identify available disk storage.
- Create a 100 MiB Linux swap partition.
- Initialize and activate swap space.
- Configure UUID-based persistent swap.
- Preserve existing swap partitions.
- Verify swap activation after reboot.

## Environment

- Operating System: RHEL 9/10
- Example Disk: /dev/sdb
- Example Partition: /dev/sdb1
- Swap Size: 100 MiB
- Configuration: /etc/fstab

## Implementation

### Inspect Available Storage

```bash
lsblk
swapon --show
free -m
```

### Create Partition

```bash
fdisk /dev/sdb
```

Create a 100 MiB partition and select the
Linux swap partition type.

```bash
partprobe /dev/sdb
lsblk /dev/sdb
```

### Initialize and Activate Swap

```bash
mkswap /dev/sdb1
swapon /dev/sdb1
```

### Configure Persistent Swap

```bash
blkid /dev/sdb1
cp -a /etc/fstab /etc/fstab.bak
vim /etc/fstab
```

Add the actual partition UUID:

```text
UUID=<actual-uuid> none swap defaults 0 0
```

### Verify Configuration

```bash
systemctl daemon-reload
findmnt --verify --verbose
swapon -a
swapon --show
free -m
```

### Verify Persistence

```bash
reboot
```

After reboot:

```bash
swapon --show
free -m
lsblk -f
```

## Expected Results

- A new 100 MiB swap partition is created.
- Existing swap partitions remain unchanged.
- The new swap partition is active.
- Swap activates automatically after reboot.

## Skills Practiced

- Linux System Administration
- Disk Partitioning
- Swap Management
- Virtual Memory Management
- UUID-based Configuration
- Persistent Storage Configuration
- Linux Troubleshooting

## Real-World Applications

- Linux server memory management
- Enterprise infrastructure administration
- Data center operations
- Cloud virtual machine administration
- System reliability engineering

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 49
