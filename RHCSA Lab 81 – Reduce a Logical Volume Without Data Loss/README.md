# RHCSA Lab 81 – Reduce LVM Without Data Loss

## Overview

This lab demonstrates how to safely reduce an
existing EXT4 logical volume without losing data.

## Environment

- RHEL 9/10
- Volume Group: VGSRV
- Logical Volume: shrink
- Mount Point: /shrink
- Filesystem: EXT4
- Initial Size: 320 MiB
- Target Size: 220 MiB

## Objectives

- Inspect existing LVM storage.
- Verify filesystem type and capacity.
- Check filesystem consistency.
- Reduce the filesystem safely.
- Reduce logical volume capacity.
- Verify data integrity using SHA-256.

## Inspect Storage

```bash
lsblk -f
pvs
vgs
lvs
df -Th /shrink
findmnt /shrink
```

## Data Integrity Test

Back up important data to separate storage.

```bash
echo "RHCSA Lab 81 - Data Integrity Test" > /shrink/lab81.txt

sha256sum /shrink/lab81.txt > /root/lab81-checksum.txt
```

## Unmount Filesystem

```bash
cd /
umount /shrink
```

## Check Filesystem

```bash
e2fsck -f /dev/VGSRV/shrink
resize2fs -P /dev/VGSRV/shrink
```

## Reduce Filesystem

```bash
resize2fs /dev/VGSRV/shrink 220M
```

Continue only if the filesystem resize succeeds.

## Reduce Logical Volume

```bash
lvreduce -L 220M /dev/VGSRV/shrink
```

## Remount Filesystem

```bash
mount /shrink
```

## Verification

```bash
lvs
vgs
df -Th /shrink
sha256sum -c /root/lab81-checksum.txt
```

## Expected Results

- Logical volume reduced to 220 MiB.
- Approximately 100 MiB returned to the VG.
- Filesystem successfully remounted.
- Original test file checksum remains unchanged.

## Important Considerations

- XFS does not support shrinking.
- EXT4 must be unmounted before shrinking.
- Always shrink the filesystem before the LV.
- Back up important data before resizing.
- Stop immediately if a resize operation fails.

## Skills Practiced

- Linux System Administration
- Logical Volume Management
- EXT4 Filesystem Administration
- Storage Capacity Optimization
- Filesystem Integrity Checking
- SHA-256 Data Verification

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 81
