# RHCSA Lab 58 – Non-Interactive User Account

## Overview

This lab demonstrates how to create a Linux user
account and prevent interactive shell login using
the /sbin/nologin shell.

## Environment

- Operating System: RHEL 9/10
- Username: eric
- Login Shell: /sbin/nologin

## Objectives

- Create a Linux user account.
- Configure a non-interactive login shell.
- Verify user identity and account configuration.
- Test restricted shell access.
- Understand least privilege.

## Implementation

### Create User

```bash
sudo useradd -s /sbin/nologin eric
```

### Verify User Identity

```bash
id eric
```

### Verify Login Shell

```bash
getent passwd eric
```

### Test Interactive Login

```bash
sudo su - eric
```

Expected output:

```text
This account is currently not available.
```

### Modify an Existing User

```bash
sudo usermod -s /sbin/nologin eric
```

## Expected Results

- User eric exists.
- Login shell is /sbin/nologin.
- Interactive shell login is denied.
- Account configuration persists after reboot.

## Skills Practiced

- Linux User Administration
- Identity and Access Management
- Service Account Security
- Least Privilege
- Linux Authentication
- Account Verification
- Login Shell Management

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 58
