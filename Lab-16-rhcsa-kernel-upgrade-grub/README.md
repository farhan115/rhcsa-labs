# RHCSA Lab 16 - Linux Kernel Upgrade and GRUB Management

## Overview

This hands-on RHCSA lab demonstrates Linux kernel
upgrades, kernel package management, GRUB2 bootloader
configuration, default kernel selection, and system
recovery using previous kernel versions.

## Objectives

- Identify the currently running kernel.
- List installed kernel packages.
- Verify available boot partition capacity.
- Configure kernel retention.
- Install a supported kernel update.
- Configure the default boot kernel.
- Preserve the previous kernel.
- Verify successful boot after reboot.
- Understand kernel rollback and recovery.

## Tools and Technologies

- Red Hat Enterprise Linux
- Linux Kernel
- DNF
- RPM
- GRUB2
- grubby
- journalctl

## System Discovery

```bash
cat /etc/redhat-release
uname -r
rpm -q kernel
df -h /boot
sudo grubby --info=ALL
```

## Save Previous Kernel Version

```bash
uname -r > ~/old-kernel.txt
```

## Kernel Retention

Edit /etc/dnf/dnf.conf and configure under [main]:

```ini
installonly_limit=3
```

## Kernel Upgrade

```bash
sudo dnf list --showduplicates kernel
sudo dnf upgrade kernel
```

## Verify Installed Kernels

```bash
rpm -q kernel
ls -lh /boot/vmlinuz-*
sudo grubby --info=ALL
```

## Default Kernel Configuration

```bash
sudo grubby --default-kernel
sudo grubby --set-default /boot/vmlinuz-NEW_VERSION
sudo grubby --default-index
```

Replace NEW_VERSION with the actual kernel release.

## Reboot and Verification

```bash
sudo reboot
```

After reboot:

```bash
uname -r
cat ~/old-kernel.txt
rpm -q kernel
sudo grubby --default-kernel
sudo grubby --info=ALL
```

## Kernel Rollback

Select the previous kernel from the GRUB2 boot menu.

To make the previous kernel the default:

```bash
sudo grubby --set-default /boot/vmlinuz-OLD_VERSION
```

## Troubleshooting

```bash
sudo journalctl -k -b
sudo dmesg -T
df -h /boot
sudo grubby --info=ALL
```

## Expected Results

- New supported kernel successfully installed.
- New kernel configured as the default.
- Previous kernel remains available.
- System successfully boots into the new kernel.
- Kernel rollback option remains available.

## Skills Practiced

- Linux system administration
- Kernel package management
- Linux patch management
- GRUB2 configuration
- Bootloader administration
- System recovery
- Kernel troubleshooting
- Change management
- RHCSA preparation

## Author

Farhan Muntasir
