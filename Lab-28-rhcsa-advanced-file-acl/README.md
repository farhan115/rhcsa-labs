# RHCSA Lab 28 - Advanced File Permissions and ACL

## Overview

This hands-on RHCSA lab demonstrates Linux Access
Control Lists (ACLs), file ownership, user-specific
permissions, access restrictions, and least-privilege
authorization on Red Hat Enterprise Linux.

## Lab Requirements

- Source: /etc/fstab
- Destination: /var/tmp/fstab
- Owner: root
- Group: root
- Natasha: Read and write
- Harry: No permissions
- Other ordinary users: Read only
- Execute permission: Disabled

## Objectives

- Configure Linux file ownership.
- Manage standard file permissions.
- Configure user-specific ACL entries.
- Understand ACL masks.
- Implement least-privilege access.
- Verify effective user permissions.

## Verify Existing Users

```bash
id natasha
id harry
```

## Verify ACL Package

```bash
rpm -q acl
```

Install if necessary:

```bash
sudo dnf install -y acl
```

## Copy Configuration File

```bash
sudo cp /etc/fstab /var/tmp/fstab
```

## Configure Ownership

```bash
sudo chown root:root /var/tmp/fstab
```

## Configure Base Permissions

```bash
sudo setfacl -b /var/tmp/fstab
sudo chmod 644 /var/tmp/fstab
```

## Configure User-Specific ACLs

```bash
sudo setfacl -m u:natasha:rw- /var/tmp/fstab

sudo setfacl -m u:harry:--- /var/tmp/fstab
```

## Verify ACL Configuration

```bash
getfacl /var/tmp/fstab
ls -l /var/tmp/fstab
```

## Expected ACL Output

```text
user::rw-
user:harry:---
user:natasha:rw-
group::r--
mask::rw-
other::r--
```

## Test Natasha's Access

```bash
sudo -u natasha cat /var/tmp/fstab

sudo -u natasha test -w /var/tmp/fstab \
&& echo "Write allowed"
```

## Test Harry's Access

```bash
sudo -u harry cat /var/tmp/fstab

sudo -u harry test -w /var/tmp/fstab \
|| echo "Write denied"
```

## Test Other Users

```bash
sudo -u sarah cat /var/tmp/fstab

sudo -u sarah test -w /var/tmp/fstab \
|| echo "Write denied"
```

## Command Explanation

- cp: Copies files.
- chown: Changes file ownership.
- chmod: Configures standard permissions.
- setfacl: Configures extended ACLs.
- getfacl: Displays ACL entries.
- -m: Modifies ACL entries.
- -b: Removes extended ACL entries.
- u: Specifies a named user.
- mask: Limits effective ACL permissions.
- sudo -u: Executes a command as another user.

## Expected Results

- File ownership is root:root.
- Natasha has read and write access.
- Harry has no file permissions.
- Other ordinary users have read-only access.
- No execute permission is assigned.
- User-specific permissions are verified.

## Security Concepts

- Identity and Access Management (IAM)
- Discretionary Access Control (DAC)
- Principle of Least Privilege
- File-Level Authorization
- User-Specific Access Restrictions
- Access Control Lists

## Skills Practiced

- Linux system administration
- File ownership management
- Advanced Linux permissions
- ACL configuration
- Access control troubleshooting
- Security configuration verification
- RHCSA EX200 preparation

## Author

Farhan Muntasir
