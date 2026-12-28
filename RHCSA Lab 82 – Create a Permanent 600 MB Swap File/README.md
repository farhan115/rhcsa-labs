# RHCSA Lab 82 – Persistent 600 MiB Swap File

## Overview

This lab demonstrates how to create, secure,
activate, and permanently configure a 600 MiB
swap file on Red Hat Enterprise Linux.

## Environment

- Operating System: RHEL 9/10
- Swap File: /swapfile
- Size: 600 MiB
- Permissions: 600
- Configuration: /etc/fstab

## Objectives

- Understand Linux swap space.
- Create a swap file without partitioning.
- Configure secure file permissions.
- Initialize and activate swap.
- Preserve existing swap space.
- Configure automatic activation at boot.
- Verify swap persistence after reboot.

## Step 1 – Inspect Existing Storage

```bash
sudo -i
free -h
swapon --show
df -h /
ls -l /swapfile
```

Confirm sufficient disk space and ensure
/swapfile does not already exist.

## Step 2 – Create Swap File

```bash
dd if=/dev/zero of=/swapfile bs=1M count=600
```

This creates a 600 MiB file containing zero bytes.

## Step 3 – Configure Permissions

```bash
chmod 600 /swapfile
```

Restricts read and write access to the owner.

## Step 4 – Initialize Swap

```bash
mkswap /swapfile
```

## Step 5 – Activate Swap

```bash
swapon /swapfile
```

## Step 6 – Configure Persistence

```bash
cp -a /etc/fstab /etc/fstab.lab82.bak
vim /etc/fstab
```

Add the following entry once:

```text
/swapfile none swap defaults 0 0
```

## Step 7 – Validate Configuration

```bash
systemctl daemon-reload
findmnt --verify --verbose
swapon -a
swapon --show
free -h
cat /proc/swaps
```

## Step 8 – Verify After Reboot

```bash
reboot
```

After logging in:

```bash
swapon --show
free -h
```

## Expected Results

- A 600 MiB swap file is created.
- File permissions are restricted to 600.
- Existing swap space remains unchanged.
- Swap is activated successfully.
- Swap automatically activates after reboot.

## Skills Practiced

- Linux System Administration
- Virtual Memory Management
- Swap File Configuration
- Linux File Permissions
- Persistent Storage Configuration
- System Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 82
