# RHCSA Lab 84 – Shared Directory Permissions and SGID

## Overview

This lab demonstrates secure Linux directory
permissions, group-based access control, and
automatic group ownership inheritance using SGID.

## Environment

- Operating System: RHEL 9/10
- Directory: /common/admin
- Group: admin
- Authorized users: mary, alice
- Unauthorized user: bobby

## Objectives

- Create a shared directory.
- Configure group ownership.
- Grant full access to the owner and group.
- Deny access to unauthorized users.
- Enable SGID group inheritance.
- Validate access control.

## Step 1 – Create Directory

```bash
mkdir -p /common/admin
```

## Step 2 – Configure Group Ownership

```bash
chgrp admin /common/admin
```

## Step 3 – Configure Permissions

```bash
chmod 2770 /common/admin
```

Permission breakdown:

- 2: SGID
- 7: Owner read, write, execute
- 7: Group read, write, execute
- 0: Others have no access

## Step 4 – Verify Configuration

```bash
ls -ld /common/admin
stat -c '%A %a %U %G %n' /common/admin
```

Expected permissions:

drwxrws--- 2770 root admin /common/admin

## Step 5 – Test Authorized Users

```bash
sudo -u mary touch /common/admin/mary.txt
sudo -u alice touch /common/admin/alice.txt
sudo -u alice mkdir /common/admin/alice-dir
ls -l /common/admin
```

New files and directories inherit the admin group.

## Step 6 – Test Unauthorized User

```bash
sudo -u bobby ls /common/admin
sudo -u bobby touch /common/admin/bobby.txt
```

Expected result: Permission denied.

## Expected Results

- Shared directory created.
- Group ownership assigned to admin.
- Directory permissions configured to 2770.
- SGID enabled.
- Automatic group inheritance verified.
- Authorized users granted directory access.
- Unauthorized users denied access.

## Skills Practiced

- Linux System Administration
- Identity and Access Management
- Group-Based Access Control
- Linux File Permissions
- SGID Special Permissions
- Least Privilege
- Security Validation

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 84
