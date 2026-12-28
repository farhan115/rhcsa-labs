# RHCSA Lab 80 – Extend LVM Without Data Loss

## Overview

This lab demonstrates how to extend an existing
logical volume without losing data or unmounting
a supported filesystem.

## Environment

- RHEL 9/10
- Logical Volume Manager (LVM)
- Volume Group: VGSRV
- Logical Volume: common
- Mount Point: /common
- Initial Size: 128 MiB
- Requested Size: 190 MiB

## Objectives

- Inspect existing LVM storage.
- Verify available volume group capacity.
- Extend a logical volume online.
- Resize the filesystem.
- Verify data integrity using SHA-256.

## Inspect Storage

```bash
lsblk -f
pvs
vgs
lvs
lvdisplay /dev/VGSRV/common
df -Th /common
findmnt /common
```

## Create Data Integrity Test

```bash
echo "RHCSA Lab 80 - Data Integrity Test" > /common/lab80-test.txt

sha256sum /common/lab80-test.txt > /root/lab80-checksum.txt
```

## Extend Logical Volume

```bash
lvextend -r -L 190M /dev/VGSRV/common
```

The -r option resizes the supported filesystem
along with the logical volume.

The final size may be rounded up according to
the volume group's physical extent size.

## Verification

```bash
lvs /dev/VGSRV/common
lvdisplay /dev/VGSRV/common
df -Th /common
lsblk -f
```

## Verify Data Integrity

```bash
cat /common/lab80-test.txt
sha256sum -c /root/lab80-checksum.txt
```

## Alternative Filesystem Commands

For EXT4:

```bash
resize2fs /dev/VGSRV/common
```

For XFS:

```bash
xfs_growfs /common
```

These commands are used after manually extending
the logical volume without the -r option.

## Expected Results

- Logical volume capacity successfully increased.
- Filesystem expanded online.
- Existing data remains accessible.
- Test file checksum remains unchanged.

## Skills Practiced

- Linux System Administration
- Logical Volume Management
- Storage Capacity Management
- Online Filesystem Resizing
- Data Integrity Verification
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 80
