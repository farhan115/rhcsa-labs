# RHCSA Lab 97 - Resize LVM Logical Volume and Filesystem

## Lab Overview

This lab demonstrates how to resize an existing
Logical Volume Manager (LVM) logical volume and its
filesystem without losing existing data.

The target logical volume size is 290 MiB.

Both logical volume expansion and filesystem
reduction procedures are covered.

## Lab Requirements

- Identify the existing logical volume named vo.
- Resize the logical volume to 290 MiB.
- Resize the associated filesystem.
- Preserve existing filesystem contents.
- Verify the final logical volume size.
- Acceptable size range: 260-320 MiB.

## Environment

- Operating System: RHEL 9/10
- Storage Management: LVM
- Volume Group: vg0 (assumed from the example)
- Logical Volume: vo
- Device Path: /dev/vg0/vo
- Mount Point: /home (example)
- Filesystem: XFS or EXT4
- Target Size: 290 MiB
- Estimated Time: 15-20 minutes

## LVM Architecture

Physical Disk
      |
      v
Physical Volume (PV)
      |
      v
Volume Group (VG)
      |
      v
Logical Volume (LV)
      |
      v
Filesystem (XFS or EXT4)
      |
      v
Mount Point

## Step 1: Identify the Logical Volume

```bash
sudo lvs
sudo lvdisplay /dev/vg0/vo
```

These commands display the existing logical volume,
its size, attributes, and volume group.

Confirm the actual volume group name before
performing any storage modification.

## Step 2: Check the Filesystem Type

```bash
lsblk -f
df -hT
findmnt /dev/vg0/vo
```

### Command Explanation

| Command | Purpose |
|---------|---------|
| lsblk -f | Displays filesystem information |
| df -hT | Displays mounted filesystem sizes and types |
| findmnt | Identifies filesystem mount points |
| lvs | Displays logical volume information |

Identifying the filesystem type is important because
XFS and EXT4 use different resizing utilities.

## Step 3: Check Available Volume Group Space

```bash
sudo vgs
sudo vgdisplay vg0
```

Check the VFree column to determine whether sufficient
unallocated storage exists in the volume group.

## Step 4: Protect Existing Data

Back up important files to a separate filesystem
before resizing the logical volume.

For this example, assume /home is the confirmed
mount point.

Create a test file:

```bash
echo "RHCSA LVM Data Integrity Test" | \
sudo tee /home/lvm-test.txt
```

Generate a checksum:

```bash
sudo sha256sum /home/lvm-test.txt | \
sudo tee /root/lvm-test.sha256
```

The checksum will be used to verify that the test
file remains unchanged after resizing.

## Step 5: Extend the Logical Volume

If the current logical volume is smaller than 290 MiB,
use the following command:

```bash
sudo lvextend -r -L 290M /dev/vg0/vo
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| sudo | Executes with administrative privileges |
| lvextend | Extends an existing logical volume |
| -r | Resizes the associated filesystem |
| -L | Specifies the logical volume size |
| 290M | Sets the requested total size |
| /dev/vg0/vo | Identifies the target logical volume |

The -r option automatically invokes the appropriate
filesystem resizing mechanism when supported.

The filesystem can remain mounted during supported
XFS and EXT4 expansion operations.

## Alternative Method 1: Extend an XFS Filesystem

Extend the logical volume first:

```bash
sudo lvextend -L 290M /dev/vg0/vo
```

Then grow the XFS filesystem:

```bash
sudo xfs_growfs /home
```

Verify:

```bash
df -hT /home
sudo lvs
```

The xfs_growfs command uses the mounted filesystem
path rather than requiring the logical volume path.

XFS supports online expansion but does not support
shrinking on standard RHEL systems.

## Alternative Method 2: Extend an EXT4 Filesystem

Extend the logical volume:

```bash
sudo lvextend -L 290M /dev/vg0/vo
```

Extend the EXT4 filesystem:

```bash
sudo resize2fs /dev/vg0/vo
```

Verify:

```bash
df -hT
sudo lvs
```

The resize2fs command supports EXT2, EXT3, and EXT4
filesystems.

It must not be used on XFS filesystems.

## Alternative Method 3: Reduce an EXT4 Logical Volume

Use this procedure only if the existing logical
volume is larger than 290 MiB.

Ensure that:

- The filesystem is EXT4.
- A verified backup exists.
- Existing data can fit within the target size.
- No processes are using the filesystem.

Check disk usage:

```bash
df -hT /home
sudo du -sh /home
```

Move outside the mount point:

```bash
cd /
```

Unmount the filesystem:

```bash
sudo umount /home
```

Check filesystem integrity:

```bash
sudo e2fsck -f /dev/vg0/vo
```

Estimate the minimum filesystem size:

```bash
sudo resize2fs -P /dev/vg0/vo
```

Confirm that the target size is sufficient.

Reduce the filesystem first:

```bash
sudo resize2fs /dev/vg0/vo 290M
```

Only after the filesystem reduction succeeds,
reduce the logical volume:

```bash
sudo lvreduce -L 290M /dev/vg0/vo
```

Read the confirmation warning carefully.

Check filesystem integrity again:

```bash
sudo e2fsck -f /dev/vg0/vo
```

Remount the filesystem using its existing fstab entry:

```bash
sudo mount /home
```

Verify:

```bash
sudo lvs
df -hT /home
```

WARNING:

Never reduce the logical volume before reducing
the filesystem.

Doing so can destroy existing filesystem data.

If any resizing or filesystem check fails, stop
and investigate before continuing.

## XFS Reduction Limitation

XFS does not support in-place filesystem shrinking
on standard RHEL systems.

If an XFS logical volume must be reduced:

1. Back up the filesystem.
2. Verify the backup.
3. Recreate storage at the required smaller size.
4. Create a supported filesystem.
5. Restore the data and metadata.
6. Update the persistent mount configuration.
7. Verify data integrity.

Modern XFS formatting tools may also enforce a
minimum filesystem size larger than 290 MiB.

For a newly created small-volume practice lab,
EXT4 is generally a more suitable filesystem.

## Step 6: Verify the Logical Volume Size

```bash
sudo lvs -o vg_name,lv_name,lv_size
```

Alternatively:

```bash
sudo lvdisplay /dev/vg0/vo
```

Expected example with 4 MiB physical extents:

```text
LV Path    /dev/vg0/vo
LV Name    vo
VG Name    vg0
LV Size    292.00 MiB
```

The exact size depends on the volume group's
physical extent size.

292 MiB is within the required range of
260-320 MiB.

## Step 7: Verify the Filesystem Size

```bash
df -hT /home
lsblk -f
findmnt /home
```

The usable filesystem size reported by df may
differ from the logical volume size because of
filesystem metadata and reserved space.

## Step 8: Verify Data Integrity

Display the original test file:

```bash
cat /home/lvm-test.txt
```

Expected output:

```text
RHCSA LVM Data Integrity Test
```

Verify the checksum:

```bash
sudo sha256sum -c /root/lvm-test.sha256
```

Expected output:

```text
/home/lvm-test.txt: OK
```

This confirms that the test file remains unchanged.

For complete data verification, compare the full
filesystem contents against a verified backup.

## Step 9: Verify Persistent Mount Configuration

```bash
cat /etc/fstab
findmnt --verify
```

Resizing an existing logical volume normally does
not require changing its fstab entry.

The existing device path and filesystem UUID
normally remain unchanged.

## Step 10: Verify After Reboot

If required, reboot the lab system:

```bash
sudo reboot
```

After logging back in:

```bash
sudo lvs
df -hT /home
sudo sha256sum -c /root/lvm-test.sha256
```

Verify that the filesystem is mounted and that
the test file remains intact.

## Understanding -L and -l

| Command Option | Meaning |
|----------------|---------|
| -L 290M | Set the total size to 290 MiB |
| -L +100M | Increase the existing size by 100 MiB |
| -L -100M | Reduce the existing size by 100 MiB |
| -l 20 | Specify 20 logical extents |
| -l +100%FREE | Use all remaining free extents |

The question requests a final size of 290 MiB.

Therefore, -L 290M is more appropriate than
-L +100M unless the starting size is known.

## XFS vs EXT4

| Feature | XFS | EXT4 |
|---------|-----|------|
| Online expansion | Supported | Supported |
| In-place reduction | Not supported | Supported |
| Offline reduction | Not supported | Supported |
| Expansion command | xfs_growfs | resize2fs |
| Reduction command | Not available | resize2fs |
| Filesystem check | xfs_repair | e2fsck |

## Troubleshooting

### Problem 1: Insufficient Free Space

```bash
sudo vgs
sudo pvs
sudo lvs
```

The volume group must contain sufficient free
extents before the logical volume can be expanded.

Additional physical storage may be required.

### Problem 2: Filesystem Size Did Not Increase

Check the filesystem type:

```bash
df -hT
```

For XFS:

```bash
sudo xfs_growfs /home
```

For EXT4:

```bash
sudo resize2fs /dev/vg0/vo
```

### Problem 3: Filesystem Is Busy

```bash
sudo fuser -vm /home
```

Identify processes using the filesystem.

Safely stop the relevant processes or use an
appropriate maintenance environment before
attempting to unmount the filesystem.

### Problem 4: Bad Magic Number in Superblock

This error may occur when resize2fs is incorrectly
used on a non-EXT filesystem.

Check the filesystem type:

```bash
lsblk -f
```

Use the correct filesystem utility.

### Problem 5: Logical Volume Size Is Not Exactly 290 MiB

Check the physical extent size:

```bash
sudo vgdisplay vg0
```

LVM allocates storage in whole extents.

For example, with 4 MiB extents:

290 / 4 = 72.5 extents

73 x 4 = 292 MiB

The resulting size of 292 MiB satisfies the
acceptable range of 260-320 MiB.

## RHCSA Exam Quick Answer

If extending the logical volume:

```bash
sudo lvs
sudo vgs
df -hT
sudo lvextend -r -L 290M /dev/vg0/vo
sudo lvs
df -hT
```

If reducing an EXT4 logical volume:

```bash
cd /
sudo umount /home
sudo e2fsck -f /dev/vg0/vo
sudo resize2fs -P /dev/vg0/vo
sudo resize2fs /dev/vg0/vo 290M
sudo lvreduce -L 290M /dev/vg0/vo
sudo e2fsck -f /dev/vg0/vo
sudo mount /home
sudo lvs
df -hT
```

The reduction procedure assumes that a backup
exists and that the filesystem can safely fit
within the requested size.

## Interview Questions and Answers

### Q1. What is LVM?

Logical Volume Manager is a Linux storage management
technology that provides flexible allocation and
resizing of storage devices.

### Q2. What is a physical volume?

A disk or partition initialized for use by LVM.

### Q3. What is a volume group?

A storage pool consisting of one or more physical
volumes.

### Q4. What is a logical volume?

A virtual block device allocated from a volume group.

### Q5. How do you extend a logical volume and its filesystem?

```bash
sudo lvextend -r -L 290M /dev/vg0/vo
```

### Q6. What does the -r option mean?

It requests resizing of the associated filesystem
along with the logical volume.

### Q7. Can XFS be reduced in size?

No. Standard RHEL XFS tools do not support
in-place filesystem shrinking.

### Q8. Can EXT4 be extended while mounted?

Yes. EXT4 supports online expansion.

### Q9. Can EXT4 be reduced while mounted?

No. EXT4 must be unmounted before shrinking.

### Q10. Why must the filesystem be reduced first?

Reducing the underlying logical volume first may
remove storage blocks that still contain filesystem
data and metadata.

### Q11. What is the purpose of e2fsck?

It checks and repairs EXT2, EXT3, and EXT4
filesystem inconsistencies.

### Q12. What is the difference between -L and -l?

-L specifies storage capacity.

-l specifies the number or percentage of extents.

### Q13. Why might a 290 MiB request produce 292 MiB?

LVM rounds the requested size to whole physical
extents.

### Q14. How do you verify available volume group space?

```bash
sudo vgs
```

### Q15. How do you verify data integrity after resizing?

Compare file contents or cryptographic checksums
against values recorded before the operation.

## Skills Demonstrated

- Linux system administration
- Logical Volume Manager administration
- Physical and logical extent management
- Logical volume expansion
- Logical volume reduction
- XFS filesystem management
- EXT4 filesystem management
- Online filesystem resizing
- Filesystem integrity verification
- SHA-256 checksum validation
- Storage capacity management
- Persistent filesystem mounting
- Linux storage troubleshooting

## Lab Completion Checklist

- [ ] Identified the logical volume.
- [ ] Verified the current logical volume size.
- [ ] Identified the filesystem type.
- [ ] Checked available volume group space.
- [ ] Backed up important data.
- [ ] Recorded the original file checksum.
- [ ] Resized the logical volume.
- [ ] Resized the filesystem.
- [ ] Verified the final size.
- [ ] Verified filesystem contents.
- [ ] Verified persistent mounting.

## Resume Bullet Point

- Configured and resized LVM logical volumes on
  RHEL Linux, targeting 290 MiB storage capacity
  through 10 administration and verification stages,
  including filesystem expansion, storage management,
  SHA-256 integrity validation, and persistent mounting.

## Conclusion

This lab develops practical Linux storage management
skills by demonstrating safe logical volume and
filesystem resizing, data integrity verification,
and persistent storage configuration.

## Author

Farhan Muntasir
