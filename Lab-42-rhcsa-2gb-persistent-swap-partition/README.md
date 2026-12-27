# RHCSA Lab 42 – 2 GiB Persistent Swap Partition

## Overview

This hands-on lab demonstrates Linux swap management,
disk partitioning, UUID-based persistent configuration,
and virtual memory administration on RHEL 9/10.

## Lab Objectives

- Identify existing disks and swap partitions.
- Create an additional 2 GiB partition.
- Configure the partition as Linux swap.
- Activate the new swap partition.
- Configure automatic activation using /etc/fstab.
- Preserve all existing swap partitions.
- Verify swap availability after reboot.

## Environment

- Operating System: RHEL 9/10
- Additional Swap Size: 2 GiB
- Example Disk: /dev/sdb
- Example Partition: /dev/sdb1
- Configuration File: /etc/fstab

## Implementation

### Step 1 – Check Existing Swap

```bash
sudo -i
lsblk -f
swapon --show
free -h
cat /etc/fstab
```

Record the original swap configuration.

### Step 2 – Create a New Partition

```bash
fdisk /dev/sdb
```

Create a 2 GiB partition using available disk space.
Select the appropriate Linux swap partition type.

Warning: Verify the actual disk and partition names.
Do not modify existing partitions.

### Step 3 – Update Partition Table

```bash
partprobe /dev/sdb
lsblk /dev/sdb
```

### Step 4 – Initialize Swap

```bash
mkswap /dev/sdb1
```

### Step 5 – Activate Swap

```bash
swapon /dev/sdb1
swapon --show
free -h
```

### Step 6 – Identify UUID

```bash
blkid /dev/sdb1
```

### Step 7 – Configure Persistent Swap

```bash
cp -a /etc/fstab /etc/fstab.bak
vim /etc/fstab
```

Add the following entry using the actual UUID:

```text
UUID=<actual-uuid> none swap defaults 0 0
```

Preserve all existing swap entries.

### Step 8 – Validate Configuration

```bash
systemctl daemon-reload
findmnt --verify
swapon -a
swapon --show
free -h
```

### Step 9 – Verify Reboot Persistence

```bash
reboot
```

After reboot:

```bash
sudo swapon --show
free -h
lsblk -f
cat /etc/fstab
```

## Expected Results

- Additional 2 GiB swap partition created.
- Existing swap partitions remain unchanged.
- New swap partition successfully activated.
- UUID-based persistent configuration established.
- Both original and additional swap remain
  available after reboot.

## Interview Questions and Answers

### What is swap?

Swap is disk-backed virtual memory that allows Linux
to move memory pages out of physical RAM.

### What is mkswap?

A command that initializes a device or file
for use as Linux swap space.

### What is swapon?

A command used to activate swap devices or files.

### What is swapoff?

A command used to deactivate swap devices or files.

### Why use UUID in /etc/fstab?

UUID provides a persistent device identifier even
when device names change.

### What is the purpose of partprobe?

It informs the kernel about partition table changes.

### Can Linux use multiple swap partitions?

Yes. Linux supports multiple active swap areas.

### What is the difference between mount -a
and swapon -a?

mount -a mounts configured filesystems.
swapon -a activates configured swap areas.

### How do you check swap usage?

Use swapon --show or free -h.

### Is swap faster than RAM?

No. Disk-backed swap is considerably slower
than physical RAM.

## Skills Practiced

- Linux System Administration
- Disk Partitioning
- Swap Management
- Virtual Memory Administration
- UUID-Based Configuration
- Persistent Storage Configuration
- Linux Troubleshooting
- RHCSA EX200 Preparation

## Real-World Applications

- Enterprise Linux server administration
- Memory resource management
- Server capacity planning
- Cloud infrastructure administration
- DevOps infrastructure management

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 42
