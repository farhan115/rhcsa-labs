# RHCSA Lab 18 - LVM Creation with 8 MiB Extents

## Overview

This hands-on RHCSA lab demonstrates Linux Logical
Volume Management, custom physical extent configuration,
logical volume provisioning, EXT4 filesystem creation,
and persistent filesystem mounting.

## Lab Requirements

- Volume Group: vg1
- Logical Volume: lvshare
- Physical Extent Size: 8 MiB
- Number of Extents: 50
- Logical Volume Capacity: 400 MiB
- Acceptable Capacity: 380-400 MiB
- Filesystem: EXT4
- Mount Point: /mnt/data

## Capacity Calculation

8 MiB x 50 extents = 400 MiB

## Objectives

- Create a Linux LVM partition.
- Initialize a physical volume.
- Configure a custom physical extent size.
- Allocate 50 logical extents.
- Create an EXT4 filesystem.
- Configure UUID-based persistent mounting.
- Verify storage accessibility after reboot.

## Package Installation

```bash
sudo dnf install -y lvm2 e2fsprogs parted
```

## Storage Discovery

```bash
lsblk -f
sudo fdisk -l
sudo pvs
sudo vgs
sudo lvs
```

## Partition Creation

Use only a verified unused lab disk.

```bash
sudo fdisk /dev/sdb
```

Create a 512 MiB partition and select the Linux LVM
partition type.

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

## Physical Volume Creation

```bash
sudo pvcreate /dev/sdb1
```

## Volume Group Creation

```bash
sudo vgcreate -s 8M vg1 /dev/sdb1
sudo vgdisplay vg1
```

## Logical Volume Creation

```bash
sudo lvcreate -n lvshare -l 50 vg1
sudo lvdisplay /dev/vg1/lvshare
```

## Filesystem Creation

```bash
sudo mkfs.ext4 /dev/vg1/lvshare
```

## Mount Configuration

```bash
sudo mkdir -p /mnt/data
sudo blkid /dev/vg1/lvshare
sudo cp /etc/fstab /etc/fstab.bak
sudo vi /etc/fstab
```

Check for existing mount entries and add the actual UUID:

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
sudo lvdisplay /dev/vg1/lvshare
lsblk -f
df -hT /mnt/data
findmnt --mountpoint /mnt/data
```

## Read and Write Test

```bash
echo "RHCSA Lab 18 - LVM Storage Test" | sudo tee /mnt/data/test.txt
cat /mnt/data/test.txt
```

## Reboot Verification

```bash
sudo reboot
```

After reboot:

```bash
findmnt --mountpoint /mnt/data
df -hT /mnt/data
cat /mnt/data/test.txt
```

## Expected Results

- Physical extent size: 8 MiB
- Logical extents: 50
- Logical volume capacity: 400 MiB
- Filesystem: EXT4
- Mount point: /mnt/data
- Persistent mounting configured
- Data remains accessible after reboot

## Skills Practiced

- Linux system administration
- Disk partitioning
- Logical Volume Management
- Physical volume initialization
- Volume group administration
- Custom physical extent allocation
- Logical volume provisioning
- EXT4 filesystem administration
- UUID-based persistent mounting
- Linux storage troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
