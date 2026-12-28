# RHCSA Lab 65 – FTP RPM Package Installation

## Overview

This lab demonstrates how to download and install
an RPM software package from a remote FTP server
using curl, RPM and DNF on RHEL 9/10.

## Lab Requirements

- Package: zsh
- FTP Server: 192.168.0.254
- Hostname: server1.example.com
- Remote Directory: /pub/updates
- Operating System: RHEL 9/10

## Objectives

- Verify remote server connectivity.
- List available RPM packages.
- Download software from an FTP server.
- Verify package integrity and signatures.
- Install packages using RPM and DNF.
- Understand dependency management.
- Verify successful software installation.

## Step 1: Check Existing Installation

```bash
rpm -q zsh
```

## Step 2: Verify Connectivity

```bash
ping -c 4 192.168.0.254
getent hosts server1.example.com
```

## Step 3: Install curl

```bash
sudo dnf install -y curl
```

## Step 4: List Available Packages

```bash
curl --list-only ftp://192.168.0.254/pub/updates/
```

## Step 5: Download the RPM

Replace EXACT-FILENAME.rpm with the actual
compatible package filename.

```bash
mkdir -p ~/rhcsa-labs/lab65
cd ~/rhcsa-labs/lab65

curl -f -O ftp://192.168.0.254/pub/updates/EXACT-FILENAME.rpm

ls -lh
```

## Step 6: Verify Package Integrity

```bash
rpm -K EXACT-FILENAME.rpm
rpm -qip EXACT-FILENAME.rpm
```

Use trusted packages and signing keys.

## Step 7: Install the Package

```bash
sudo dnf install -y ./EXACT-FILENAME.rpm
```

Alternative:

```bash
sudo rpm -ivh EXACT-FILENAME.rpm
```

## Step 8: Verify Installation

```bash
rpm -q zsh
rpm -qi zsh
rpm -ql zsh
zsh --version
which zsh
```

## Alternative Home Lab

If the original FTP server is unavailable,
download the package from configured repositories.

```bash
sudo dnf install -y dnf-plugins-core
dnf download zsh
sudo dnf install -y ./zsh-*.rpm
rpm -q zsh
```

## Expected Results

- RPM package downloaded successfully.
- Package integrity verified.
- Zsh installed successfully.
- Installed package and version verified.

## Security Considerations

- FTP does not encrypt transferred data.
- Use HTTPS or SFTP in production environments.
- Verify package signatures before installation.
- Use packages compatible with the operating system.

## Skills Practiced

- Linux System Administration
- RPM Package Management
- DNF Package Management
- FTP File Transfer
- Package Signature Verification
- Dependency Management
- Software Installation
- Network Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 65
