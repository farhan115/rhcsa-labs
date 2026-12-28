# RHCSA Lab 107 – Persistent 754 MB Swap Partition

## Overview

This lab demonstrates how to create, configure, and activate
an additional 754 MiB swap partition on RHEL 9/10 while
preserving existing swap partitions.

The new swap partition is configured to activate automatically
after a system reboot using a UUID-based /etc/fstab entry.

## Lab Environment

- Operating System: RHEL 9/10
- Topic: Linux Storage Management
- Difficulty: Intermediate
- Estimated Time: 10–15 minutes
- Tools: fdisk, mkswap, swapon, blkid, lsblk

## Lab Requirements

- Create an additional 754 MB swap partition.
- Configure persistent swap activation after reboot.
- Preserve all existing swap partitions.
- Verify the new swap configuration.

## Step 1: Check Existing Storage and Swap

```bash
lsblk -f
sudo fdisk -l
swapon --show
free -h
```

### Explanation

- lsblk -f: Displays disks, partitions, and filesystems.
- fdisk -l: Lists available disks and partition tables.
- swapon --show: Displays currently active swap devices.
- free -h: Displays memory and swap usage.

## Step 2: Create a New Partition

```bash
sudo fdisk /dev/sdb
```

Note: /dev/sdb is an example disk. Verify the actual disk
and available unallocated space before proceeding.

Inside fdisk:

| Input | Purpose |
|---|---|
| p | Display existing partitions |
| n | Create a new partition |
| Enter | Accept default partition number |
| Enter | Accept default first sector |
| +754M | Allocate 754 MiB |
| t | Change partition type |
| L | List partition types |
| Linux swap | Select swap partition type |
| p | Verify partition configuration |
| w | Save changes |

For MBR partitions, the Linux swap type is 82.
For GPT partitions, select Linux swap from the available list.

## Step 3: Reload the Partition Table

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

Expected example:

```text
NAME   SIZE TYPE
sdb     10G disk
└─sdb1 754M part
```

## Step 4: Initialize the Swap Partition

```bash
sudo mkswap /dev/sdb1
```

The mkswap command initializes the newly created partition
as Linux swap space and generates a unique UUID.

Warning: Verify the partition name before running mkswap.
Never format an existing data or swap partition.

## Step 5: Activate the New Swap Partition

```bash
sudo swapon /dev/sdb1
```

Verify:

```bash
swapon --show
free -h
```

The new swap partition should appear alongside the
existing swap devices.

## Step 6: Obtain the Partition UUID

```bash
sudo blkid /dev/sdb1
```

Example output:

```text
/dev/sdb1: UUID="a1234567-b123-4567-8901-abcdef123456" TYPE="swap"
```

Using UUID provides persistent device identification even
when disk device names change.

## Step 7: Configure Persistent Swap

Back up the existing configuration:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

Edit the configuration file:

```bash
sudo vim /etc/fstab
```

Append the following entry using the actual partition UUID:

```text
UUID=<actual-uuid> none swap defaults 0 0
```

Do not remove or modify existing swap entries.

### Fstab Field Explanation

| Field | Purpose |
|---|---|
| UUID | Unique partition identifier |
| none | No directory mount point required |
| swap | Swap filesystem type |
| defaults | Standard activation options |
| 0 | Disable dump backup |
| 0 | Disable filesystem checks |

## Step 8: Validate the Configuration

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo swapon -a
swapon --show
free -h
```

The swapon -a command activates swap devices configured
in /etc/fstab.

Unlike regular filesystems, swap does not require mount -a.

## Step 9: Verify Persistence After Reboot

```bash
sudo reboot
```

After logging back in:

```bash
swapon --show
free -h
lsblk -f
```

Confirm that the additional swap partition is active
and all original swap partitions remain unchanged.

## Commands Used

| Command | Purpose |
|---|---|
| lsblk | Display block devices |
| fdisk | Manage disk partitions |
| partprobe | Reload partition table |
| mkswap | Initialize swap space |
| swapon | Activate swap space |
| swapon -a | Activate configured swap devices |
| blkid | Retrieve partition UUID |
| free -h | Display memory and swap usage |
| findmnt --verify | Validate fstab configuration |
| reboot | Restart the operating system |

## Interview Questions and Answers

### Q1. What is swap space?

Swap is disk-based storage used by Linux to support
virtual memory management.

### Q2. How do you initialize a swap partition?

```bash
sudo mkswap /dev/sdb1
```

### Q3. How do you activate a swap partition?

```bash
sudo swapon /dev/sdb1
```

### Q4. How do you make swap persistent?

Add a swap entry to /etc/fstab using the partition UUID.

### Q5. Can Linux use multiple swap partitions?

Yes. Linux supports multiple swap partitions and swap
files simultaneously.

### Q6. What is the difference between mkswap and swapon?

mkswap initializes swap space, while swapon activates it.

### Q7. Why is UUID preferred over a device name?

UUID provides persistent identification even when device
names change after reboot.

### Q8. How do you display active swap devices?

```bash
swapon --show
```

### Q9. How do you deactivate a swap partition?

```bash
sudo swapoff /dev/sdb1
```

This command is not required for this lab because existing
swap resources must remain active and unchanged.

### Q10. What is the difference between RAM and swap?

RAM is physical memory with faster access speeds.
Swap uses storage devices and is generally slower than RAM.

## Skills Practiced

- Linux system administration
- Disk partition management
- Virtual memory management
- Swap configuration
- UUID-based storage configuration
- Persistent fstab configuration
- Storage troubleshooting
- System reboot validation
- Existing resource preservation

## Lab Completion Checklist

- [ ] Verified existing swap partitions.
- [ ] Identified available disk space.
- [ ] Created a 754 MiB partition.
- [ ] Configured Linux swap partition type.
- [ ] Initialized the swap partition.
- [ ] Activated the additional swap.
- [ ] Configured persistent swap using UUID.
- [ ] Verified configuration after reboot.
- [ ] Confirmed existing swap remains unchanged.

## Resume Bullet

- Configured an additional 754 MiB persistent swap partition
  on RHEL using disk partitioning, UUID-based fstab
  configuration, and swap management utilities while
  preserving existing storage resources and validating
  persistence after reboot.

## Conclusion

This lab demonstrates essential Linux storage and virtual
memory administration skills, including disk partitioning,
swap initialization, persistent configuration, and system
verification relevant to RHCSA certification preparation.
