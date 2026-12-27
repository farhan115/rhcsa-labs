# RHCSA Lab 03 - Shared Directory Permissions and SGID

## Overview

This hands-on RHCSA lab demonstrates Linux directory
permissions, group ownership, SGID, group inheritance,
and secure shared directory management.

## Objectives

- Create a shared directory under /home.
- Assign group ownership to admin.
- Grant full access to the owner and group.
- Restrict unauthorized users.
- Configure SGID for group inheritance.
- Verify directory permissions and access control.

## Implementation

```bash
sudo mkdir -p /home/admins
sudo chgrp admin /home/admins
sudo chmod 770 /home/admins
sudo chmod g+s /home/admins
```

## Verification

```bash
ls -ld /home/admins
stat -c '%A %a %U %G %n' /home/admins
sudo -u harry touch /home/admins/harry.txt
sudo -u natasha touch /home/admins/natasha.txt
ls -l /home/admins
sudo -u tom ls /home/admins
```

## Expected Results

- Directory permission: 2770
- Directory group: admin
- SGID: Enabled
- Group inheritance: Enabled
- Unauthorized access: Denied

## Skills Practiced

- Linux system administration
- File and directory permissions
- Group ownership management
- SGID special permissions
- Access control verification
- Identity and Access Management
- Principle of least privilege
- RHCSA EX200 preparation

## Author

Farhan Muntasir
