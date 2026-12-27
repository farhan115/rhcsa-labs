# RHCSA Lab 23 - Linux Access Control Lists (ACL)

## Overview

This hands-on RHCSA lab demonstrates advanced Linux
file permissions using Access Control Lists (ACLs),
individual user authorization, group ownership,
permission verification, and access restriction.

## Lab Requirements

- Source File: /etc/fstab
- Destination File: /var/tmp/admin
- Group Ownership: admin
- user1: Read and write permissions
- user2: No permissions
- Operating System: RHEL

## Objectives

- Understand Linux Access Control Lists.
- Configure individual user permissions.
- Manage group ownership.
- Understand ACL masks.
- Verify authorized and unauthorized access.
- Implement granular identity-based access control.

## Verify Existing Users and Groups

```bash
id user1
id user2
getent group admin
```

## Install ACL Utilities

```bash
sudo dnf install -y acl
```

## Copy the Configuration File

```bash
sudo cp /etc/fstab /var/tmp/admin
```

## Configure Group Ownership

```bash
sudo chgrp admin /var/tmp/admin
```

## Configure User ACL Permissions

```bash
sudo setfacl -m u:user1:rw- /var/tmp/admin
sudo setfacl -m u:user2:--- /var/tmp/admin
```

## Command Explanation

- setfacl: Configures Access Control Lists.
- -m: Modifies an ACL entry.
- u: Specifies an individual user.
- rw-: Grants read and write permissions.
- ---: Denies all file permissions.

## Verify ACL Configuration

```bash
getfacl /var/tmp/admin
ls -l /var/tmp/admin
```

Example expected output:

```text
# owner: root
# group: admin
user::rw-
user:user1:rw-
user:user2:---
group::r--
mask::rw-
other::r--
```

## Test Authorized User Access

```bash
sudo -u user1 cat /var/tmp/admin

sudo -u user1 bash -c \
'echo "# ACL write test" >> /var/tmp/admin'
```

## Test Unauthorized User Access

```bash
sudo -u user2 cat /var/tmp/admin

sudo -u user2 bash -c \
'echo "Unauthorized write" >> /var/tmp/admin'
```

Expected result:

```text
Permission denied
```

## Expected Results

- Configuration file copied successfully.
- File group ownership assigned to admin.
- user1 has read and write permissions.
- user2 has no file permissions.
- ACL mask permits the required access.
- Authorized access succeeds.
- Unauthorized access is denied.
- ACL configuration persists after reboot.

## Security Concepts

- Identity and Access Management
- Discretionary Access Control
- Access Control Lists
- Principle of Least Privilege
- Granular Authorization
- Effective Permissions
- Access Verification

## Skills Practiced

- Linux system administration
- Advanced filesystem permissions
- POSIX ACL administration
- User-level access control
- Group ownership management
- Linux security troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
