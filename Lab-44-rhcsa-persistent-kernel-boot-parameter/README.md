# RHCSA Lab 44 – Persistent Kernel Boot Parameter

## Overview

This hands-on lab demonstrates Linux kernel boot
parameter management, GRUB2 configuration, and
persistent kernel arguments using grubby on RHEL 9/10.

## Lab Objectives

- Identify the running Linux kernel.
- Inspect existing kernel boot arguments.
- Configure a persistent kernel boot parameter.
- Modify boot entries using grubby.
- Verify kernel arguments after reboot.
- Understand kernel argument rollback.

## Environment

- Operating System: RHEL 9/10
- Bootloader: GRUB2
- Configuration Utility: grubby
- Kernel Argument: kmcrl=5
- Verification File: /proc/cmdline

Note: kmcrl is not a recognized standard Linux
kernel parameter. This lab demonstrates persistent
boot argument configuration.

## Implementation

### Step 1 – Inspect Current Kernel Configuration

```bash
sudo -i
uname -r
cat /proc/cmdline
grubby --default-kernel
grubby --info=ALL
```

### Step 2 – Configure Persistent Kernel Argument

```bash
grubby --update-kernel=ALL --args="kmcrl=5"
```

This adds the requested argument to all installed
kernel boot entries.

### Step 3 – Verify Boot Configuration

```bash
grubby --info=ALL | grep '^args='
```

Confirm that kmcrl=5 appears in the boot arguments.

### Step 4 – Reboot the System

```bash
reboot
```

### Step 5 – Verify Persistence

```bash
cat /proc/cmdline
tr ' ' '\n' < /proc/cmdline | grep -x 'kmcrl=5'
```

Expected output:

```text
kmcrl=5
```

### Step 6 – Optional Rollback

```bash
sudo grubby --update-kernel=ALL --remove-args="kmcrl"
sudo reboot
```

Only perform rollback when the configuration is
no longer required.

## Expected Results

- Existing kernel boot entries inspected.
- Required kernel argument added successfully.
- Existing boot arguments preserved.
- System successfully restarted.
- Kernel argument visible in /proc/cmdline.
- Configuration persists across reboots.

## Interview Questions and Answers

### What is GRUB2?

GRUB2 is a bootloader responsible for loading
the operating system kernel and passing boot arguments.

### What is grubby?

A command-line utility used to inspect and modify
Linux kernel boot entries.

### What is /proc/cmdline?

A virtual file containing the boot arguments passed
to the currently running Linux kernel.

### Why is rebooting necessary?

Boot arguments are passed to the kernel during
system startup.

### What does --update-kernel=ALL do?

It applies changes to all installed kernel boot entries.

### What does --args do?

It adds or updates kernel boot arguments.

### What does --remove-args do?

It removes specified arguments from kernel boot entries.

### What is the difference between sysctl and grubby?

sysctl manages supported runtime kernel parameters.

grubby manages persistent kernel boot arguments.

### Does every boot argument change kernel behavior?

No. Unrecognized arguments may be ignored by the
kernel or passed to userspace.

## Skills Practiced

- Linux System Administration
- Linux Boot Process
- GRUB2 Bootloader Management
- Kernel Boot Parameter Configuration
- Grubby Administration
- Persistent System Configuration
- Boot Troubleshooting
- RHCSA EX200 Preparation

## Real-World Applications

- Enterprise Linux server administration
- Kernel troubleshooting
- Boot configuration management
- Linux security configuration
- Hardware compatibility troubleshooting
- DevOps infrastructure management

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 44
