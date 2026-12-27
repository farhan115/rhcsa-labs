# RHCSA Lab 25 - YUM/DNF Repository Configuration

## Overview

This hands-on RHCSA lab demonstrates software
repository configuration, RPM package management,
repository metadata synchronization, persistent
configuration, and Linux package management
troubleshooting.

## Lab Requirements

- Repository ID: lab-repo
- Repository Name: RHCSA Software Repository
- Protocol: HTTP
- Package Manager: YUM/DNF
- Operating System: RHEL
- Configuration Directory: /etc/yum.repos.d/

## Objectives

- Configure a custom software repository.
- Understand repository configuration files.
- Verify repository network connectivity.
- Refresh repository metadata.
- Verify package availability.
- Test package installation.
- Understand GPG signature verification.

## Verify Operating System

```bash
cat /etc/redhat-release
dnf --version
```

## Check Existing Repositories

```bash
sudo dnf repolist
sudo dnf repolist --all
ls -l /etc/yum.repos.d/
```

## Verify Network Connectivity

```bash
ip -br addr
ip route
getent hosts server.domain11.example.com
```

## Create Repository Configuration

```bash
sudo vi /etc/yum.repos.d/lab-repo.repo
```

Add the following configuration:

```ini
[lab-repo]
name=RHCSA Software Repository
baseurl=http://server.domain11.example.com/pub/x86_64/Server/
enabled=1
gpgcheck=0
```

The repository URL belongs to a private practice
environment. A reachable repository is required.

Disabling GPG verification is intended only for
this isolated practice scenario. Production
repositories should use trusted signing keys.

## Configuration Explanation

- Repository ID: Unique repository identifier.
- name: Human-readable repository name.
- baseurl: Location of packages and metadata.
- enabled: Controls repository availability.
- gpgcheck: Controls RPM signature verification.

## Refresh Repository Metadata

```bash
sudo dnf clean all

sudo dnf --disablerepo='*' \
--enablerepo=lab-repo makecache
```

## Verify Repository

```bash
sudo dnf repolist
sudo dnf repoinfo lab-repo
```

## List Available Packages

```bash
sudo dnf --disablerepo='*' \
--enablerepo=lab-repo list available
```

## Test Package Installation

If the tree package is available:

```bash
sudo dnf --disablerepo='*' \
--enablerepo=lab-repo install -y tree

rpm -q tree
```

## Troubleshooting

```bash
sudo dnf repolist --all
sudo dnf clean all
sudo dnf makecache
ip route
cat /etc/resolv.conf
```

## Expected Results

- Custom repository configuration exists.
- Repository is enabled.
- Repository metadata downloads successfully.
- Available packages can be listed.
- Packages can be installed when dependencies
  are available.
- Repository configuration persists after reboot.

## Security Concepts

- Software supply chain security
- RPM package signature verification
- Trusted software repositories
- Secure package distribution
- Repository integrity
- Dependency management

## Skills Practiced

- Linux system administration
- YUM and DNF package management
- RPM package administration
- Repository configuration
- Network troubleshooting
- Software deployment
- Repository metadata management
- RHCSA EX200 preparation

## Author

Farhan Muntasir
