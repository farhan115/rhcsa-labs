# RHCSA Lab 66 – NFS Server Troubleshooting

## Overview

This lab demonstrates how to troubleshoot and
configure an NFS server when shared directories
are not displayed using the showmount command.

## Environment

- RHEL 9/10
- NFS
- RPCbind
- Systemd
- Firewalld

## Objectives

- Troubleshoot unavailable NFS exports.
- Configure NFS server services.
- Enable persistent service startup.
- Configure firewall rules.
- Verify shared directories.
- Test NFS client access.

## Step 1: Check Existing Configuration

```bash
sudo cat /etc/exports
sudo exportfs -v
```

## Step 2: Install NFS Utilities

```bash
sudo dnf install -y nfs-utils
```

## Step 3: Enable Required Services

```bash
sudo systemctl enable --now rpcbind
sudo systemctl enable --now nfs-server
```

## Step 4: Reload NFS Exports

```bash
sudo exportfs -rav
sudo exportfs -v
```

## Step 5: Configure Firewall

Use the appropriate firewall zone.

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --permanent --add-service=rpc-bind
sudo firewall-cmd --permanent --add-service=mountd
sudo firewall-cmd --reload
```

## Step 6: Verify Shared Directories

```bash
showmount -e localhost
sudo exportfs -v
rpcinfo -p localhost
```

## Step 7: Create a Local Test Share

```bash
sudo mkdir -p /srv/nfs/lab66
sudo chmod 755 /srv/nfs/lab66

echo "RHCSA Lab 66 NFS Test" | \
sudo tee /srv/nfs/lab66/test.txt
```

Add the following to /etc/exports:

```text
/srv/nfs/lab66 127.0.0.1(ro,sync,root_squash)
```

Reload the configuration:

```bash
sudo exportfs -rav
```

## Step 8: Test NFS Mount

```bash
sudo mkdir -p /mnt/lab66

sudo mount -t nfs \
localhost:/srv/nfs/lab66 /mnt/lab66

findmnt /mnt/lab66
cat /mnt/lab66/test.txt
```

## Expected Results

- NFS services are active and enabled.
- Shared directories are exported.
- Required firewall services are permitted.
- NFS client can mount the shared directory.
- Shared files are accessible.

## Security Considerations

- Restrict exports to authorized clients.
- Use root_squash to restrict remote root access.
- Preserve existing firewall rules.
- Do not disable SELinux.
- Use read-only exports when appropriate.

## Skills Practiced

- Linux System Administration
- NFS Server Configuration
- Network Storage Management
- RPC Troubleshooting
- Systemd Service Management
- Firewall Configuration
- Filesystem Mounting
- Linux Security

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 66
