
# RHCSA Lab 88 – AutoFS LDAP Home Directory Mounting

## Lab Overview

This lab demonstrates how to configure AutoFS to automatically mount a specific LDAP user's remote home directory through NFS.

The configuration ensures that only the LDAP user corresponding to the client hostname has an automatically mounted home directory.

## Objectives

- Install and configure AutoFS.
- Verify LDAP user identity.
- Configure user-specific NFS mounting.
- Configure read and write access.
- Enable persistent SELinux settings.
- Verify automatic mounting after reboot.
- Troubleshoot NFS and AutoFS services.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | RHEL 9/10 |
| NFS Server | instructor.example.com |
| Server IP | 192.168.0.254 |
| Client Hostname | server1.example.com |
| LDAP User | ldapuser1 |
| Remote Directory | /home/guests/ldapuser1 |
| Local Mount Point | /home/guests/ldapuser1 |
| Filesystem | NFS |
| Automount Service | AutoFS |

## Prerequisites

- LDAP authentication is already configured.
- The NFS server is reachable.
- The remote home directory already exists.
- The NFS server permits access from the client.
- The LDAP user's UID and GID match the remote directory ownership.

This lab assumes station number 1. Replace the username and directory paths according to your environment.

## Step 1: Install Required Packages

```bash
sudo dnf install -y autofs nfs-utils
```

### Explanation

- autofs: Automatically mounts filesystems on demand.
- nfs-utils: Provides NFS client and server utilities.
- -y: Automatically confirms package installation.

## Step 2: Verify LDAP User and Network Connectivity

```bash
hostname
id ldapuser1
getent passwd ldapuser1
ping -c 4 192.168.0.254
```

Verify the NFS server exports:

```bash
showmount -e instructor.example.com
```

Note: showmount may not display exports on NFSv4-only servers.

## Step 3: Create the Parent Mount Directory

```bash
sudo mkdir -p /home/guests
```

The -p option creates missing parent directories.

AutoFS will manage the individual user mount point.

## Step 4: Configure the AutoFS Master Map

```bash
sudo vi /etc/auto.master.d/ldap.autofs
```

Add:

```text
/home/guests /etc/auto.ldap --timeout=60
```

### Explanation

- /home/guests: Parent mount directory.
- /etc/auto.ldap: Indirect AutoFS map.
- --timeout=60: Allows idle mounts to expire after 60 seconds.

## Step 5: Configure the Indirect Map

```bash
sudo vi /etc/auto.ldap
```

Add:

```text
ldapuser1 -fstype=nfs,rw,hard instructor.example.com:/home/guests/ldapuser1
```

### Configuration Explanation

| Parameter | Purpose |
|---|---|
| ldapuser1 | Specific user directory key |
| -fstype=nfs | Specifies the NFS filesystem |
| rw | Requests read and write access |
| hard | Retries unavailable NFS requests |
| instructor.example.com | Remote NFS server |
| /home/guests/ldapuser1 | Remote home directory |

## Why Not Use a Wildcard?

A wildcard map would automatically map any requested username:

```text
* -fstype=nfs,rw,hard instructor.example.com:/home/guests/&
```

This lab requires only the corresponding LDAP user's home directory to be mapped.

Therefore, an explicit user-specific map is required.

## Step 6: Enable and Start AutoFS

```bash
sudo systemctl enable --now autofs
sudo systemctl restart autofs
```

Verify:

```bash
systemctl is-active autofs
systemctl is-enabled autofs
```

Expected output:

```text
active
enabled
```

## Step 7: Configure SELinux

```bash
sudo setsebool -P use_nfs_home_dirs on
```

Verify:

```bash
getsebool use_nfs_home_dirs
```

Expected output:

```text
use_nfs_home_dirs --> on
```

The -P option makes the SELinux Boolean persistent across reboots.

## Step 8: Trigger Automatic Mounting

```bash
ls -ld /home/guests/ldapuser1
```

Accessing the directory triggers AutoFS to mount the remote NFS filesystem.

Verify:

```bash
findmnt -T /home/guests/ldapuser1
df -hT /home/guests/ldapuser1
```

## Step 9: Verify LDAP User Authentication

From a regular non-root account:

```bash
su - ldapuser1
```

Enter the password provided by the lab administrator.

Verify:

```bash
whoami
id
pwd
```

Expected username and home directory:

```text
ldapuser1
/home/guests/ldapuser1
```

## Step 10: Verify Write Permissions

```bash
touch ~/testfile.txt
echo "RHCSA Lab 88" > ~/testfile.txt
cat ~/testfile.txt
ls -l ~/testfile.txt
```

Expected output:

```text
RHCSA Lab 88
```

The NFS server must permit write access. The rw mount option does not override server-side permissions.

## Step 11: Verify User-Specific Mounting

Exit the LDAP user session:

```bash
exit
```

Test another user's directory:

```bash
ls -ld /home/guests/ldapuser2
```

Expected result, assuming no other maps exist:

```text
No such file or directory
```

This confirms that the AutoFS map does not automatically mount other users' home directories.

AutoFS mapping is not an access-control mechanism. NFS server-side export restrictions and filesystem permissions must enforce security.

## Step 12: Verify Persistence After Reboot

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-enabled autofs
systemctl is-active autofs
getsebool use_nfs_home_dirs
ls /home/guests/ldapuser1
findmnt -T /home/guests/ldapuser1
```

## Troubleshooting Commands

```bash
sudo journalctl -u autofs -n 50
sudo automount -m
systemctl status autofs
findmnt -t nfs,nfs4
getent passwd ldapuser1
id ldapuser1
showmount -e instructor.example.com
```

## Important Configuration Files

| File | Purpose |
|---|---|
| /etc/auto.master | Main AutoFS configuration |
| /etc/auto.master.d/ldap.autofs | Custom master map |
| /etc/auto.ldap | User-specific indirect map |
| /etc/exports | NFS server export configuration |
| /etc/sssd/sssd.conf | SSSD authentication configuration |

## Interview Questions and Answers

### 1. What is AutoFS?

AutoFS is a Linux service that automatically mounts filesystems when they are accessed and unmounts them when they become idle.

### 2. What is NFS?

Network File System allows Linux and Unix systems to access files and directories over a network.

### 3. What is an indirect map?

An indirect map defines individual mount points underneath a common parent directory.

### 4. What is the purpose of auto.master?

It defines parent mount directories and their associated AutoFS maps.

### 5. What is the difference between AutoFS and fstab?

AutoFS mounts filesystems on demand, while standard fstab entries generally mount filesystems during boot or through explicit mount commands.

### 6. Why is the wildcard map not used in this lab?

The requirement is to mount only the corresponding LDAP user's home directory rather than dynamically mapping every user.

### 7. Does AutoFS authenticate LDAP users?

No. LDAP and SSSD provide centralized identity and authentication. AutoFS manages filesystem mounting.

### 8. Why enable use_nfs_home_dirs?

This SELinux Boolean permits supported access to NFS-mounted home directories.

### 9. What is the default NFSv4 port?

TCP port 2049.

### 10. How do you verify an automatic NFS mount?

```bash
findmnt -T /home/guests/ldapuser1
```

## Skills Demonstrated

- Linux System Administration
- AutoFS Configuration
- NFS Administration
- LDAP Integration
- Identity and Access Management
- SELinux Administration
- Filesystem Management
- Systemd Service Management
- Network Troubleshooting
- Persistent System Configuration

## Lab Completion Checklist

- [ ] Install required packages
- [ ] Verify LDAP user identity
- [ ] Verify NFS connectivity
- [ ] Create parent mount directory
- [ ] Configure AutoFS master map
- [ ] Configure user-specific indirect map
- [ ] Enable AutoFS service
- [ ] Configure SELinux
- [ ] Verify automatic mounting
- [ ] Verify user write permissions
- [ ] Verify other users are not automatically mapped
- [ ] Verify persistence after reboot

## Resume Bullet Point

After successful completion:

- Implemented user-specific NFS home directory automounting using AutoFS and LDAP, configured persistent SELinux policies, and validated filesystem permissions, centralized user access, and reboot persistence through 12 verification tasks.

## Conclusion

This lab demonstrates enterprise Linux remote home directory management using LDAP, NFS, AutoFS, and SELinux.

The configuration provides on-demand filesystem mounting and persistent service management while integrating centralized user identities.

## Author

Farhan Muntasir

GitHub: https://github.com/farhan115
