# RHCSA Lab 40 – LVM Database Storage with EXT3

## Overview

This hands-on RHCSA lab demonstrates Logical Volume
Management (LVM), physical extent configuration,
logical volume provisioning, EXT3 filesystem creation,
and persistent mounting on RHEL.

## Lab Requirements

- Volume Group: datastore
- Logical Volume: database
- Physical Extent Size: 16 MiB
- Number of Extents: 50
- Logical Volume Size: 800 MiB
- Filesystem: EXT3
- Mount Point: /mnt/database
- Persistent Mount: /etc/fstab

## Storage Calculation

16 MiB x 50 extents = 800 MiB

## Step 1 - Obtain Root Access

```bash
sudo -i
dnf install -y lvm2 e2fsprogs
```

## Step 2 - Identify Available Storage

```bash
lsblk -f
fdisk -l
pvs
vgs
lvs
```

## Step 3 - Create a Partition

```bash
fdisk /dev/sdb
```

Create a new 1 GiB Linux LVM partition on an
unused disk.

```bash
partprobe /dev/sdb
lsblk /dev/sdb
```

Note: /dev/sdb1 is an example partition.
Verify the actual device before proceeding.

## Step 4 - Create Physical Volume

```bash
pvcreate /dev/sdb1
pvs
```

## Step 5 - Create Volume Group

```bash
vgcreate -s 16M datastore /dev/sdb1
vgdisplay datastore
```

The -s option specifies the physical extent size.

## Step 6 - Create Logical Volume

```bash
lvcreate -l 50 -n database datastore
lvs
lvdisplay /dev/datastore/database
```

The -l option allocates extents.
The -n option specifies the logical volume name.

## Step 7 - Create EXT3 Filesystem

```bash
mkfs.ext3 /dev/datastore/database
blkid /dev/datastore/database
```

## Step 8 - Create Mount Point

```bash
mkdir -p /mnt/database
```

## Step 9 - Configure Persistent Mount

```bash
cp -a /etc/fstab /etc/fstab.bak
vim /etc/fstab
```

Add the following entry using the actual UUID:

```text
UUID=YOUR-UUID /mnt/database ext3 defaults 0 2
```

## Step 10 - Mount and Verify

```bash
systemctl daemon-reload
findmnt --verify
mount -a
findmnt /mnt/database
df -hT /mnt/database
lsblk -f
```

## Step 11 - Test Data Persistence

```bash
echo "Database storage test" > /mnt/database/test.txt
cat /mnt/database/test.txt
reboot
```

After reboot:

```bash
findmnt /mnt/database
cat /mnt/database/test.txt
sudo lvs
```

## Expected Results

- Physical volume successfully initialized.
- Volume group datastore created.
- Physical extent size configured to 16 MiB.
- Logical volume database allocated 50 extents.
- Total logical volume capacity of 800 MiB.
- EXT3 filesystem successfully created.
- Filesystem mounted at /mnt/database.
- Mount configuration persists after reboot.

## Interview Questions and Answers

### 1. What is LVM?

Logical Volume Management provides flexible
storage allocation and management in Linux.

### 2. What is a physical volume?

A disk or partition initialized for use by LVM.

### 3. What is a volume group?

A storage pool created from one or more physical
volumes.

### 4. What is a logical volume?

A virtual block device allocated from a volume
group.

### 5. What is a physical extent?

A fixed-size allocation unit within an LVM
physical volume.

### 6. What is the difference between -l and -L?

-l specifies the number of extents.
-L specifies the storage capacity.

### 7. Why use UUID in /etc/fstab?

UUID provides persistent filesystem identification
even when device names change.

### 8. What is EXT3?

A Linux filesystem that supports journaling.

### 9. How do you verify physical extent size?

Use vgdisplay to inspect the volume group.

### 10. How do you verify persistent mounting?

Validate /etc/fstab, run mount -a, reboot the
system, and confirm the mount using findmnt.

## Real-World Applications

- Enterprise Linux storage management
- Database storage provisioning
- Server infrastructure administration
- Persistent application storage
- DevOps infrastructure management
- Storage capacity planning

## Skills Practiced

- Linux System Administration
- Disk Partitioning
- Logical Volume Management
- Physical Extent Configuration
- EXT3 Filesystem Management
- Persistent Mount Configuration
- Storage Troubleshooting
- RHCSA EX200 Preparation

## Resume Bullet Point

- Provisioned an 800 MiB LVM logical volume using
  50 physical extents of 16 MiB each, configured
  EXT3 storage, and validated persistent mounting
  and data availability after system reboot.

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 40
