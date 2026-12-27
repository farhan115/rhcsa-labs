# RHCSA Lab 15 - LVM Creation and Physical Extents

## Overview

This hands-on RHCSA lab demonstrates Linux Logical
Volume Management, physical extent configuration,
logical volume allocation, EXT4 filesystem creation,
and persistent filesystem mounting.

## Lab Requirements

- Volume Group: vg1
- Logical Volume: lvm02
- Physical Extent Size: 16 MiB
- Number of Extents: 50
- Logical Volume Capacity: 800 MiB
- Filesystem: EXT4
- Mount Point: /mnt/data

## Capacity Calculation

16 MiB x 50 extents = 800 MiB

## Objectives

- Identify available storage devices.
- Create physical volumes.
- Configure a volume group with custom extent size.
- Create a logical volume using 50 extents.
- Format the logical volume with EXT4.
- Configure UUID-based persistent mounting.
- Verify storage configuration after reboot.

## Storage Discovery

```bash
lsblk -f
sudo pvs
sudo vgs
sudo lvs
```

## Package Installation

```bash
sudo dnf install -y lvm2 e2fsprogs
```

## Physical Volume Creation

Use only verified unused lab disks.

```bash
sudo pvcreate /dev/sdb /dev/sdc
```

## Volume Group Creation

```bash
sudo vgcreate -s 16M vg1 /dev/sdb /dev/sdc
```

## Logical Volume Creation

```bash
sudo lvcreate -l 50 -n lvm02 vg1
```

## Filesystem Creation

```bash
sudo mkfs.ext4 /dev/vg1/lvm02
```

## Mount Configuration

```bash
sudo mkdir -p /mnt/data
sudo blkid /dev/vg1/lvm02
sudo cp /etc/fstab /etc/fstab.bak
sudo vi /etc/fstab
```

Add the actual filesystem UUID:

```text
UUID=YOUR_ACTUAL_UUID /mnt/data ext4 defaults 0 2
```

## Apply Configuration

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
```

## Verification

```bash
sudo pvs
sudo vgs
sudo lvs
sudo vgdisplay vg1
sudo lvdisplay /dev/vg1/lvm02
lsblk -f
df -hT /mnt/data
findmnt /mnt/data
```

## Data Integrity Test

```bash
echo "RHCSA Lab 15 - LVM Storage Test" | sudo tee /mnt/data/test.txt
cat /mnt/data/test.txt
```

## Expected Results

- Physical extent size: 16 MiB
- Logical extents: 50
- Logical volume capacity: 800 MiB
- Filesystem: EXT4
- Mount point: /mnt/data
- Persistent mounting enabled
- Data remains accessible after reboot

## Skills Practiced

- Linux system administration
- Logical Volume Management
- Physical volume creation
- Volume group administration
- Physical extent allocation
- Logical volume provisioning
- EXT4 filesystem management
- UUID-based persistent mounting
- Linux storage troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
