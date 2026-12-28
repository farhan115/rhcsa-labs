# RHCSA Lab 85 – Kernel Upgrade and GRUB2

## Overview

This lab demonstrates Linux kernel management,
package installation, GRUB2 boot configuration,
kernel retention, and system recovery.

## Environment

- Operating System: RHEL 9/10
- Package Manager: DNF
- Bootloader: GRUB2
- Tools: rpm, grubby, uname

## Objectives

- Identify the running kernel.
- Install an updated kernel.
- Preserve the original kernel.
- Configure the updated kernel as default.
- Verify the configuration after reboot.

## Step 1 – Check Current Kernel

```bash
uname -r
uname -r > /root/original-kernel.txt
rpm -q kernel
df -h /boot /
```

## Step 2 – Check Available Updates

```bash
dnf check-update kernel
```

## Step 3 – Upgrade Kernel

```bash
dnf upgrade kernel --setopt=installonly_limit=0 -y
```

## Step 4 – Verify Installed Kernels

```bash
rpm -q kernel
grubby --info=ALL
```

## Step 5 – Configure Default Kernel

```bash
grubby --default-kernel
```

If necessary, use the actual new kernel path:

```bash
grubby --set-default /boot/vmlinuz-NEW-VERSION
```

## Step 6 – Reboot

```bash
reboot
```

## Step 7 – Verify Configuration

```bash
uname -r
rpm -q kernel
sudo grubby --default-kernel
sudo cat /root/original-kernel.txt
```

## Expected Results

- Updated kernel installed.
- Original kernel retained.
- Updated kernel selected as default.
- System successfully boots using new kernel.
- Original kernel available for recovery.

## Skills Practiced

- Linux System Administration
- Kernel Management
- Patch Management
- RPM and DNF Package Management
- GRUB2 Bootloader Administration
- Disaster Recovery
- System Reliability
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 85
