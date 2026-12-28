# RHCSA Lab 77 – Persistent ISO Image Mount

## Overview

This lab demonstrates how to mount an ISO image
using a Linux loop device and configure persistent
mounting through /etc/fstab.

## Environment

- RHEL 9/10
- Linux Terminal
- ISO9660 Filesystem
- Loop Devices
- Vim Editor

## Objectives

- Understand ISO images and loop devices.
- Create a filesystem mount point.
- Mount an ISO image manually.
- Configure persistent mounting.
- Validate configuration after reboot.

## Lab Requirements

| Parameter | Value |
|---|---|
| ISO Image | /root/examine.iso |
| Mount Point | /mnt/iso |
| Filesystem | iso9660 |
| Mount Options | loop,ro |

## Step 1: Verify ISO Image

```bash
sudo -i
ls -lh /root/examine.iso
file /root/examine.iso
```

## Step 2: Create Mount Point

```bash
mkdir -p /mnt/iso
```

## Step 3: Mount ISO Image

```bash
mount -t iso9660 -o loop,ro /root/examine.iso /mnt/iso
```

## Step 4: Configure Persistent Mounting

```bash
cp -a /etc/fstab /etc/fstab.bak
vim /etc/fstab
```

Add:

```fstab
/root/examine.iso /mnt/iso iso9660 loop,ro 0 0
```

## Step 5: Test Configuration

```bash
umount /mnt/iso
systemctl daemon-reload
findmnt --verify --verbose
mount -a
```

## Step 6: Verify Mount

```bash
findmnt /mnt/iso
df -Th /mnt/iso
ls -l /mnt/iso
losetup -a
```

## Step 7: Verify Persistence

```bash
reboot
```

After reboot:

```bash
findmnt /mnt/iso
df -Th /mnt/iso
```

## Expected Results

- ISO image mounted successfully.
- Filesystem type is ISO9660.
- Filesystem is mounted read-only.
- Mount configuration persists after reboot.

## Key Concepts

- ISO images
- Loop devices
- ISO9660 filesystems
- Persistent mounting
- Filesystem configuration
- Linux storage administration

## Skills Practiced

- Linux System Administration
- Filesystem Management
- Storage Administration
- Configuration Management
- Troubleshooting
- System Verification

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 77
