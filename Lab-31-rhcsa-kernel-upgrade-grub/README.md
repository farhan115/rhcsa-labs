# RHCSA Lab 31 - Kernel Upgrade and GRUB Boot Management

## Overview

This hands-on RHCSA lab demonstrates Linux kernel
upgrades, DNF package management, GRUB2 bootloader
configuration, default kernel selection, previous
kernel retention, and system recovery on RHEL.

## Objectives

- Identify the running Linux kernel.
- Verify installed kernel packages.
- Manage software repositories.
- Install an updated Linux kernel.
- Retain the original kernel.
- Configure the updated kernel as default.
- Verify successful system startup.
- Practice kernel rollback and recovery.

## Prerequisites

- RHEL 9 or RHEL 10 virtual machine
- Administrative privileges
- Working software repository
- Available kernel update
- Sufficient space in /boot
- Virtual machine snapshot

## Check Current Kernel

```bash
uname -r
uname -r > ~/original-kernel.txt
rpm -q kernel-core
```

## Verify Boot Entries

```bash
sudo grubby --info=ALL
sudo grubby --default-kernel
```

## Check Disk Space

```bash
df -h /boot
df -h /
```

## Verify Software Repository

```bash
sudo dnf repolist
sudo dnf makecache
sudo dnf list --showduplicates kernel
```

## Install Updated Kernel

Retain existing kernel versions during the upgrade.

```bash
sudo dnf --setopt=installonly_limit=0 upgrade kernel
```

Review the transaction before confirming.

## Verify Installed Kernels

```bash
rpm -q kernel-core
ls -lh /boot/vmlinuz-*
sudo grubby --info=ALL
```

## Configure Default Kernel

Replace NEW_KERNEL_VERSION with the actual
newly installed kernel release.

```bash
sudo grubby --set-default /boot/vmlinuz-NEW_KERNEL_VERSION
```

## Verify Default Kernel

```bash
sudo grubby --default-kernel
```

## Verify Original Kernel

```bash
sudo grubby --info="/boot/vmlinuz-$(cat ~/original-kernel.txt)"
```

## Reboot System

```bash
sudo reboot
```

## Post-Reboot Verification

```bash
uname -r
cat ~/original-kernel.txt
rpm -q kernel-core
sudo grubby --default-kernel
systemctl --failed
sudo journalctl -b -p err
```

## Kernel Rollback

If the updated kernel causes problems, select
the original kernel from the GRUB boot menu.

To restore the original kernel as default:

```bash
sudo grubby --set-default \
"/boot/vmlinuz-$(cat ~/original-kernel.txt)"
```

Reboot and verify the running kernel.

## Command Explanation

- uname -r: Displays the running kernel release.
- rpm -q: Queries installed packages.
- dnf upgrade: Installs available package updates.
- installonly_limit: Controls retained kernel versions.
- grubby: Manages kernel boot entries.
- grubby --info=ALL: Displays available boot entries.
- grubby --set-default: Selects the default kernel.
- df -h: Displays filesystem capacity.
- reboot: Restarts the operating system.
- journalctl -b: Displays current boot logs.
- systemctl --failed: Lists failed systemd units.

## Expected Results

- Updated kernel is installed.
- Original kernel remains available.
- Updated kernel is the default boot option.
- System starts successfully after reboot.
- Running kernel matches the updated version.
- Original kernel remains bootable.
- Kernel rollback is available.

## Skills Practiced

- Linux system administration
- Kernel lifecycle management
- DNF package management
- Software repository administration
- GRUB2 bootloader management
- Linux patch management
- Disaster recovery
- System troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
