# RHCSA Lab 35 - Create a User Account with a Custom UID

## Overview

This hands-on RHCSA lab demonstrates Linux user
account provisioning, custom UID assignment,
password management, and identity verification
on Red Hat Enterprise Linux.

## Objectives

- Create a local Linux user account.
- Assign a specific UID.
- Configure user authentication credentials.
- Verify user identity and account information.
- Validate home directory ownership.
- Test successful user authentication.

## Environment

- Operating System: RHEL 9/10
- Username: iar
- UID: 3400
- Home Directory: /home/iar
- Account Type: Local user

## Step 1 - Check Account Availability

```bash
getent passwd iar
getent passwd 3400
```

## Step 2 - Create User Account

```bash
sudo useradd -m -u 3400 iar
```

The -m option creates the home directory.
The -u option assigns the required UID.

## Step 3 - Configure Password

```bash
sudo passwd iar
```

Enter the required lab password when prompted.
Use strong passwords in production environments.

## Step 4 - Verify User Identity

```bash
id iar
id -u iar
getent passwd iar
```

Expected UID: 3400

## Step 5 - Verify Home Directory

```bash
ls -ld /home/iar
ls -ldn /home/iar
```

## Step 6 - Verify Password Status

```bash
sudo passwd -S iar
sudo chage -l iar
```

## Step 7 - Test Authentication

From a regular non-root account:

```bash
su - iar
whoami
id -u
pwd
exit
```

## Command Explanation

- useradd: Creates a local user account.
- useradd -m: Creates the user's home directory.
- useradd -u: Assigns a custom UID.
- passwd: Configures a user password.
- id: Displays UID and group information.
- getent: Queries the account database.
- chage: Displays password aging information.
- su: Switches to another user account.
- whoami: Displays the current username.
- pwd: Displays the current working directory.

## Expected Results

- User iar exists.
- UID is exactly 3400.
- Password is configured.
- Home directory is available.
- User authentication succeeds.
- Account configuration persists after reboot.

## Real-World Applications

- Enterprise user provisioning
- Identity lifecycle management
- Linux access administration
- UID consistency across Linux systems
- Filesystem ownership management
- Account auditing

## Skills Practiced

- Linux system administration
- User account management
- Identity and Access Management
- Password administration
- UID and GID management
- Authentication verification
- RHCSA EX200 preparation

## Author

Farhan Muntasir
