# RHCSA Lab 22 - User Provisioning and Supplementary Group Management

## Overview

This hands-on RHCSA lab demonstrates Linux user
provisioning, supplementary group assignment,
password management, identity verification, and
group-based access control on Red Hat Enterprise Linux.

## Lab Requirements

- Users: user2 and user3
- Supplementary Group: admin
- Group ID: 600 (from Lab 20)
- Password: Specified lab password
- Operating System: RHEL

## Objectives

- Create two Linux user accounts.
- Assign supplementary group memberships.
- Configure user authentication credentials.
- Verify account and group configurations.
- Understand group-based access management.

## Verify Existing Group

```bash
getent group admin
getent group 600
```

If the group does not exist and GID 600 is available:

```bash
sudo groupadd -g 600 admin
```

## Check Existing Users

```bash
getent passwd user2
getent passwd user3
```

## Create User Accounts

```bash
sudo useradd -G admin user2
sudo useradd -G admin user3
```

## Command Explanation

- useradd: Creates a Linux user account.
- -G: Specifies supplementary group membership.
- admin: Target supplementary group.
- user2 and user3: Required user accounts.

## Configure Passwords

```bash
sudo passwd user2
sudo passwd user3
```

Enter the password specified in the lab instructions.
Do not publish real account passwords on GitHub.

## Verify User Accounts

```bash
id user2
id user3
```

## Verify Group Membership

```bash
getent group admin
groups user2
groups user3
```

Expected group entry:

```text
admin:x:600:user2,user3
```

Existing group members may also appear.

## Verify Password Status

```bash
sudo passwd -S user2
sudo passwd -S user3
```

## Modify Existing Users

If the accounts already exist:

```bash
sudo usermod -aG admin user2
sudo usermod -aG admin user3
```

The -a option preserves existing supplementary
group memberships.

## Expected Results

- Two Linux user accounts exist.
- Both users have passwords configured.
- Both users belong to the admin supplementary group.
- Account and group configurations persist after reboot.

## Security Concepts

- Identity and Access Management
- User account provisioning
- Group-based authorization
- Principle of least privilege
- Credential management
- User lifecycle administration

## Skills Practiced

- Linux system administration
- User and group management
- Password configuration
- Supplementary group administration
- Access control verification
- Linux security administration
- RHCSA EX200 preparation

## Author

Farhan Muntasir
