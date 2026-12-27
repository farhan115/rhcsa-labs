# RHCSA Lab 27 - User and Group Management

## Overview

This hands-on RHCSA lab demonstrates Linux user
account provisioning, supplementary group
membership, password administration, non-interactive
login shells, and identity-based access control.

## Lab Requirements

- Group: adminuser
- Users: natasha, harry, sarah
- Natasha: Supplementary member of adminuser
- Harry: Supplementary member of adminuser
- Sarah: Not a member of adminuser
- Sarah's shell: /sbin/nologin
- Passwords: Configured according to lab requirements
- Operating System: RHEL

## Objectives

- Create and manage Linux user accounts.
- Configure supplementary group memberships.
- Understand primary and supplementary groups.
- Configure non-interactive login shells.
- Manage user passwords.
- Verify identity and access configurations.

## Check Existing Accounts

```bash
id natasha
id harry
id sarah
getent group adminuser
```

## Create Group

If the group does not already exist:

```bash
sudo groupadd adminuser
```

## Create New Users

```bash
sudo useradd -G adminuser natasha
sudo useradd -G adminuser harry
sudo useradd -s /sbin/nologin sarah
```

## Alternative for Existing Users

```bash
sudo usermod -aG adminuser natasha
sudo usermod -aG adminuser harry
sudo usermod -s /sbin/nologin sarah
```

Verify that Sarah is not a member of adminuser.
Remove any existing supplementary membership
if necessary.

## Configure Passwords

```bash
sudo passwd natasha
sudo passwd harry
sudo passwd sarah
```

Passwords should not be committed to public
repositories.

## Command Explanation

- groupadd: Creates a Linux group.
- useradd: Creates a user account.
- usermod: Modifies an existing user account.
- -G: Specifies supplementary groups.
- -aG: Appends supplementary group membership.
- -s: Configures the user's login shell.
- passwd: Configures user passwords.
- /sbin/nologin: Prevents normal shell login.

## Verify User Accounts

```bash
id natasha
id harry
id sarah

getent passwd natasha harry sarah
getent group adminuser
```

## Verify Password Status

```bash
sudo passwd -S natasha
sudo passwd -S harry
sudo passwd -S sarah
```

## Test Login Restriction

```bash
sudo su - sarah
```

Expected output:

```text
This account is currently not available.
```

## Expected Results

- Three user accounts are configured.
- The adminuser group exists.
- Natasha and Harry belong to adminuser.
- Sarah does not belong to adminuser.
- Sarah cannot obtain a normal interactive shell.
- All three user passwords are configured.
- Account configurations persist after reboot.

## Security Concepts

- Identity and Access Management
- User Account Provisioning
- Group-Based Authorization
- Principle of Least Privilege
- Account Hardening
- Authentication and Authorization
- Non-Interactive Service Accounts

## Skills Practiced

- Linux system administration
- User lifecycle management
- Group membership administration
- Password management
- Linux identity security
- Access control verification
- RHCSA EX200 preparation

## Author

Farhan Muntasir
