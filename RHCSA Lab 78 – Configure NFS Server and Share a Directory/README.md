# RHCSA Lab 78 – NFS Server Configuration

## Overview

This lab demonstrates how to configure an NFS server,
export a directory, configure firewall access, and
mount the shared filesystem on a Linux client.

## Environment

- RHEL 9/10
- NFSv4
- Two Linux virtual machines
- Systemd
- Firewalld

## Objectives

- Install NFS utilities.
- Configure an NFS shared directory.
- Restrict access to an authorized network.
- Enable persistent NFS services.
- Configure firewall access.
- Mount a remote filesystem.
- Configure persistent client mounting.

## Server Configuration

```bash
sudo -i
dnf install nfs-utils -y
mkdir -p /data
chmod 755 /data
echo "RHCSA Lab 78 - NFS Server" > /data/test.txt
vim /etc/exports
```

Add the following export:

```text
/data 192.168.1.0/24(rw,sync,root_squash)
```

Enable the NFS service:

```bash
systemctl enable --now nfs-server
exportfs -rav
```

Configure the firewall using the active zone:

```bash
firewall-cmd --permanent --zone=public --add-service=nfs
firewall-cmd --reload
```

## Server Verification

```bash
systemctl status nfs-server
systemctl is-enabled nfs-server
exportfs -v
ss -lnt | grep ':2049'
```

## Client Configuration

```bash
sudo dnf install nfs-utils -y
sudo mkdir -p /mnt/nfs
sudo mount -t nfs -o vers=4 192.168.1.100:/data /mnt/nfs
```

## Persistent Mount

Edit /etc/fstab:

```fstab
192.168.1.100:/data /mnt/nfs nfs defaults,_netdev,vers=4 0 0
```

Apply and verify:

```bash
sudo umount /mnt/nfs
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
findmnt /mnt/nfs
cat /mnt/nfs/test.txt
```

## Security

- Restricted access to the authorized subnet.
- Enabled root squashing.
- Preserved Linux filesystem permissions.
- Configured firewall access for NFS.

## Expected Results

- NFS server is running and enabled.
- Shared directory is exported.
- Client can access the remote filesystem.
- Client mount persists after reboot.

## Skills Practiced

- Linux System Administration
- NFS Server Administration
- Network Storage
- Firewall Configuration
- Systemd Service Management
- Filesystem Permissions
- Persistent Mounting
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 78
