# RHCSA Lab 54 – Centralized Authentication and AutoFS

## Overview

This lab demonstrates centralized Linux user
authentication and automatic mounting of remote
home directories using NFS and AutoFS.

## Environment

- NIS Domain: RHCE
- Server: server1.example.com
- Server IP: 192.168.0.254
- Station: station1
- Remote Users: nisuser2001, nisuser2002, nisuser2003
- Remote Directory: /rhome/station1
- Local Directory: /rhome/station1
- Mount Timeout: 60 seconds

## Objectives

- Understand centralized Linux authentication.
- Configure automatic NFS mounting.
- Implement wildcard AutoFS maps.
- Enable persistent service configuration.
- Verify user home directory access.
- Troubleshoot authentication and mount failures.

## Implementation

### 1. Install Required Packages

```bash
dnf install -y autofs nfs-utils
```

### 2. Verify Centralized Identity

```bash
id nisuser2001
getent passwd nisuser2001
```

### 3. Create Mount Directory

```bash
mkdir -p /rhome/station1
```

### 4. Configure Master Map

Edit /etc/auto.master:

```text
/rhome/station1 /etc/auto.home --timeout=60
```

### 5. Configure Indirect Map

Edit /etc/auto.home:

```text
* -fstype=nfs,rw,hard 192.168.0.254:/rhome/station1/&
```

### 6. Enable AutoFS

```bash
systemctl enable --now autofs
systemctl restart autofs
```

### 7. Verify Automatic Mounting

```bash
ls -la /rhome/station1/nisuser2001
findmnt -t nfs,nfs4
automount -m
```

### 8. Test User Access

```bash
su - nisuser2001
whoami
pwd
touch ~/lab54-test.txt
exit
```

## Expected Results

- Centralized users are resolved successfully.
- Remote home directories mount on demand.
- One wildcard map supports multiple users.
- Authorized users can read and write files.
- AutoFS starts automatically after reboot.

## Modern RHEL Compatibility

NIS is a legacy authentication technology.
Modern RHEL environments use SSSD with LDAP,
Active Directory or Red Hat Identity Management.

The AutoFS and NFS configuration remains relevant
to modern Linux administration.

## Skills Practiced

- Linux Identity Management
- Centralized Authentication
- NFS Administration
- AutoFS Configuration
- Wildcard Mount Mapping
- SELinux Administration
- Systemd Service Management
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 54
