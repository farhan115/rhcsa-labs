# RHCSA Lab 61 – Persistent Disk Partition Mount

## Overview

This lab demonstrates Linux disk partitioning,
filesystem creation, and persistent mounting
using fdisk, EXT3, UUID, and /etc/fstab.

## Environment

- Operating System: RHEL 9/10
- Example Disk: /dev/sdb
- Example Partition: /dev/sdb1
- Partition Size: 100 MiB
- Filesystem: EXT3
- Mount Point: /data

## Objectives

- Identify available storage devices.
- Create a 100 MiB partition.
- Format the partition with EXT3.
- Configure a mount point.
- Identify the filesystem UUID.
- Configure persistent mounting.
- Verify filesystem accessibility after reboot.

## Implementation

### Identify Available Disks

```bash
sudo -i
lsblk
lsblk -f
fdisk -l
```

### Create Partition

```bash
fdisk /dev/sdb
```

Create a new 100 MiB partition using +100M.
Verify the partition table before saving.

```bash
partprobe /dev/sdb
lsblk /dev/sdb
```

### Create Filesystem

Confirm the partition is new and unused.

```bash
mkfs.ext3 /dev/sdb1
mkdir -p /data
blkid /dev/sdb1
```

### Configure Persistent Mounting

```bash
cp -a /etc/fstab /etc/fstab.lab61.bak
vim /etc/fstab
```

Add the following entry with the actual UUID:

```text
UUID=YOUR-UUID /data ext3 defaults 0 2
```

### Apply Configuration

```bash
systemctl daemon-reload
findmnt --verify --verbose
mount /data
```

### Verify Configuration

```bash
lsblk -f
df -hT /data
findmnt /data
```

### Test Data Accessibility

```bash
echo "RHCSA Lab 61 - Partition Test" > /data/lab61.txt
cat /data/lab61.txt
```

### Verify Persistence

```bash
reboot
```

After reboot:

```bash
findmnt /data
df -hT /data
cat /data/lab61.txt
```

## Expected Results

- A new 100 MiB partition is created.
- EXT3 filesystem is configured.
- Filesystem is mounted on /data.
- UUID-based persistent mounting is configured.
- Filesystem mounts automatically after reboot.
- Test data remains accessible.

## Skills Practiced

- Linux System Administration
- Disk Partition Management
- Filesystem Administration
- Persistent Storage Configuration
- UUID-Based Mounting
- Linux Storage Troubleshooting
- System Reboot Verification

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 61
