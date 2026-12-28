# RHCSA Lab 73 – Directory Access Permissions

## Overview

This lab demonstrates how to configure Linux
directory permissions to allow full access
only to the directory owner and authorized
group members while denying access to others.

## Environment

- RHEL 9/10
- Linux filesystem permissions
- User and group administration

## Objectives

- Configure directory permissions using chmod.
- Understand numeric and symbolic permissions.
- Restrict unauthorized directory access.
- Verify user and group ownership.
- Test authorized and unauthorized access.

## Step 1: Prepare the Directory

```bash
sudo mkdir -p /archive
sudo groupadd sysuser
sudo chown root:sysuser /archive
```

Skip preparation for existing resources.

## Step 2: Configure Permissions

```bash
sudo chmod 770 /archive
```

## Step 3: Verify Permissions

```bash
ls -ld /archive
stat -c '%A %a %U %G %n' /archive
```

Expected standard permissions:

```text
drwxrwx--- 770 root sysuser /archive
```

## Step 4: Create Test Users

```bash
sudo useradd archiveuser
sudo useradd outsider
sudo usermod -aG sysuser archiveuser
```

## Step 5: Test Authorized Access

```bash
sudo -u archiveuser touch /archive/test.txt
sudo -u archiveuser ls -l /archive
```

Expected result: Successful.

## Step 6: Test Unauthorized Access

```bash
sudo -u outsider ls /archive
```

Expected result: Permission denied.

## Key Concepts

- Read permission = 4
- Write permission = 2
- Execute permission = 1
- Full permissions = 7
- No permissions = 0

Permission 770 grants full directory access
to the owner and group while denying others.

Existing SGID permissions may be preserved.
Check for extended ACLs when troubleshooting
unexpected access.

## Skills Practiced

- Linux System Administration
- Filesystem Permissions
- User and Group Management
- Access Control
- Principle of Least Privilege
- Permission Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 73
