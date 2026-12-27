# RHCSA Lab 17 - EXT4 Partition and Persistent Mounting

## Overview

This hands-on RHCSA lab demonstrates Linux disk
partitioning, EXT4 filesystem creation, UUID-based
persistent mounting, and storage verification.

## Lab Requirements

- Partition Size: 512 MiB
- Filesystem: EXT4
- Mount Point: /mnt/data
- Partitioning Tool: fdisk
- Persistent Configuration: /etc/fstab
- Operating System: RHEL

## Objectives

- Identify available storage devices.
- Create a 512 MiB partition.
- Format the partition using EXT4.
- Configure a filesystem mount point.
- Configure UUID-based persistent mounting.
- Verify filesystem capacity and accessibility.
- Verify automatic mounting after reboot.

## Storage Discovery

```bash
lsblk
lsblk -f
sudo fdisk -l
```

## Partition Creation

Use only a verified unused lab disk.

```bash
sudo fdisk /dev/sdb
```

Create a new partition with a size of +512M,
preview the partition table, and save changes.

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

## Filesystem Creation

```bash
sudo mkfs.ext4 /dev/sdb1
lsblk -f
```

## Mount Point Configuration

```bash
sudo mkdir -p /mnt/data
sudo blkid /dev/sdb1
```

## Persistent Mounting

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo vi /etc/fstab
```

Add the actual filesystem UUID:

```text
UUID=YOUR_ACTUAL_UUID /mnt/data ext4 defaults 0 2
```

Ensure no conflicting mount entries exist.

## Apply Configuration

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
```

## Verification

```bash
lsblk -f
df -hT /mnt/data
findmnt --mountpoint /mnt/data
sudo fdisk -l /dev/sdb
```

## Read and Write Test

```bash
echo "RHCSA Lab 17 - Storage Test" | sudo tee /mnt/data/test.txt
cat /mnt/data/test.txt
```

## Reboot Verification

```bash
sudo reboot
```

After reboot:

```bash
findmnt --mountpoint /mnt/data
df -hT /mnt/data
cat /mnt/data/test.txt
```

## Expected Results

- 512 MiB partition created.
- EXT4 filesystem configured.
- Filesystem mounted at /mnt/data.
- UUID-based persistent mounting configured.
- Filesystem automatically mounted after reboot.
- Existing test data remains accessible.

## Skills Practiced

- Linux system administration
- Disk partitioning
- GPT and MBR partition management
- EXT4 filesystem administration
- UUID-based mounting
- Persistent storage configuration
- Filesystem verification
- Linux storage troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
