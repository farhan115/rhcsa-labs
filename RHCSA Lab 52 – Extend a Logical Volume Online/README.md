# RHCSA Lab 52 – Online LVM Expansion

## Overview

This lab demonstrates how to extend an
existing logical volume from 100 MiB to
300 MiB without unmounting the filesystem
or interrupting storage availability.

## Environment

- OS: RHEL 9/10
- Volume Group: test0
- Logical Volume: testvolume1
- Device: /dev/test0/testvolume1
- Initial Size: 100 MiB
- Additional Storage: 200 MiB
- Final Size: 300 MiB
- Example Mount Point: /mnt/testvolume1

## Objectives

- Inspect existing logical volumes.
- Verify available volume group capacity.
- Identify the filesystem type.
- Extend logical storage online.
- Expand ext4 or XFS filesystems.
- Verify data integrity.
- Validate persistent mounting.

## Implementation

### 1. Inspect Storage

```bash
lsblk -f
lvs
vgs
df -hT
lvdisplay /dev/test0/testvolume1
```

### 2. Verify Available Space

```bash
vgs test0
```

Ensure sufficient free extents exist for
the additional 200 MiB.

### 3. Extend Logical Volume

```bash
lvextend -L +200M /dev/test0/testvolume1
```

### 4. Expand Filesystem

For ext4:

```bash
resize2fs /dev/test0/testvolume1
```

For XFS:

```bash
xfs_growfs /mnt/testvolume1
```

### Alternative Combined Method

Use this instead of Steps 3 and 4:

```bash
lvextend -r -L +200M /dev/test0/testvolume1
```

### 5. Verify Results

```bash
lvs
df -hT
lsblk -f
```

### 6. Verify Data Integrity

Compare file checksums recorded before
the expansion:

```bash
sha256sum -c /root/lab52-checksum.txt
```

### 7. Verify Persistence

```bash
findmnt --verify
mount -a
```

## Expected Results

- Logical volume expanded to 300 MiB.
- Storage capacity increased by 200%.
- Filesystem expanded successfully.
- Existing data preserved.
- No filesystem unmount required.
- No system reboot required.

## Skills Practiced

- Linux Logical Volume Management
- Online Storage Expansion
- ext4 Filesystem Administration
- XFS Filesystem Administration
- Storage Capacity Management
- Data Integrity Verification
- Persistent Filesystem Mounting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 52
