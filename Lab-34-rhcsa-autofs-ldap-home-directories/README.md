# RHCSA Lab 34 - AutoFS LDAP Home Directories

## Overview

This hands-on RHCSA lab demonstrates automatic NFS
mounting of centralized LDAP user home directories
using AutoFS on Red Hat Enterprise Linux.

## Objectives

- Configure AutoFS and NFS client utilities.
- Integrate LDAP user home directories.
- Implement wildcard-based mount mapping.
- Verify LDAP user authentication.
- Validate read and write permissions.
- Ensure configuration persists after reboot.

## Environment

- Operating System: RHEL 9/10
- NFS Server: server.domain11.example.com
- LDAP User: ldapuser1
- Remote Directory: /home/guests/ldapuser1
- Local Directory: /home/guests/ldapuser1
- Service: autofs
- Packages: autofs, nfs-utils

## Prerequisites

A working LDAP authentication configuration,
NFS server, DNS resolution, and exported
user home directories are required.

## Step 1 - Verify LDAP User

```bash
id ldapuser1
getent passwd ldapuser1
```

## Step 2 - Install Packages

```bash
sudo dnf install -y autofs nfs-utils
rpm -q autofs nfs-utils
```

## Step 3 - Verify NFS Server

```bash
getent hosts server.domain11.example.com
showmount -e server.domain11.example.com
```

## Step 4 - Create Mount Directory

```bash
sudo mkdir -p /home/guests
```

## Step 5 - Configure AutoFS Master Map

```bash
sudo cp -a /etc/auto.master /etc/auto.master.bak
sudo vim /etc/auto.master
```

Add:

```text
/home/guests /etc/auto.ldap
```

## Step 6 - Configure Indirect Map

```bash
sudo vim /etc/auto.ldap
```

Add:

```text
* -fstype=nfs,rw server.domain11.example.com:/home/guests/&
```

The wildcard matches the requested directory.
The ampersand substitutes the matched name
into the remote NFS directory path.

## Step 7 - Enable AutoFS

```bash
sudo systemctl enable --now autofs
sudo systemctl restart autofs
systemctl status autofs
systemctl is-enabled autofs
```

## Step 8 - Verify Mount Configuration

```bash
sudo automount -m
ls -ld /home/guests/ldapuser1
findmnt -T /home/guests/ldapuser1
```

## Step 9 - Verify LDAP Login

From a non-root account:

```bash
su - ldapuser1
whoami
pwd
echo "$HOME"
```

## Step 10 - Verify Read and Write Access

```bash
touch ~/autofs-test.txt
echo "AutoFS lab successful" > ~/autofs-test.txt
cat ~/autofs-test.txt
ls -l ~/autofs-test.txt
rm ~/autofs-test.txt
exit
```

## Step 11 - Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-active autofs
systemctl is-enabled autofs
id ldapuser1
ls -ld /home/guests/ldapuser1
findmnt -T /home/guests/ldapuser1
```

## Troubleshooting

```bash
sudo journalctl -u autofs -b
sudo automount -m
systemctl status sssd
findmnt -t nfs,nfs4
getsebool use_nfs_home_dirs
```

## Expected Results

- LDAP user identity resolves successfully.
- AutoFS is active and enabled.
- NFS home directories mount on demand.
- Wildcard mapping supports multiple users.
- Authorized users can read and write files.
- Configuration persists after reboot.

## Skills Practiced

- Linux system administration
- AutoFS configuration
- NFS administration
- LDAP integration
- Centralized identity management
- Filesystem permissions
- Systemd service management
- SELinux troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
