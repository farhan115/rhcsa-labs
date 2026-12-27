# RHCSA Lab 53 – LVM Physical Volume Expansion

## Overview

This lab demonstrates how to expand an existing
logical volume using unallocated disk space when
the volume group has insufficient free capacity.

## Environment

- Operating System: RHEL 9/10
- Volume Group: test0
- Logical Volume: lvtestvolume
- Mount Point: /data
- Initial Capacity: 2 GiB
- Additional Capacity: 5 GiB
- Target Capacity: 7 GiB
- Example New Partition: /dev/sdb2

## Objectives

- Identify unallocated disk space.
- Create a Linux LVM partition.
- Initialize a physical volume.
- Extend an existing volume group.
- Expand a logical volume online.
- Resize the filesystem.
- Verify data integrity and persistence.

## Implementation

### 1. Inspect Storage

```bash
lsblk -f
pvs
vgs
lvs
df -hT
fdisk -l
```

### 2. Create a New Partition

```bash
fdisk /dev/sdb
partprobe /dev/sdb
lsblk /dev/sdb
```

Create a Linux LVM partition with sufficient
capacity for 5 GiB of usable LVM extents.

Confirm the new partition before proceeding.

### 3. Initialize Physical Volume

```bash
pvcreate /dev/sdb2
pvs
```

### 4. Extend Volume Group

```bash
vgextend test0 /dev/sdb2
vgs test0
```

### 5. Extend Logical Volume and Filesystem

```bash
lvextend -r -L +5G /dev/test0/lvtestvolume
```

### 6. Verify Storage

```bash
pvs
vgs
lvs
lsblk -f
df -hT /data
findmnt /data
```

### 7. Verify Data Integrity

Compare checksums recorded before expansion.

```bash
sha256sum -c /root/lab53-checksum.txt
```

### 8. Verify Persistent Configuration

```bash
cat /etc/fstab
findmnt --verify
```

## Expected Results

- New Linux LVM partition created.
- Physical volume initialized.
- Existing volume group expanded.
- Logical volume increased from 2 GiB to 7 GiB.
- Allocated capacity increased by 250%.
- Filesystem expanded successfully.
- Existing data preserved.
- Persistent mount configuration maintained.

## Skills Practiced

- Linux Disk Partitioning
- Physical Volume Management
- Volume Group Expansion
- Logical Volume Management
- Online Storage Expansion
- ext4 and XFS Administration
- Data Integrity Verification
- Persistent Storage Management

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 53
