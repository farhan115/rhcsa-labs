# RHCSA Lab 105 – AutoFS and LDAP Home Directories

## Overview

This lab demonstrates how to configure AutoFS to
automatically mount LDAP user home directories from
a remote NFS server on RHEL 9/10.

AutoFS provides on-demand filesystem mounting,
reduces unnecessary resource usage, and supports
centralized user home directory management.

## Lab Requirements

| Requirement | Value |
|---|---|
| NFS Server | host.domain11.example.com |
| LDAP User | ldapuser11 |
| Remote Directory | /rhome/ldapuser11 |
| Local Directory | /rhome/ldapuser11 |
| Permissions | Read and Write |
| Automatic Mounting | Required |
| Persistent Configuration | Required |

## Prerequisites

- LDAP authentication configured using SSSD.
- LDAP user ldapuser11 available.
- Remote NFS server accessible.
- NFS home directory exported with appropriate permissions.
- Root or sudo privileges.

## Step 1: Install Required Packages

```bash
sudo dnf install -y autofs nfs-utils
```

### Explanation

- autofs: Provides automatic filesystem mounting.
- nfs-utils: Provides NFS client utilities.
- -y: Automatically confirms package installation.

## Step 2: Verify LDAP User

```bash
id ldapuser11
getent passwd ldapuser11
```

These commands verify LDAP user availability,
UID, GID, group membership, and home directory.

The configured home directory should be:

```text
/rhome/ldapuser11
```

## Step 3: Verify NFS Server

```bash
getent hosts host.domain11.example.com
showmount -e host.domain11.example.com
```

These commands verify DNS resolution and available
NFS exports.

Note: showmount may not work with NFSv4-only servers.

## Step 4: Create the Parent Mount Directory

```bash
sudo mkdir -p /rhome
```

The /rhome directory serves as the parent directory
for automatically mounted LDAP home directories.

## Step 5: Configure the AutoFS Master Map

```bash
sudo vim /etc/auto.master
```

Add the following entry:

```text
/rhome /etc/auto.ldap
```

### Explanation

- /rhome: Parent mount directory.
- /etc/auto.ldap: AutoFS mapping configuration file.

Save and exit:

```text
:wq
```

## Step 6: Configure the AutoFS Mapping File

```bash
sudo vim /etc/auto.ldap
```

Add:

```text
ldapuser11 -fstype=nfs,rw,sync host.domain11.example.com:/rhome/ldapuser11
```

### Configuration Explanation

| Parameter | Purpose |
|---|---|
| ldapuser11 | AutoFS map key and local subdirectory |
| -fstype=nfs | Specifies the NFS filesystem |
| rw | Requests read and write access |
| sync | Requests synchronous write operations |
| host.domain11.example.com | Remote NFS server |
| /rhome/ldapuser11 | Remote home directory |

The resulting local mount point is:

```text
/rhome/ldapuser11
```

## Step 7: Enable and Start AutoFS

```bash
sudo systemctl enable --now autofs
sudo systemctl restart autofs
```

Verify the service:

```bash
systemctl status autofs
systemctl is-enabled autofs
```

Expected status:

```text
active (running)
enabled
```

## Step 8: Verify Automatic Mounting

```bash
ls -ld /rhome/ldapuser11
findmnt -T /rhome/ldapuser11
df -hT /rhome/ldapuser11
```

Accessing the directory triggers AutoFS to mount
the remote NFS filesystem automatically.

## Step 9: Test LDAP User Login

From a regular non-root account:

```bash
su - ldapuser11
```

Enter the password provided by the lab environment.

Verify the current user and home directory:

```bash
whoami
pwd
```

Expected output:

```text
ldapuser11
/rhome/ldapuser11
```

## Step 10: Verify Read and Write Permissions

```bash
touch ~/autofs-test.txt
echo "AutoFS configuration successful" > ~/autofs-test.txt
cat ~/autofs-test.txt
```

Expected output:

```text
AutoFS configuration successful
```

This confirms that the LDAP user can write to
the remotely mounted home directory.

Exit the user session:

```bash
exit
```

## Step 11: Verify Persistence After Reboot

```bash
sudo reboot
```

After restarting the system:

```bash
systemctl is-enabled autofs
systemctl is-active autofs
ls /rhome/ldapuser11
findmnt -T /rhome/ldapuser11
```

The home directory should mount automatically
when accessed after rebooting.

## Troubleshooting

```bash
id ldapuser11
getent passwd ldapuser11
getent hosts host.domain11.example.com
showmount -e host.domain11.example.com
sudo automount -m
sudo journalctl -u autofs -n 50
```

| Problem | Possible Cause |
|---|---|
| User not found | LDAP or SSSD configuration |
| Server unreachable | Network connectivity issue |
| Hostname not resolved | DNS configuration issue |
| Mount failure | Incorrect AutoFS mapping |
| Permission denied | Incorrect NFS permissions |
| Read-only filesystem | NFS export configured as read-only |
| Service inactive | AutoFS service not started |

## Security Considerations

- Maintain SELinux in enforcing mode.
- Restrict NFS exports to authorized clients.
- Verify LDAP user UID and GID consistency.
- Apply the principle of least privilege.
- Avoid exposing NFS services to public networks.
- Use secure LDAP authentication with TLS.
- Verify server-side filesystem permissions.
- Do not use shared lab passwords in production.

## Interview Questions and Answers

### 1. What is AutoFS?

AutoFS is a Linux service that automatically mounts
filesystems when they are accessed and can unmount
them after inactivity.

### 2. What is NFS?

Network File System allows systems to access remote
files and directories over a network.

### 3. What is LDAP?

Lightweight Directory Access Protocol provides
centralized access to directory information,
including users, groups, and identity attributes.

### 4. What is the difference between AutoFS and fstab?

AutoFS mounts filesystems on demand, while fstab
typically defines static filesystem mounts.

### 5. What is the purpose of /etc/auto.master?

It defines AutoFS parent mount directories and
their associated mapping files.

### 6. What port does NFS use?

NFSv4 primarily uses TCP port 2049.

### 7. Does AutoFS authenticate LDAP users?

No. LDAP and SSSD provide identity and authentication
services, while AutoFS manages filesystem mounting.

### 8. Why use AutoFS for LDAP home directories?

It enables centralized users to access their home
directories from multiple Linux systems without
permanently mounting every directory.

### 9. Does the rw option guarantee write access?

No. The NFS server export, filesystem permissions,
and user identity must also permit write access.

### 10. How do you verify an AutoFS mount?

```bash
findmnt -T /rhome/ldapuser11
```

## Skills Practiced

- Linux system administration
- AutoFS configuration
- NFS client configuration
- LDAP integration
- Centralized identity management
- SSSD user verification
- Filesystem permissions
- Systemd service management
- Network troubleshooting
- Persistent filesystem configuration
- Identity and Access Management

## Resume Bullet

After successful lab completion:

- Integrated LDAP-based identity services with NFS
  and AutoFS on enterprise Linux, implementing
  on-demand home directory mounting, persistent
  service configuration, and user-level read/write
  access validation.

## Lab Completion Checklist

- [ ] AutoFS installed
- [ ] NFS utilities installed
- [ ] LDAP user verified
- [ ] NFS server verified
- [ ] Master map configured
- [ ] AutoFS mapping configured
- [ ] AutoFS service enabled
- [ ] Automatic mounting verified
- [ ] LDAP login verified
- [ ] Read and write permissions verified
- [ ] Persistence verified after reboot

## Lab Environment Note

The specified hostname belongs to a training
environment. A working LDAP and NFS server is
required to complete this lab.

The original question references both /home and
/rhome as remote paths. This guide uses /rhome
based on the detailed requirement. Verify the
actual NFS export before configuring AutoFS.

## Technologies Used

- Red Hat Enterprise Linux 9/10
- AutoFS
- NFS
- LDAP
- SSSD
- Systemd
- SELinux
- Linux CLI

## Author

Farhan Muntasir

RHCSA Preparation | Linux Administration |
Identity and Access Management | Cybersecurity
