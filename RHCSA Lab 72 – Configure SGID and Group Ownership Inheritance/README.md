# RHCSA Lab 72 – SGID and Group Ownership Inheritance

## Overview

This lab demonstrates how to configure the
Set Group ID (SGID) permission on a Linux
directory to enforce automatic group ownership
inheritance for newly created files and
subdirectories.

## Environment

- RHEL 9/10
- Linux filesystem permissions
- User and group administration

## Objectives

- Understand SGID permissions.
- Configure shared directory ownership.
- Enable automatic group inheritance.
- Test access using multiple users.
- Verify symbolic and numeric permissions.

## Step 1: Prepare the Directory

```bash
sudo mkdir -p /archive
sudo groupadd sysuser
sudo chgrp sysuser /archive
sudo chmod 770 /archive
```

Skip preparation steps for existing resources.

## Step 2: Enable SGID

```bash
sudo chmod g+s /archive
```

Alternatively:

```bash
sudo chmod 2770 /archive
```

## Step 3: Verify Permissions

```bash
ls -ld /archive
stat -c '%A %a %U %G %n' /archive
```

Expected permissions:

```text
drwxrws--- 2770 root sysuser /archive
```

## Step 4: Create Test Users

```bash
sudo useradd alice
sudo useradd bob
sudo usermod -aG sysuser alice
sudo usermod -aG sysuser bob
```

## Step 5: Test Group Inheritance

```bash
sudo -u alice touch /archive/alice.txt
sudo -u bob touch /archive/bob.txt
sudo -u alice mkdir /archive/reports
```

## Step 6: Verify Group Ownership

```bash
ls -l /archive
```

All newly created objects should inherit
the sysuser group from the parent directory.

## Important Concepts

SGID controls group ownership inheritance.
It does not automatically grant group write
permissions. File permissions depend on
creation mode, umask and applicable ACLs.

## Skills Practiced

- Linux System Administration
- SGID Configuration
- User and Group Management
- Filesystem Access Control
- Permission Verification
- Shared Directory Administration

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 72
