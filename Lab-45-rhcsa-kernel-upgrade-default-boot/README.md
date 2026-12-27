# RHCSA Lab 45 – Kernel Upgrade and Default Boot Configuration

## Overview

This hands-on lab demonstrates Linux kernel upgrades,
RPM package management, GRUB2 bootloader administration,
default kernel selection, and post-reboot verification
on RHEL 9/10.

## Objectives

- Identify the currently running kernel.
- Inspect installed kernel packages.
- Check available boot partition storage.
- Download and validate kernel RPM packages.
- Install an updated Linux kernel.
- Configure the new kernel as the default.
- Retain the previous kernel for recovery.
- Verify the configuration after reboot.

## Environment

- Operating System: RHEL 9/10
- Package Manager: DNF
- Package Format: RPM
- Bootloader: GRUB2
- Configuration Utility: grubby

## Implementation

### Step 1 – Inspect Current Kernel

```bash
sudo -i
uname -r
rpm -q kernel
grubby --default-kernel
df -h /boot
```

### Step 2 – Prepare Download Directory

```bash
dnf install -y wget
mkdir -p /root/kernel-update
cd /root/kernel-update
```

Download compatible kernel RPM packages from
the provided lab FTP server if available.

Verify package signatures before installation.

### Step 3 – Install Kernel

Using downloaded compatible RPM packages:

```bash
dnf install ./kernel-*.rpm
```

Alternatively, using a configured repository:

```bash
dnf check-update kernel
dnf upgrade kernel
```

Use the appropriate method for the environment.
Review the transaction before confirming.

### Step 4 – Verify Installed Kernels

```bash
rpm -q kernel
ls -lh /boot/vmlinuz-*
grubby --info=ALL
```

### Step 5 – Configure Default Kernel

```bash
grubby --set-default /boot/vmlinuz-NEW-KERNEL-VERSION
grubby --default-kernel
```

Replace NEW-KERNEL-VERSION with the actual
newly installed kernel version.

### Step 6 – Reboot

```bash
reboot
```

### Step 7 – Verify Persistence

```bash
uname -r
rpm -q kernel
grubby --default-kernel
uptime
```

Confirm that the new kernel is running and
the previous kernel remains installed.

## Expected Results

- Compatible kernel successfully installed.
- New kernel configured as default.
- Previous kernel retained for recovery.
- System successfully rebooted.
- Running kernel version verified.

## Skills Practiced

- Linux System Administration
- Kernel Lifecycle Management
- RPM Package Management
- DNF Package Administration
- GRUB2 Bootloader Management
- Linux Patch Management
- Boot Troubleshooting
- System Recovery
- RHCSA EX200 Preparation

## Real-World Applications

- Enterprise Linux patch management
- Security vulnerability remediation
- Production server maintenance
- Infrastructure lifecycle management
- DevOps and SRE operations
- Disaster recovery

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 45
