# RHCSA Lab 36 - Persistent 500 MiB Swap Partition

## Overview

This hands-on lab demonstrates Linux disk
partitioning, swap initialization, persistent
storage configuration, and boot-time swap
activation on Red Hat Enterprise Linux.

## Objectives

- Create an additional 500 MiB swap partition.
- Preserve existing swap partitions.
- Initialize and activate the new swap.
- Configure persistent swap using UUID.
- Verify automatic activation after reboot.

## Environment

- Operating System: RHEL 9/10
- Example Disk: /dev/sdb
- Example Partition: /dev/sdb1
- Swap Size: 500 MiB
- Configuration File: /etc/fstab

## Step 1 - Inspect Existing Storage

```bash
lsblk
sudo fdisk -l
sudo swapon --show
free -h
cat /etc/fstab
```

## Step 2 - Create a Partition

```bash
sudo fdisk /dev/sdb
```

Create a new 500 MiB partition in unallocated
space and select the Linux swap partition type.

Verify the partition table before saving.

Never modify existing partitions.

## Step 3 - Reload Partition Table

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

## Step 4 - Initialize Swap

Verify that the target is the new partition.

```bash
sudo mkswap /dev/sdb1
```

## Step 5 - Activate Swap

```bash
sudo swapon /dev/sdb1
sudo swapon --show
```

## Step 6 - Identify UUID

```bash
sudo blkid /dev/sdb1
```

## Step 7 - Configure Persistent Swap

```bash
sudo cp -a /etc/fstab /etc/fstab.lab36.bak
sudo vim /etc/fstab
```

Append the following entry using the actual UUID:

```text
UUID=YOUR-SWAP-UUID none swap defaults 0 0
```

Preserve all existing swap entries.

## Step 8 - Validate Configuration

```bash
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
```

If sufficient memory is available, test only
the new swap partition:

```bash
sudo swapoff /dev/sdb1
sudo swapon -a
sudo swapon --show
```

## Step 9 - Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
sudo swapon --show
free -h
lsblk -f
```

## Command Explanations

- fdisk: Manages disk partitions.
- partprobe: Reloads partition information.
- mkswap: Initializes swap space.
- swapon: Activates swap space.
- swapoff: Deactivates swap space.
- blkid: Displays device UUID and type.
- free: Displays memory and swap utilization.
- lsblk: Displays block devices.
- findmnt: Validates storage configuration.

## Expected Results

- New 500 MiB swap partition is available.
- Existing swap partitions remain unchanged.
- New swap activates automatically at boot.
- UUID-based configuration is persistent.
- System restarts successfully.

## Real-World Applications

- Linux memory management
- Server capacity expansion
- Infrastructure administration
- Persistent storage management
- System reliability and troubleshooting

## Skills Practiced

- Linux system administration
- Disk partitioning
- Swap management
- UUID-based storage configuration
- Systemd administration
- Boot-time configuration
- RHCSA EX200 preparation

## Author

Farhan Muntasir
