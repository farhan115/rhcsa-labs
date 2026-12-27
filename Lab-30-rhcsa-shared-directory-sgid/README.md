# RHCSA Lab 30 - Shared Directory and SGID Permissions

## Overview

This hands-on RHCSA lab demonstrates Linux shared
directory management, group ownership, SGID
permissions, automatic group inheritance,
and group-based access control on RHEL.

## Lab Requirements

- Directory: /home/admins
- Owner: root
- Group: adminuser
- Permissions: 2770
- Special Permission: SGID
- Group Inheritance: Enabled
- Unauthorized Access: Restricted

## Objectives

- Configure shared Linux directories.
- Manage group ownership.
- Configure standard Linux permissions.
- Implement SGID permissions.
- Verify automatic group inheritance.
- Test authorized and unauthorized access.

## Verify Group

```bash
getent group adminuser
id natasha
id harry
```

## Configure Group Membership

If required:

```bash
sudo usermod -aG adminuser natasha
sudo usermod -aG adminuser harry
```

## Create Shared Directory

```bash
sudo mkdir -p /home/admins
```

## Configure Ownership

```bash
sudo chown root:adminuser /home/admins
```

## Configure Permissions and SGID

```bash
sudo chmod 2770 /home/admins
```

Alternatively:

```bash
sudo chmod 770 /home/admins
sudo chmod g+s /home/admins
```

## Verify Configuration

```bash
ls -ld /home/admins

stat -c '%A %a %U %G %n' /home/admins
```

Expected output:

```text
drwxrws--- 2770 root adminuser /home/admins
```

## Test Automatic Group Inheritance

```bash
sudo -u natasha touch /home/admins/natasha.txt

sudo -u harry touch /home/admins/harry.txt

ls -l /home/admins
```

Both files should inherit the adminuser group.

## Test Authorized Access

```bash
sudo -u natasha bash -c \
'echo "RHCSA Lab 30" > /home/admins/natasha.txt'

sudo -u harry cat /home/admins/natasha.txt
```

## Test Unauthorized Access

```bash
sudo -u sarah ls /home/admins
```

Expected result: Permission denied.

## Command Explanation

- mkdir: Creates directories.
- chown: Changes user and group ownership.
- chgrp: Changes group ownership.
- chmod: Modifies permissions.
- g+s: Enables SGID.
- 2770: SGID with owner and group full access.
- getent: Queries system identity databases.
- id: Displays user and group identities.
- usermod -aG: Appends supplementary groups.
- stat: Displays detailed file metadata.
- sudo -u: Executes commands as another user.

## Expected Results

- Shared directory is created.
- Directory ownership is root:adminuser.
- SGID permission is enabled.
- Group members can create files.
- New files inherit the adminuser group.
- Unauthorized ordinary users cannot access
  the directory.
- Configuration persists after reboot.

## Security Concepts

- Identity and Access Management
- Group-Based Access Control
- Principle of Least Privilege
- Discretionary Access Control
- Set Group ID
- File Group Inheritance

## Skills Practiced

- Linux system administration
- Shared directory management
- User and group administration
- Linux permission management
- SGID configuration
- Access control troubleshooting
- Security verification
- RHCSA EX200 preparation

## Author

Farhan Muntasir
