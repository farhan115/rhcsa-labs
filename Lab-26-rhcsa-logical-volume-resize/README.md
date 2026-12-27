# RHCSA Lab 26 - Logical Volume Resizing

## Overview

This hands-on RHCSA lab demonstrates logical
volume resizing, EXT4 filesystem management,
LVM administration, data integrity preservation,
and persistent filesystem mounting.

## Lab Requirements

- Logical Volume: vo
- Target Capacity: 290 MiB
- Acceptable Range: 270-320 MiB
- Data Preservation: Required
- Operating System: RHEL

## Objectives

- Identify logical volumes and volume groups.
- Identify filesystem types and mount points.
- Understand LVM expansion and reduction.
- Resize an EXT4 filesystem safely.
- Preserve existing data.
- Verify persistent filesystem configuration.

## Identify Logical Volume

```bash
sudo lvs
sudo vgs
sudo pvs
lsblk -f
df -hT
```

## Backup Existing Data

The following paths are examples. Verify the
actual logical volume and mount point first.

Store the backup on a separate filesystem.

```bash
sudo tar --acls --xattrs --selinux \
-cpf /root/vo-backup.tar -C /mnt/data4 .

sudo tar -tf /root/vo-backup.tar
```

Record file checksums:

```bash
sudo sh -c 'cd /mnt/data4 && find . -type f -exec sha256sum {} + > /root/vo-checksums.txt'
```

## Shrink EXT4 Logical Volume

Only perform this operation if the filesystem
is EXT4 and the current size exceeds the target.

```bash
sudo umount /mnt/data4

sudo e2fsck -f /dev/vg01/vo

sudo resize2fs -P /dev/vg01/vo

sudo dumpe2fs -h /dev/vg01/vo | grep "Block size"
```

Confirm the filesystem can fit within the target.

```bash
sudo lvreduce -r -L 290M /dev/vg01/vo

sudo e2fsck -f /dev/vg01/vo

sudo mount /mnt/data4
```

The mount command assumes a valid fstab entry.

## Extend Logical Volume

If the existing volume is smaller than the
required capacity, verify available VG space.

```bash
sudo vgs

sudo lvextend -r -L 290M /dev/vg01/vo
```

## Verify Logical Volume and Filesystem

```bash
sudo lvs
df -hT
lsblk -f
findmnt /mnt/data4
```

## Verify Data Integrity

```bash
sudo sh -c 'cd /mnt/data4 && sha256sum -c /root/vo-checksums.txt'
```

## Verify Persistent Mount

```bash
cat /etc/fstab
sudo findmnt --verify
```

## Important Safety Considerations

- Always verify the actual device path.
- Back up data before resizing.
- EXT4 supports offline shrinking.
- XFS does not support shrinking.
- Never reduce an LV before its filesystem.
- Verify available space before extending.
- Verify data integrity after resizing.

## Expected Results

- Logical volume capacity is approximately 290 MiB.
- Final capacity meets the acceptable range.
- Existing filesystem contents remain intact.
- Filesystem mounts successfully.
- Persistent configuration remains functional.

## Skills Practiced

- Linux system administration
- Logical Volume Management
- EXT4 filesystem administration
- Storage capacity management
- Filesystem integrity verification
- Backup and recovery
- Persistent filesystem mounting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
