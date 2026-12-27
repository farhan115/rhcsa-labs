# RHCSA Lab 19 - ISO Image and Persistent Loop Mounting

## Overview

This hands-on RHCSA lab demonstrates ISO image
downloading, ISO9660 filesystem mounting, loop device
configuration, and persistent filesystem mounting
on Red Hat Enterprise Linux.

## Lab Requirements

- FTP Server: 192.168.0.254
- Remote File: /pub/boot.iso
- Local ISO: /root/boot.iso
- Filesystem: ISO9660
- Mount Point: /media/cdrom
- Mount Options: loop,ro
- Persistent Configuration: /etc/fstab

## Objectives

- Download an ISO image using wget.
- Verify the downloaded ISO image.
- Configure a filesystem mount point.
- Mount an ISO using a loop device.
- Configure read-only filesystem access.
- Implement persistent mounting.
- Verify automatic mounting after reboot.

## Package Installation

```bash
sudo dnf install -y wget util-linux
```

## Network Verification

```bash
ping -c 4 192.168.0.254
```

## ISO Download

```bash
sudo wget -O /root/boot.iso ftp://192.168.0.254/pub/boot.iso
sudo ls -lh /root/boot.iso
sudo file /root/boot.iso
```

## Mount Point Creation

```bash
sudo mkdir -p /media/cdrom
```

## Manual ISO Mounting

```bash
sudo mount -t iso9660 -o loop,ro /root/boot.iso /media/cdrom
findmnt --mountpoint /media/cdrom
sudo losetup -a
ls -lah /media/cdrom
```

## Persistent Mounting

```bash
sudo umount /media/cdrom
sudo cp /etc/fstab /etc/fstab.bak
sudo vi /etc/fstab
```

Add the following entry:

```text
/root/boot.iso /media/cdrom iso9660 defaults,loop,ro 0 0
```

## Apply Configuration

```bash
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
```

## Verification

```bash
findmnt --mountpoint /media/cdrom
df -hT /media/cdrom
sudo losetup -a
ls -lah /media/cdrom
```

## Read-Only Filesystem Test

```bash
sudo touch /media/cdrom/test.txt
```

Expected result: Read-only file system.

## Reboot Verification

```bash
sudo reboot
```

After reboot:

```bash
findmnt --mountpoint /media/cdrom
df -hT /media/cdrom
ls -lah /media/cdrom
```

## Troubleshooting

```bash
sudo file /root/boot.iso
sudo losetup -a
sudo findmnt --verify
sudo journalctl -u media-cdrom.mount
```

## Expected Results

- ISO image downloaded successfully.
- ISO9660 filesystem mounted.
- Loop device configured.
- Filesystem accessible at /media/cdrom.
- Read-only access verified.
- Automatic mounting configured after reboot.

## Skills Practiced

- Linux system administration
- FTP file downloading
- Wget administration
- ISO image management
- ISO9660 filesystem administration
- Loop device configuration
- Persistent filesystem mounting
- Systemd mount management
- Linux storage troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
