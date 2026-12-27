# RHCSA Lab 21 - Linux User Creation and Non-Interactive Shell

## Overview

This hands-on RHCSA lab demonstrates Linux user
account creation, custom UID assignment, password
configuration, non-interactive login shell restrictions,
and identity management on Red Hat Enterprise Linux.

## Lab Requirements

- Username: user1
- User ID: 601
- Password: Specified lab password
- Login Shell: /sbin/nologin
- Interactive Login: Disabled
- Operating System: RHEL

## Objectives

- Create a Linux user account.
- Assign a custom numerical UID.
- Configure user authentication credentials.
- Restrict interactive shell login.
- Verify account information.
- Understand secure user administration.

## Check Existing Accounts

```bash
getent passwd user1
getent passwd 601
```

## Create User Account

If the username and UID are available:

```bash
sudo useradd -u 601 -s /sbin/nologin user1
```

## Command Explanation

- useradd: Creates a Linux user.
- -u: Specifies the numerical user ID.
- 601: Required UID.
- -s: Specifies the login shell.
- /sbin/nologin: Restricts interactive shell login.
- user1: Required username.

## Configure Password

```bash
sudo passwd user1
```

Enter the password specified in the lab instructions.
Do not publish real account passwords on GitHub.

## Verify User Account

```bash
id user1
id -u user1
getent passwd user1
sudo passwd -S user1
```

## Verify Login Shell

```bash
getent passwd user1 | cut -d: -f7
```

Expected output:

```text
/sbin/nologin
```

## Test Login Restriction

```bash
sudo su - user1
```

Expected output:

```text
This account is currently not available.
```

## Existing User Modification

If the dedicated lab user already exists and
UID 601 is available:

```bash
sudo usermod -u 601 -s /sbin/nologin user1
sudo passwd user1
```

Check existing file ownership before changing UIDs.

## Expected Results

- User1 account exists.
- UID is configured as 601.
- Password is successfully configured.
- Login shell is /sbin/nologin.
- Normal interactive shell login is denied.
- Account configuration persists after reboot.

## Security Concepts

- Identity and Access Management
- Principle of least privilege
- Service account security
- Authentication and authorization
- Interactive login restrictions
- User account lifecycle management

## Skills Practiced

- Linux system administration
- User account provisioning
- Custom UID configuration
- Password management
- Linux shell administration
- Account security verification
- Identity and Access Management
- RHCSA EX200 preparation

## Author

Farhan Muntasir
