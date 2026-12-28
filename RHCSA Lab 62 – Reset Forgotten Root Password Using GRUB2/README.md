# RHCSA Lab 62 – Root Password Recovery

## Overview

This lab demonstrates how to recover a forgotten
root password on an authorized RHEL 9/10 system
using GRUB2 and the emergency boot environment.

## Objectives

- Access the GRUB2 boot menu.
- Modify temporary kernel boot parameters.
- Enter the emergency recovery shell.
- Remount the root filesystem with write access.
- Change the root password.
- Configure SELinux relabeling.
- Restore normal system startup.
- Verify root authentication.

## Environment

- Operating System: RHEL 9/10
- Bootloader: GRUB2
- Security Framework: SELinux
- Service Manager: systemd
- Platform: Virtual Machine

## Implementation

### Step 1: Access GRUB2

Restart the virtual machine.

Select the normal kernel and press e.

Append the following parameter to the linux line:

```text
rd.break
```

Press Ctrl + X to enter the recovery shell.

### Step 2: Remount the Root Filesystem

```bash
mount -o remount,rw /sysroot
```

### Step 3: Change the Root Environment

```bash
chroot /sysroot
```

### Step 4: Reset the Root Password

```bash
passwd root
```

Enter the required lab password.

### Step 5: Configure SELinux Relabeling

```bash
touch /.autorelabel
```

### Step 6: Resume Normal Startup

```bash
exit
exit
```

Allow SELinux relabeling to finish.

## Verification

Log in through the local console using the
new root password.

```bash
whoami
id
systemctl get-default
getenforce
passwd -S root
```

## Expected Results

- Root password successfully reset.
- Root authentication works.
- Normal startup target is preserved.
- SELinux security contexts are restored.
- Existing system data remains intact.

## Skills Practiced

- Linux System Administration
- GRUB2 Bootloader Management
- Root Password Recovery
- Emergency System Recovery
- Filesystem Remounting
- Chroot Environment
- SELinux Administration
- Linux Authentication
- Systemd Target Verification

## Security Considerations

Perform password recovery only on authorized
systems. Use strong passwords in production.

Protect physical and virtual console access
and consider GRUB2 authentication and disk
encryption.

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 62
