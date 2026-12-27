# RHCSA Lab 60 – Online Logical Volume Extension

## Overview

This lab demonstrates how to extend an existing
logical volume from 100 MiB to 500 MiB without
unmounting the filesystem or losing existing data.

## Environment

- Operating System: RHEL 9/10
- Volume Group: vg0
- Logical Volume: lv1
- Device: /dev/vg0/lv1
- Example Mount Point: /data
- Initial Size: 100 MiB
- Final Size: 500 MiB
- Additional Capacity: 400 MiB

## Objectives

- Inspect existing logical volumes.
- Verify available volume group capacity.
- Identify the filesystem type.
- Extend a logical volume online.
- Resize the filesystem.
- Verify storage capacity.
- Validate data integrity.

## Implementation

### Check Existing Storage

```bash
sudo lvs
sudo vgs
sudo lvdisplay /dev/vg0/lv1
lsblk -f
df -hT
```

### Create a Data Integrity Test

```bash
sudo -i
echo "RHCSA Lab 60 - Data Integrity Test" > /data/lab60.txt
sha256sum /data/lab60.txt > /root/lab60.sha256
```

### Extend Logical Volume and Filesystem

```bash
lvextend -r -L 500M /dev/vg0/lv1
```

### Verify Logical Volume Capacity

```bash
lvs /dev/vg0/lv1
lsblk
df -hT /data
```

### Verify Data Integrity

```bash
cat /data/lab60.txt
sha256sum -c /root/lab60.sha256
```

## Expected Results

- Logical volume increased to 500 MiB.
- Additional 400 MiB allocated.
- Storage capacity increased by 400%.
- Filesystem remained mounted.
- Test file checksum remained unchanged.
- No reboot required.

## Prerequisites

- Existing logical volume vg0/lv1.
- Sufficient free volume group capacity.
- Supported filesystem for online growth.
- Root privileges.
- Backup of important existing data.

## Skills Practiced

- Linux System Administration
- Logical Volume Management
- Online Storage Expansion
- Filesystem Resizing
- EXT4 and XFS Administration
- Storage Capacity Management
- SHA-256 Data Integrity Verification
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 60
