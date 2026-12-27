# RHCSA Lab 47 – YUM/DNF Software Repository Configuration

## Overview

This hands-on Linux administration lab demonstrates
custom software repository configuration, remote HTTP
repositories, package metadata management, RPM package
installation, and repository troubleshooting.

## Objectives

- Configure a custom software repository.
- Understand repository configuration files.
- Manage enabled and disabled repositories.
- Generate and refresh repository metadata.
- Verify package availability.
- Install and verify RPM packages.
- Understand repository security and GPG verification.

## Environment

- Operating System: RHEL 9/10
- Package Manager: DNF/YUM
- Package Format: RPM
- Configuration Directory: /etc/yum.repos.d/
- Repository Protocol: HTTP or HTTPS

## Implementation

### Step 1 – Inspect System

```bash
sudo -i
cat /etc/redhat-release
uname -m
dnf repolist --all
```

### Step 2 – Create Repository Configuration

```bash
vim /etc/yum.repos.d/base.repo
```

Original legacy simulation configuration:

```ini
[base]
name=base
baseurl=http://instructor.example.com/pub/rhel6/dvd
enabled=1
gpgcheck=0
```

For RHEL 9/10, replace the legacy URL with a
compatible repository and configure trusted
GPG signature verification.

### Step 3 – Refresh Repository Metadata

```bash
dnf clean all
dnf --disablerepo='*' --enablerepo=base makecache
```

### Step 4 – Verify Repository

```bash
dnf repolist
dnf repoinfo base
dnf --disablerepo='*' --enablerepo=base list available
```

### Step 5 – Test Package Installation

```bash
dnf install tree
rpm -q tree
```

## Expected Results

- Custom repository successfully configured.
- Repository metadata accessible.
- Repository enabled persistently.
- Software packages available for installation.
- Package installation successfully verified.

## Security Considerations

- Use trusted software repositories.
- Enable GPG signature verification.
- Prefer HTTPS where available.
- Avoid incompatible operating system repositories.
- Disable signature verification only when explicitly
  required in an isolated lab.

## Skills Practiced

- Linux System Administration
- DNF and YUM Package Management
- RPM Package Management
- Repository Configuration
- Repository Metadata Management
- Dependency Resolution
- GPG Signature Verification
- Linux Troubleshooting
- Offline Package Installation
- RHCSA EX200 Preparation

## Real-World Applications

- Enterprise Linux patch management
- Internal software repositories
- Offline server administration
- Infrastructure provisioning
- DevOps package management
- Security vulnerability remediation

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 47
