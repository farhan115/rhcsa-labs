# RHCSA Lab 51 – Reduce a Logical Volume

## Overview

This lab demonstrates how to safely reduce
an existing logical volume from 400 MiB to
200 MiB without losing existing data.

## Environment

- Operating System: RHEL 9/10
- Volume Group: vo
- Logical Volume: myvol
- Device: /dev/vo/myvol
- Initial Size: 400 MiB
- Target Size: 200 MiB
- Filesystem: ext4
- Example Mount Point: /mnt/data

## Objectives

- Inspect logical volume configuration.
- Identify the filesystem type.
- Back up existing data.
- Verify filesystem integrity.
- Safely shrink an ext4 filesystem.
- Reduce the underlying logical volume.
- Verify data integrity and persistence.

## Implementation

### Inspect Storage

```bash
lvs
lvdisplay /dev/vo/myvol
lsblk -f
df -hT
```

### Back Up Data

```bash
tar -cpf /root/myvol-backup.tar -C /mnt/data .
tar -tf /root/myvol-backup.tar
```

### Record File Checksums

```bash
cd /mnt/data
find . -type f -exec sha256sum {} + \
> /root/myvol-checksums.txt
cd /root
```

### Unmount and Check Filesystem

```bash
umount /mnt/data
e2fsck -f /dev/vo/myvol
resize2fs -P /dev/vo/myvol
```

Confirm the filesystem can safely fit
within the requested target size.

### Reduce Filesystem

```bash
resize2fs /dev/vo/myvol 200M
```

### Reduce Logical Volume

```bash
lvreduce -L 200M /dev/vo/myvol
```

### Check and Remount

```bash
e2fsck -f /dev/vo/myvol
mount /dev/vo/myvol /mnt/data
```

### Verify Results

```bash
lvs /dev/vo/myvol
df -hT /mnt/data
cd /mnt/data
sha256sum -c /root/myvol-checksums.txt
```

## Alternative Method

After backup, filesystem checks and unmounting:

```bash
lvreduce -r -L 200M /dev/vo/myvol
```

Use this instead of the separate resize
and reduction commands.

## Verify Persistence

```bash
findmnt --verify
reboot
```

After reboot:

```bash
lvs
df -hT
findmnt /mnt/data
```

## Expected Results

- Logical volume reduced to 200 MiB.
- Existing data preserved.
- File checksums match.
- Filesystem mounts successfully.
- Storage configuration survives reboot.

## Important Safety Notes

- Back up data before resizing.
- Never shrink a mounted ext4 filesystem.
- Shrink the filesystem before the LV.
- XFS does not support shrinking.
- Confirm the actual device and mount point.

## Skills Practiced

- Linux Logical Volume Management
- Storage Administration
- ext4 Filesystem Management
- Filesystem Integrity Checking
- Backup and Recovery
- SHA-256 Data Verification
- Persistent Filesystem Mounting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 51
