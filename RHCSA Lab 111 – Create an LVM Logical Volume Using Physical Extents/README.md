# RHCSA Lab 111 – LVM Logical Volume Using Physical Extents

## Overview

This lab demonstrates Linux Logical Volume Management (LVM) by creating a physical volume, configuring a volume group with a custom physical extent size, creating a logical volume, formatting it with an EXT3 filesystem, and configuring persistent mounting.

## Lab Requirements

| Requirement | Value |
|---|---|
| Volume Group | datastore |
| Logical Volume | database |
| Physical Extent Size | 16 MiB |
| Number of Extents | 50 |
| Logical Volume Size | 800 MiB |
| Filesystem | EXT3 |
| Mount Point | /mnt/database |
| Persistent Mount | /etc/fstab |

## Logical Volume Size Calculation

50 extents × 16 MiB = 800 MiB

## Environment

- Red Hat Enterprise Linux 9/10
- LVM2
- fdisk
- EXT3 filesystem
- Root or sudo privileges
- Additional unused storage disk

## Step 1: Install Required Packages

```bash
sudo dnf install -y lvm2 e2fsprogs
```

## Step 2: Identify Available Storage

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo pvs
sudo vgs
sudo lvs
```

This lab assumes `/dev/sdb` is an unused disk with sufficient space.

WARNING: Verify the disk name before partitioning. Using the wrong disk may cause data loss.

## Step 3: Create an LVM Partition

```bash
sudo fdisk /dev/sdb
```

Enter the following options:

| Option | Description |
|---|---|
| n | Create a new partition |
| Enter | Accept default partition number |
| Enter | Accept default first sector |
| +1G | Allocate 1 GiB |
| t | Change partition type |
| L | List partition types |
| Linux LVM | Select LVM partition type |
| p | Review partition table |
| w | Save changes |

For MBR partition tables, use partition type `8e`.

For GPT partition tables, select Linux LVM from the available types.

Refresh and verify the partition table:

```bash
sudo partprobe /dev/sdb
lsblk
```

Expected partition: `/dev/sdb1`

## Step 4: Create the Physical Volume

```bash
sudo pvcreate /dev/sdb1
sudo pvs
```

The `pvcreate` command initializes the partition for use with LVM.

## Step 5: Create the Volume Group

```bash
sudo vgcreate -s 16M datastore /dev/sdb1
```

### Command Explanation

| Component | Description |
|---|---|
| vgcreate | Creates a volume group |
| -s 16M | Sets physical extent size to 16 MiB |
| datastore | Volume group name |
| /dev/sdb1 | Physical volume |

Verify the volume group:

```bash
sudo vgdisplay datastore
```

Expected information:

```text
VG Name       datastore
PE Size       16.00 MiB
```

If the volume group already exists, verify its extent size and available capacity instead of recreating it.

## Step 6: Create the Logical Volume

```bash
sudo lvcreate -l 50 -n database datastore
```

### Command Explanation

| Component | Description |
|---|---|
| lvcreate | Creates a logical volume |
| -l 50 | Allocates 50 extents |
| -n database | Names the logical volume |
| datastore | Parent volume group |

Verify the logical volume:

```bash
sudo lvs
sudo lvdisplay /dev/datastore/database
```

Expected information:

```text
LV Name        database
VG Name        datastore
LV Size        800.00 MiB
Current LE     50
```

## Step 7: Create the EXT3 Filesystem

```bash
sudo mkfs.ext3 /dev/datastore/database
```

The `mkfs.ext3` command creates an EXT3 journaling filesystem.

WARNING: Formatting destroys existing filesystem data. Run this command only on the newly created logical volume.

Verify:

```bash
sudo blkid /dev/datastore/database
```

Expected filesystem type:

```text
TYPE="ext3"
```

## Step 8: Create the Mount Point

```bash
sudo mkdir -p /mnt/database
```

## Step 9: Mount the Logical Volume

```bash
sudo mount /dev/datastore/database /mnt/database
```

Verify:

```bash
df -hT /mnt/database
findmnt /mnt/database
```

The usable filesystem capacity may be slightly smaller than 800 MiB because of filesystem metadata.

## Step 10: Configure Persistent Mounting

Back up the existing fstab configuration:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

Edit the configuration:

```bash
sudo vim /etc/fstab
```

Add the following entry:

```text
/dev/datastore/database /mnt/database ext3 defaults 0 2
```

### Fstab Field Explanation

| Field | Description |
|---|---|
| /dev/datastore/database | Logical volume device |
| /mnt/database | Mount point |
| ext3 | Filesystem type |
| defaults | Standard mount options |
| 0 | Disables dump backup |
| 2 | Filesystem check order |

Save and exit:

```text
:wq
```

## Step 11: Validate Persistent Mounting

```bash
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
```

If validation succeeds, test the fstab entry:

```bash
sudo umount /mnt/database
sudo mount -a
findmnt /mnt/database
df -hT /mnt/database
```

Do not reboot until configuration errors have been resolved.

## Step 12: Test Data Persistence

```bash
echo "RHCSA LVM Storage Lab" | sudo tee /mnt/database/test.txt
cat /mnt/database/test.txt
```

Expected output:

```text
RHCSA LVM Storage Lab
```

Reboot the lab system:

```bash
sudo reboot
```

After rebooting, verify:

```bash
findmnt /mnt/database
df -hT /mnt/database
cat /mnt/database/test.txt
```

## LVM Architecture

```text
Physical Disk: /dev/sdb
        |
Partition: /dev/sdb1
        |
Physical Volume (PV)
        |
Volume Group: datastore
Physical Extent Size: 16 MiB
        |
Logical Volume: database
50 Extents = 800 MiB
        |
EXT3 Filesystem
        |
Mount Point: /mnt/database
        |
Persistent Mount: /etc/fstab
```

## Important LVM Commands

| Command | Purpose |
|---|---|
| lsblk | Displays block devices |
| fdisk | Manages disk partitions |
| pvcreate | Creates a physical volume |
| pvs | Displays physical volumes |
| vgcreate | Creates a volume group |
| vgs | Displays volume groups |
| vgdisplay | Displays detailed VG information |
| lvcreate | Creates a logical volume |
| lvs | Displays logical volumes |
| lvdisplay | Displays detailed LV information |
| mkfs.ext3 | Creates an EXT3 filesystem |
| blkid | Displays filesystem attributes |
| mount | Mounts a filesystem |
| findmnt | Displays mounted filesystems |
| df -hT | Displays filesystem usage and type |

## Skills Demonstrated

- Linux system administration
- Disk partitioning
- Logical Volume Management
- Physical volume configuration
- Volume group administration
- Physical extent allocation
- Logical volume provisioning
- EXT3 filesystem management
- Persistent filesystem mounting
- Storage troubleshooting
- Data persistence verification

## Interview Questions and Answers

### 1. What is LVM?

Logical Volume Management is a Linux storage management technology that provides flexible allocation and management of disk storage.

### 2. What is a physical volume?

A disk or partition initialized for use by LVM.

### 3. What is a volume group?

A storage pool consisting of one or more physical volumes.

### 4. What is a logical volume?

A virtual block device allocated from a volume group.

### 5. What is a physical extent?

A fixed-size allocation unit within an LVM physical volume.

### 6. What is the difference between -l and -L in lvcreate?

- `-l` specifies the number of extents or an extent percentage.
- `-L` specifies the storage capacity.

For example:

```bash
lvcreate -l 50 -n database datastore
```

With 16 MiB extents, this is equivalent to:

```bash
lvcreate -L 800M -n database datastore
```

### 7. What is the default physical extent size?

The default LVM physical extent size is normally 4 MiB.

### 8. How do you configure a custom extent size?

```bash
vgcreate -s 16M datastore /dev/sdb1
```

### 9. What is EXT3?

A Linux journaling filesystem that extends EXT2 by adding journaling capabilities.

### 10. What is the purpose of /etc/fstab?

It defines filesystems and swap devices that can be activated automatically during system startup.

### 11. How do you verify an fstab configuration?

```bash
sudo findmnt --verify --verbose
sudo mount -a
```

### 12. How do you verify the logical volume size?

```bash
sudo lvs
sudo lvdisplay /dev/datastore/database
```

## RHCSA Quick Reference

After confirming that the partition is unused:

```bash
sudo pvcreate /dev/sdb1
sudo vgcreate -s 16M datastore /dev/sdb1
sudo lvcreate -l 50 -n database datastore
sudo mkfs.ext3 /dev/datastore/database
sudo mkdir -p /mnt/database
sudo vim /etc/fstab
```

Fstab entry:

```text
/dev/datastore/database /mnt/database ext3 defaults 0 2
```

Verification:

```bash
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
sudo mount -a
sudo pvs
sudo vgs
sudo lvs
df -hT /mnt/database
```

## Resume Bullet

- Provisioned an 800 MiB LVM logical volume using 50 physical extents of 16 MiB each, configured an EXT3 filesystem, implemented persistent mounting through fstab, and validated storage availability and data persistence after reboot.

## Expected Lab Outcome

- Volume group datastore created.
- Physical extent size configured to 16 MiB.
- Logical volume database allocated 50 extents.
- Total logical volume capacity of 800 MiB.
- EXT3 filesystem configured.
- Filesystem mounted at /mnt/database.
- Persistent mounting and data retention verified after reboot.

## Author

Farhan Muntasir

## Project Category

RHCSA | Linux Administration | LVM | Storage Management | EXT3 | RHEL
