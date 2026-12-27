# RHCSA Lab 12 - AutoFS and LDAP Home Directories

## Overview

This hands-on Linux administration lab demonstrates
automatic NFS home directory mounting for LDAP users
using AutoFS on Red Hat Enterprise Linux.

## Objectives

- Install and configure AutoFS.
- Configure NFS client connectivity.
- Configure master and indirect mount maps.
- Implement wildcard directory mounting.
- Integrate LDAP users with NFS home directories.
- Verify automatic mounting and write permissions.
- Ensure service persistence after reboot.

## Lab Environment

- Operating System: RHEL
- NFS Server: 172.24.40.10
- LDAP User: ldapuser40
- Remote Directory: /rhome/ldapuser40
- Local Mount Directory: /rhome
- Authentication Service: SSSD

## Package Installation

```bash
sudo dnf install -y autofs nfs-utils
```

## Master Map Configuration

File: /etc/auto.master

```text
/rhome /etc/auto.ldap
```

## Indirect Map Configuration

File: /etc/auto.ldap

```text
ldapuser40 -rw,hard 172.24.40.10:/rhome/ldapuser40
* -rw,hard 172.24.40.10:/rhome/&
```

## Service Configuration

```bash
sudo systemctl enable --now autofs
sudo systemctl restart autofs
```

## Verification

```bash
showmount -e 172.24.40.10
getent passwd ldapuser40
id ldapuser40
sudo automount -m
ls -ld /rhome/ldapuser40
findmnt -T /rhome/ldapuser40
su - ldapuser40
whoami
pwd
```

## Expected Results

- AutoFS service is active.
- LDAP user identity is resolved.
- NFS home directory mounts automatically.
- LDAP users can access their home directories.
- Wildcard mounting supports additional users.
- Configuration persists after reboot.

## Skills Practiced

- Linux system administration
- AutoFS configuration
- NFS filesystem management
- LDAP integration
- Centralized identity management
- Identity and Access Management
- Systemd service management
- Network filesystem troubleshooting
- RHCSA preparation

## Author

Farhan Muntasir
