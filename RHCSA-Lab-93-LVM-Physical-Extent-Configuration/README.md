# RHCSA Lab 93 - LVM Physical Extent Configuration

## Lab Overview

This lab demonstrates how to configure Logical Volume
Management (LVM) on RHEL Linux using a custom physical
extent size, create a logical volume, configure an EXT3
filesystem, and mount it permanently.

## Lab Requirements

- Create a volume group named vg0 using a 500 MiB partition.
- Set the physical extent (PE) size to 16 MiB.
- Create a logical volume named lv0.
- Allocate 20 physical extents to the logical volume.
- Format the logical volume with EXT3.
- Mount the filesystem under /data.
- Ensure automatic mounting after reboot.

## Environment

- Operating System: RHEL 9/10
- Storage Management: LVM
- Example Disk: /dev/sdb
- Example Partition: /dev/sdb1
- Volume Group: vg0
- Logical Volume: lv0
- Filesystem: EXT3
- Mount Point: /data

## Storage Calculation

Logical Volume Size = Number of Extents × Extent Size

20 × 16 MiB = 320 MiB

| Component | Size |
|-----------|------|
| Partition | 500 MiB |
| Physical Extent | 16 MiB |
| Logical Extents | 20 |
| Logical Volume | 320 MiB |

Note: The usable volume group capacity may be approximately
496 MiB because of LVM metadata and extent alignment.

## Step 1: Identify Available Storage

```bash
lsblk
sudo fdisk -l
sudo pvs
sudo vgs
sudo lvs
```

Identify an unused disk with sufficient available space.

WARNING: /dev/sdb is an example. Verify the actual disk
before creating partitions or formatting storage.

## Step 2: Create a 500 MiB Partition

```bash
sudo fdisk /dev/sdb
```

For an existing MBR partition table, enter:

```text
n
p
1
Enter
+500M
t
8e
p
w
```

### Command Explanation

- n: Create a new partition.
- p: Select a primary partition.
- 1: Partition number.
- Enter: Accept the default starting sector.
- +500M: Allocate 500 MiB.
- t: Change partition type.
- 8e: Linux LVM partition type for MBR.
- p: Display the partition table.
- w: Save changes.

For GPT disks, select the Linux LVM partition type instead
of using the MBR type code 8e.

## Step 3: Refresh the Partition Table

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

Updates the kernel with the new partition information.

## Step 4: Create a Physical Volume

```bash
sudo pvcreate /dev/sdb1
sudo pvs
```

The pvcreate command initializes the partition for LVM.

## Step 5: Create the Volume Group

```bash
sudo vgcreate -s 16M vg0 /dev/sdb1
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| vgcreate | Creates a volume group |
| -s 16M | Sets physical extent size to 16 MiB |
| vg0 | Volume group name |
| /dev/sdb1 | Physical volume |

Verify:

```bash
sudo vgdisplay vg0
```

Expected physical extent size:

```text
PE Size    16.00 MiB
```

## Step 6: Create the Logical Volume

```bash
sudo lvcreate -n lv0 -l 20 vg0
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| lvcreate | Creates a logical volume |
| -n lv0 | Assigns the logical volume name |
| -l 20 | Allocates 20 logical extents |
| vg0 | Specifies the volume group |

Verify:

```bash
sudo lvdisplay /dev/vg0/lv0
```

Expected output:

```text
LV Name                lv0
VG Name                vg0
LV Size                320.00 MiB
Current LE             20
```

## Step 7: Create an EXT3 Filesystem

```bash
sudo mkfs.ext3 /dev/vg0/lv0
```

Formats the logical volume with the EXT3 filesystem.

Verify:

```bash
lsblk -f
sudo blkid /dev/vg0/lv0
```

## Step 8: Create the Mount Point

```bash
sudo mkdir -p /data
```

Ensure /data is not already mounted and does not contain
files that need to remain accessible.

## Step 9: Configure Permanent Mounting

Obtain the filesystem UUID:

```bash
sudo blkid /dev/vg0/lv0
```

Back up the fstab configuration:

```bash
sudo cp /etc/fstab /etc/fstab.bak
```

Edit the configuration:

```bash
sudo vi /etc/fstab
```

Add the following entry using the actual UUID:

```text
UUID=YOUR-UUID /data ext3 defaults 0 2
```

Alternatively, use the logical volume path:

```text
/dev/vg0/lv0 /data ext3 defaults 0 2
```

Use only one of these entries.

### Fstab Explanation

| Field | Purpose |
|-------|---------|
| UUID | Identifies the filesystem |
| /data | Mount point |
| ext3 | Filesystem type |
| defaults | Standard mount options |
| 0 | Disables dump backups |
| 2 | Filesystem check order |

## Step 10: Mount the Filesystem

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
```

The mount -a command mounts filesystems configured in
/etc/fstab that are not already mounted.

## Step 11: Verify Configuration

```bash
sudo pvs
sudo vgs
sudo lvs
sudo vgdisplay vg0
sudo lvdisplay /dev/vg0/lv0
lsblk -f
df -hT /data
findmnt /data
```

Expected configuration:

- Volume group: vg0
- Physical extent size: 16 MiB
- Logical volume: lv0
- Logical volume size: 320 MiB
- Logical extents: 20
- Filesystem: EXT3
- Mount point: /data

The filesystem capacity reported by df may be smaller
than 320 MiB because of filesystem overhead.

## Step 12: Test Data Persistence

```bash
echo "RHCSA Lab 93 - LVM Storage" | sudo tee /data/test.txt
cat /data/test.txt
```

Reboot the system:

```bash
sudo reboot
```

After reboot:

```bash
findmnt /data
df -hT /data
cat /data/test.txt
sudo lvs
```

Verify that the filesystem is mounted automatically and
the test file remains accessible.

## LVM Architecture

Physical Disk (/dev/sdb)
        |
        v
Partition (/dev/sdb1 - 500 MiB)
        |
        v
Physical Volume (PV)
        |
        v
Volume Group (vg0)
        |
        v
Physical Extent Size (16 MiB)
        |
        v
Logical Volume (lv0 - 20 Extents)
        |
        v
320 MiB Logical Volume
        |
        v
EXT3 Filesystem
        |
        v
Mount Point (/data)

## Important Commands

| Command | Purpose |
|---------|---------|
| lsblk | Displays block devices |
| fdisk | Manages disk partitions |
| partprobe | Refreshes partition information |
| pvcreate | Creates a physical volume |
| vgcreate | Creates a volume group |
| lvcreate | Creates a logical volume |
| mkfs.ext3 | Creates an EXT3 filesystem |
| blkid | Displays filesystem UUID |
| mount -a | Mounts configured filesystems |
| findmnt | Verifies mounted filesystems |
| pvs | Displays physical volumes |
| vgs | Displays volume groups |
| lvs | Displays logical volumes |

## Interview Questions and Answers

### Q1. What is LVM?

Logical Volume Management is a Linux storage management
technology that provides flexible disk allocation and
logical volume resizing.

### Q2. What is a Physical Volume?

A physical volume is a disk, partition, or supported
block device initialized for LVM.

### Q3. What is a Volume Group?

A volume group combines physical volumes into a storage
pool from which logical volumes are allocated.

### Q4. What is a Physical Extent?

A physical extent is a fixed-size allocation unit within
an LVM physical volume.

### Q5. What is the default physical extent size?

The default physical extent size is normally 4 MiB.

### Q6. How do you configure a 16 MiB extent size?

```bash
sudo vgcreate -s 16M vg0 /dev/sdb1
```

### Q7. What is the difference between -L and -l?

-L specifies the logical volume size.

-l specifies the number or percentage of logical extents.

Example:

```bash
sudo lvcreate -L 320M -n lv0 vg0
```

Or, with 16 MiB extents:

```bash
sudo lvcreate -l 20 -n lv0 vg0
```

Both allocate a 320 MiB logical volume in this lab.

### Q8. Why is /etc/fstab important?

It defines filesystems and swap spaces that should be
activated automatically during system boot.

### Q9. Why is UUID recommended?

A UUID identifies a filesystem independently of changing
disk device names.

### Q10. What is the difference between EXT3 and EXT4?

EXT4 is a newer filesystem that provides improvements
in scalability, performance, and storage allocation.

EXT3 is used here because the lab specifically requires it.

## Skills Demonstrated

- Linux disk partitioning
- Logical Volume Management
- Physical volume configuration
- Volume group administration
- Custom physical extent allocation
- Logical volume creation
- EXT3 filesystem management
- Persistent filesystem mounting
- Storage troubleshooting
- Data persistence verification

## Resume Bullet Point

- Configured LVM storage on RHEL Linux using a 500 MiB
  partition, 16 MiB physical extents, and a 320 MiB
  logical volume across 12 implementation and validation
  steps, including EXT3 formatting, persistent mounting,
  and post-reboot data integrity verification.

## Conclusion

This lab provides practical experience in Linux enterprise
storage administration, custom LVM extent allocation,
filesystem configuration, and persistent storage management.

## Author

Farhan Muntasir
