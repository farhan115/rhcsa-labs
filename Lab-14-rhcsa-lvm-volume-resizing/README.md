# RHCSA Lab 14 - Logical Volume Resizing

## Overview

This hands-on RHCSA lab demonstrates Linux Logical
Volume Management, online logical volume extension,
filesystem resizing, and storage verification.

## Lab Requirements

- Logical Volume: vo
- Original Capacity: 190 MiB
- Target Capacity: 300 MiB
- Acceptable Range: 280-320 MiB
- Existing filesystem must remain accessible.

## Objectives

- Identify existing logical volumes.
- Verify volume group free capacity.
- Identify the filesystem type.
- Extend logical volume capacity.
- Resize the mounted filesystem.
- Verify storage capacity and mount status.

## Storage Discovery

```bash
sudo pvs
sudo vgs
sudo lvs -o lv_name,vg_name,lv_size,lv_path
lsblk -f
df -hT
```

## Logical Volume Extension

Example device path: /dev/vg2/vo

```bash
sudo lvextend -r -L 300M /dev/vg2/vo
```

## Alternative Manual Resizing

Extend the logical volume:

```bash
sudo lvextend -L 300M /dev/vg2/vo
```

For EXT4:

```bash
sudo resize2fs /dev/vg2/vo
```

For XFS, using the actual mount point:

```bash
sudo xfs_growfs /media
```

Use either the combined method or the manual method.

## Verification

```bash
sudo lvs --units m
sudo vgs
lsblk -f
df -hT
findmnt --source /dev/vg2/vo
sudo findmnt --verify
```

## Expected Results

- Logical volume capacity is approximately 300 MiB.
- Capacity remains within the 280-320 MiB range.
- Filesystem capacity is successfully increased.
- Existing data remains accessible.
- Existing mount configuration remains functional.

## Skills Practiced

- Linux system administration
- Logical Volume Management (LVM)
- Physical and logical storage management
- Volume group capacity analysis
- EXT4 filesystem resizing
- XFS filesystem expansion
- Online storage expansion
- Storage troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
