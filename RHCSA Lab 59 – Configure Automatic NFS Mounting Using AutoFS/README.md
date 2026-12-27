# RHCSA Lab 59 – AutoFS NFS Automatic Mounting

## Overview

This lab demonstrates how to configure automatic
on-demand mounting of a remote NFS filesystem
using AutoFS on Red Hat Enterprise Linux.

## Environment

- Operating System: RHEL 9/10
- NFS Server: server1.example.com
- Remote Directory: /data
- Local Mount Point: /mnt/data
- Mount Type: NFS
- Idle Timeout: 50 seconds

## Objectives

- Install AutoFS and NFS utilities.
- Configure an AutoFS master map.
- Configure an indirect mount map.
- Enable persistent automatic mounting.
- Verify NFS connectivity.
- Test automatic mounting and unmounting.

## Implementation

### Install Required Packages

```bash
sudo dnf install -y autofs nfs-utils
```

### Verify NFS Exports

```bash
showmount -e server1.example.com
```

### Configure Master Map

```bash
sudo vim /etc/auto.master.d/data.autofs
```

Add:

```text
/mnt /etc/auto.data --timeout=50
```

### Configure Indirect Map

```bash
sudo vim /etc/auto.data
```

Add:

```text
data -fstype=nfs,rw,hard server1.example.com:/data
```

### Enable AutoFS

```bash
sudo systemctl enable --now autofs
sudo systemctl restart autofs
```

### Trigger Automatic Mount

```bash
ls -la /mnt/data
```

### Verify Configuration

```bash
findmnt -T /mnt/data
df -hT /mnt/data
systemctl status autofs
automount -m
```

### Test Automatic Unmounting

```bash
cd /
sleep 60
findmnt -t nfs,nfs4
```

## Expected Results

- AutoFS service is enabled and running.
- NFS share mounts when accessed.
- Remote directory is available at /mnt/data.
- Idle filesystems are automatically unmounted.
- Configuration persists after reboot.

## Prerequisites

A reachable NFS server must export /data.
The server must authorize the client and provide
appropriate filesystem permissions.

## Skills Practiced

- Linux System Administration
- Network File System (NFS)
- AutoFS Configuration
- Network Storage Management
- Systemd Service Management
- Persistent Mount Configuration
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 59
