# RHCSA Lab 67 – Logical Partition and Persistent Mount

## Overview

This lab demonstrates how to create a 100 MiB
logical partition, format it with an ext3 filesystem,
and configure persistent mounting using /etc/fstab.

## Environment

- RHEL 9/10
- VMware Workstation
- MBR partition table
- Secondary practice disk

## Lab Requirements

| Requirement | Value |
|---|---|
| Disk | /dev/sdb (example) |
| Partition | /dev/sdb5 (example) |
| Size | 100 MiB |
| Filesystem | ext3 |
| Mount Point | /data |
| Persistent Mount | UUID-based fstab |

## Objectives

- Identify available storage devices.
- Understand MBR partition architecture.
- Create an extended and logical partition.
- Format a Linux filesystem.
- Configure UUID-based persistent mounting.
- Verify filesystem availability after reboot.

## Step 1: Identify Available Storage

```bash
lsblk
sudo fdisk -l
```

## Step 2: Create Logical Partition

```bash
sudo fdisk /dev/sdb
```

Create an extended partition if one does not
already exist. Create a logical partition inside
it with a size of +100M.

Use p to verify the partition table and w to save.

Never overwrite an existing partition table
containing required data.

## Step 3: Refresh Partition Table

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

## Step 4: Format Partition

```bash
sudo mkfs.ext3 /dev/sdb5
```

Confirm the actual partition name before formatting.

## Step 5: Create Mount Point

```bash
sudo mkdir -p /data
```

## Step 6: Obtain UUID

```bash
sudo blkid /dev/sdb5
```

## Step 7: Configure Persistent Mount

```bash
sudo cp -a /etc/fstab /etc/fstab.lab67.bak
sudo vim /etc/fstab
```

Add the following entry using the actual UUID:

```text
UUID=YOUR-ACTUAL-UUID /data ext3 defaults 0 2
```

## Step 8: Mount Filesystem

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount /data
```

## Step 9: Verify Configuration

```bash
lsblk -f
df -hT /data
findmnt /data
```

## Step 10: Test Filesystem

```bash
echo "RHCSA Lab 67 completed" | sudo tee /data/test.txt

cat /data/test.txt
```

## Step 11: Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
findmnt /data
df -hT /data
cat /data/test.txt
```

## Expected Results

- A 100 MiB logical partition is created.
- The partition contains an ext3 filesystem.
- The filesystem is mounted on /data.
- UUID-based persistent mounting is configured.
- The filesystem remains available after reboot.
- Test data remains accessible.

## Security Considerations

- Verify disk names before partitioning.
- Never format existing production filesystems.
- Back up /etc/fstab before modifying it.
- Validate fstab before rebooting.
- Use UUID instead of changing device names.

## Skills Practiced

- Linux System Administration
- Disk Partitioning
- MBR Storage Management
- Filesystem Configuration
- UUID Management
- Persistent Mounting
- Storage Troubleshooting
- Filesystem Validation

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 67
