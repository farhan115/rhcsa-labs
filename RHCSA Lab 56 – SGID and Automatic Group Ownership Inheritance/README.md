# RHCSA Lab 56 – SGID and Group Ownership Inheritance

## Overview

This lab demonstrates how to configure the SGID
special permission on a shared Linux directory
to ensure newly created files and subdirectories
automatically inherit the parent directory's group.

## Environment

- Operating System: RHEL 9/10
- Directory: /data
- Owner: root
- Group: sysadmin
- Initial Permission: 770
- Final Permission: 2770
- Special Permission: SGID

## Objectives

- Understand Linux special permissions.
- Configure SGID on a shared directory.
- Implement automatic group inheritance.
- Verify ownership using multiple user accounts.
- Understand group-based access control.

## Implementation

### 1. Verify Existing Permissions

```bash
ls -ld /data
```

### 2. Enable SGID

```bash
chmod g+s /data
```

Alternatively:

```bash
chmod 2770 /data
```

### 3. Verify Permissions

```bash
ls -ld /data
stat -c '%A %a %U %G %n' /data
```

Expected result:

```text
drwxrws--- 2770 root sysadmin /data
```

### 4. Verify Group Membership

```bash
id labadmin
id labadmin2
```

### 5. Test Group Inheritance

```bash
sudo -u labadmin touch /data/report1.txt
sudo -u labadmin2 touch /data/report2.txt
sudo -u labadmin2 mkdir /data/project
```

### 6. Verify File Ownership

```bash
ls -l /data
```

## Expected Results

- SGID is enabled on /data.
- Directory permissions are 2770.
- New files inherit the sysadmin group.
- New subdirectories inherit the sysadmin group
  and SGID permission.
- Individual user ownership remains unchanged.
- Unauthorized users remain restricted.

## Skills Practiced

- Linux System Administration
- SGID Special Permissions
- Group Ownership Inheritance
- POSIX Permissions
- Shared Directory Management
- Identity and Access Management
- Group-Based Authorization
- Least Privilege

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 56
