# RHCSA Lab 102 – Kernel Update and GRUB2 Configuration

## Overview

This lab demonstrates how to install a Linux kernel update,
configure the updated kernel as the default boot kernel,
and preserve the original kernel for system recovery.

## Objectives

- Identify the currently running kernel.
- Configure a kernel update repository.
- Install an updated Linux kernel.
- Preserve the original kernel.
- Configure the default GRUB2 boot entry.
- Verify the kernel configuration after reboot.

## Environment

- Red Hat Enterprise Linux 9/10
- VMware or VirtualBox
- Root or sudo privileges
- DNF package manager
- GRUB2 bootloader

## Step 1: Check the Current Kernel

```bash
uname -r
rpm -q kernel
sudo grubby --info=ALL
```

### Explanation

- uname -r: Displays the running kernel version.
- rpm -q kernel: Lists installed kernel packages.
- grubby --info=ALL: Displays available boot entries.

Record the original kernel version before proceeding.

## Step 2: Configure the Update Repository

```bash
sudo vi /etc/yum.repos.d/kernel-update.repo
```

Add the following configuration:

```ini
[kernel-update]
name=Kernel Update Repository
baseurl=http://server.domain11.example.com/pub/updates
enabled=1
gpgcheck=1
```

Save and exit using:

```text
:wq
```

Verify the repository:

```bash
sudo dnf repolist
sudo dnf --disablerepo='*' --enablerepo=kernel-update makecache
```

The supplied URL is a lab-specific address. It must be
reachable and contain valid repository metadata and
compatible packages with a trusted signing key.

If the directory contains only RPM files, download the
appropriate kernel RPMs and install them using DNF instead.

## Step 3: Check Available Kernel Updates

```bash
sudo dnf --disablerepo='*' --enablerepo=kernel-update \
check-update kernel
```

This checks whether a newer kernel is available from
the specified repository.

## Step 4: Check Available Disk Space

```bash
df -h /boot
df -h /
```

Ensure sufficient storage is available before installing
another kernel.

## Step 5: Preserve the Original Kernel

```bash
sudo vi /etc/dnf/dnf.conf
```

Under the [main] section, configure:

```ini
installonly_limit=0
```

This prevents DNF from automatically removing older
install-only kernel packages during this lab.

In production, unlimited kernel retention is not recommended
because old kernels can consume available disk space.

## Step 6: Install the Updated Kernel

```bash
sudo dnf --disablerepo='*' --enablerepo=kernel-update \
upgrade kernel
```

Review the transaction before confirming.

If required dependencies are missing, enable the appropriate
trusted RHEL repositories.

Verify installed kernels:

```bash
rpm -q kernel
```

Both the original and updated kernel should remain installed.

## Step 7: Verify GRUB2 Boot Entries

```bash
sudo grubby --info=ALL
```

Display the current default kernel:

```bash
sudo grubby --default-kernel
```

List available kernel images:

```bash
ls -lh /boot/vmlinuz-*
```

## Step 8: Configure the Default Kernel

```bash
sudo grubby --set-default /boot/vmlinuz-NEW_VERSION
```

Replace NEW_VERSION with the actual updated kernel version.

Verify the configuration:

```bash
sudo grubby --default-kernel
sudo grubby --info=ALL
```

The updated kernel should be configured as the default,
while the original kernel remains available.

## Step 9: Reboot the System

```bash
sudo reboot
```

## Step 10: Verify After Reboot

```bash
uname -r
rpm -q kernel
sudo grubby --default-kernel
sudo grubby --info=ALL
```

Confirm that:

- The updated kernel is currently running.
- The updated kernel is the default boot kernel.
- The original kernel remains installed.
- Both kernel versions have valid boot entries.

To fully verify rollback readiness, test booting the original
kernel from the GRUB2 menu in a controlled lab environment.

## Command Reference

| Command | Purpose |
|---------|---------|
| uname -r | Display running kernel |
| rpm -q kernel | List installed kernels |
| dnf repolist | Display repositories |
| dnf makecache | Refresh repository metadata |
| dnf check-update kernel | Check kernel updates |
| dnf upgrade kernel | Install kernel updates |
| df -h /boot | Check boot partition space |
| grubby --info=ALL | List boot entries |
| grubby --default-kernel | Display default kernel |
| grubby --set-default | Configure default kernel |
| reboot | Restart the system |

## Legacy vs Modern RHEL Commands

| Legacy RHEL | Modern RHEL |
|-------------|-------------|
| yum | dnf |
| ftp | curl or wget |
| rpm -ivh kernel* | dnf install or upgrade |
| /etc/grub.conf | GRUB2 boot configuration |
| default=0 | grubby --set-default |

## Why This Lab Is Important

Kernel updates provide security patches, bug fixes,
hardware compatibility improvements, and system
performance enhancements.

Preserving the original kernel provides a recovery option
if the updated kernel causes system instability or
boot failures.

This is an important practice in enterprise Linux
administration, patch management, and disaster recovery.

## Interview Questions and Answers

### 1. What is the Linux kernel?

The kernel is the core component of Linux responsible
for managing hardware, memory, processes, networking,
and system resources.

### 2. Why should administrators preserve older kernels?

Older kernels provide a recovery option if a newly
installed kernel fails to boot or causes instability.

### 3. How do you check the currently running kernel?

```bash
uname -r
```

### 4. How do you list installed kernel packages?

```bash
rpm -q kernel
```

### 5. What is GRUB2?

GRUB2 is a bootloader responsible for loading the
Linux kernel during system startup.

### 6. How do you check the default boot kernel?

```bash
grubby --default-kernel
```

### 7. Does installing a new kernel require a reboot?

A reboot is normally required to start running
the newly installed kernel.

### 8. What is installonly_limit?

It is a DNF configuration parameter that controls
how many versions of install-only packages are retained.

### 9. What happens if the updated kernel fails?

The administrator can select the previous kernel
from the GRUB2 boot menu and troubleshoot the issue.

### 10. Why use DNF instead of RPM directly?

DNF resolves package dependencies, manages repositories,
and simplifies package installation and updates.

## Skills Practiced

- Linux kernel management
- DNF package management
- RPM package verification
- Repository configuration
- GRUB2 bootloader administration
- Linux patch management
- System recovery and rollback
- Enterprise Linux administration
- System troubleshooting
- DevOps and SRE fundamentals

## Resume Bullet Point

- Performed RHEL kernel upgrades using DNF and GRUB2,
  maintained multiple bootable kernel versions, and
  validated default boot configuration and rollback
  readiness through post-reboot verification.

## Expected Result

The updated Linux kernel becomes the default boot kernel,
while the original kernel remains installed and available
for system recovery.

## Safety Note

Take a virtual machine snapshot before performing kernel
updates. Verify available disk space and maintain a
working recovery kernel.

## Author

Farhan Muntasir

RHCSA Hands-on Lab Series
