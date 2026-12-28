# RHCSA Lab 83 – User and Group Management

## Overview

This lab demonstrates Linux user administration,
supplementary group membership, password
configuration, and interactive login restrictions.

## Environment

- Operating System: RHEL 9/10
- Group: admin
- Users: mary, alice, bobby

## Objectives

- Create a Linux group.
- Create three user accounts.
- Assign supplementary group membership.
- Configure a non-interactive login shell.
- Set user passwords.
- Verify account and group configuration.

## Step 1 – Create Group

```bash
groupadd admin
```

## Step 2 – Create Users

```bash
useradd -G admin mary
useradd -G admin alice
useradd -s /sbin/nologin bobby
```

Mary and Alice are supplementary members
of the admin group.

Bobby does not belong to admin and cannot
start a normal interactive login shell.

## Step 3 – Configure Passwords

```bash
echo "password" | passwd --stdin mary
echo "password" | passwd --stdin alice
echo "password" | passwd --stdin bobby
```

The weak password is used for lab purposes only.

## Step 4 – Verify Users and Groups

```bash
id mary
id alice
id bobby
getent group admin
getent passwd bobby
```

## Step 5 – Test Login Restrictions

```bash
su - mary
whoami
exit

su - alice
whoami
exit

su - bobby
```

Expected Bobby login result:

This account is currently not available.

## Step 6 – Verify Password Status

```bash
passwd -S mary
passwd -S alice
passwd -S bobby
```

## Expected Results

- Three user accounts are created.
- One admin group is created.
- Mary and Alice belong to admin.
- Bobby is not a member of admin.
- Bobby has a non-interactive login shell.
- Passwords are configured successfully.

## Skills Practiced

- Linux System Administration
- Identity and Access Management (IAM)
- User Lifecycle Management
- Group-Based Access Control
- Account Security
- Least Privilege
- Authentication Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 83
