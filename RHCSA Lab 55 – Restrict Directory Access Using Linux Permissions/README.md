# RHCSA Lab 55 – Directory Access Control

## Overview

This lab demonstrates Linux directory security
using ownership and numeric permissions to
implement the principle of least privilege.

## Objectives

- Configure directory permissions using chmod.
- Implement group-based access control.
- Restrict unauthorized users.
- Verify directory ownership and permissions.
- Test authorized and unauthorized access.

## Environment

- Red Hat Enterprise Linux 9/10
- Directory: /data
- Owner: root
- Group: sysadmin
- Permission: 770

## Implementation

### Create Directory

```bash
mkdir -p /data
```

### Create Group and Test Users

```bash
groupadd sysadmin
useradd -G sysadmin labadmin
useradd labguest
```

### Configure Ownership and Permissions

```bash
chown root:sysadmin /data
chmod 770 /data
```

### Verify Configuration

```bash
ls -ld /data
stat -c '%A %a %U %G %n' /data
getfacl /data
```

### Test Authorized Access

```bash
sudo -u labadmin touch /data/test.txt
```

### Test Unauthorized Access

```bash
sudo -u labguest ls /data
sudo -u labguest touch /data/guest.txt
```

## Expected Results

- Owner: Full access
- Group: Full access
- Others: Permission denied
- Numeric permission: 770
- Symbolic permission: rwxrwx---

## Skills Practiced

- Linux Administration
- File and Directory Permissions
- Group-Based Access Control
- Identity and Access Management
- Least Privilege
- Security Verification

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 55
