# RHCSA Lab 96 - Configure a YUM/DNF Repository

## Lab Overview

This lab demonstrates how to configure a remote software
repository on Red Hat Enterprise Linux using YUM and DNF.

The objective is to configure the provided repository
as an enabled package source and verify that the system
can retrieve package information.

## Lab Requirements

- Configure the provided HTTP repository.
- Create a persistent repository configuration file.
- Enable the repository.
- Refresh repository metadata.
- Verify package availability.
- Ensure the configuration survives a reboot.

## Environment

- Operating System: RHEL 9/10
- Package Manager: DNF/YUM
- Protocol: HTTP
- Port: TCP 80
- Repository ID: base
- Configuration Directory: /etc/yum.repos.d/
- Estimated Time: 10-15 minutes

## Repository Information

| Parameter | Value |
|-----------|-------|
| Repository ID | base |
| Repository Name | Base Repository |
| Server | server.domain11.example.com |
| Repository Path | /pub/x86_64/Server |
| Enabled | Yes |
| GPG Verification | Disabled for this lab only |

## What is a Software Repository?

A software repository is a centralized location that
stores software packages and package metadata.

Linux package managers use repositories to install,
update, remove, and manage software dependencies.

## YUM vs DNF

| YUM | DNF |
|-----|-----|
| Traditional package manager | Modern package manager |
| Used in older RHEL versions | Used in modern RHEL versions |
| yum install | dnf install |
| yum repolist | dnf repolist |
| yum clean all | dnf clean all |

## Step 1: Check Existing Repositories

```bash
sudo dnf repolist --all
```

This command displays enabled and disabled repositories.

Check existing repository configuration files:

```bash
ls -l /etc/yum.repos.d/
```

## Step 2: Verify Repository Connectivity

Check DNS resolution:

```bash
getent hosts server.domain11.example.com
```

Check repository metadata availability:

```bash
curl -I http://server.domain11.example.com/pub/x86_64/Server/repodata/repomd.xml
```

Expected HTTP response:

```text
HTTP/1.1 200 OK
```

The repository server must be reachable and contain
valid repository metadata.

The provided hostname is a lab-specific address.
It may not be accessible outside the lab environment.

## Step 3: Create the Repository Configuration

```bash
sudo vi /etc/yum.repos.d/base.repo
```

Add the following configuration:

```ini
[base]
name=Base Repository
baseurl=http://server.domain11.example.com/pub/x86_64/Server
enabled=1
gpgcheck=0
```

Save and exit:

```text
:wq
```

## Repository Configuration Explanation

| Parameter | Purpose |
|-----------|---------|
| [base] | Unique repository identifier |
| name | Human-readable repository name |
| baseurl | Location of packages and metadata |
| enabled=1 | Enables the repository |
| enabled=0 | Disables the repository |
| gpgcheck=0 | Disables package signature verification |
| gpgcheck=1 | Enables package signature verification |

Disabling GPG verification is acceptable only for this
controlled lab requirement.

Production environments should use trusted repositories,
HTTPS, and GPG signature verification.

## Step 4: Verify the Configuration File

```bash
cat /etc/yum.repos.d/base.repo
```

Expected output:

```ini
[base]
name=Base Repository
baseurl=http://server.domain11.example.com/pub/x86_64/Server
enabled=1
gpgcheck=0
```

## Step 5: Clean Existing Package Metadata

```bash
sudo dnf clean all
```

This command removes cached package metadata and other
cached repository data.

It does not uninstall installed packages.

## Step 6: Download Repository Metadata

```bash
sudo dnf --disablerepo='*' --enablerepo=base makecache
```

Expected output:

```text
Metadata cache created.
```

DNF downloads repository metadata and prepares the
local cache for package management operations.

## Step 7: Verify the Repository

```bash
sudo dnf repolist
```

Expected output includes:

```text
repo id       repo name
base          Base Repository
```

Display detailed repository information:

```bash
sudo dnf repoinfo base
```

## Step 8: Verify Available Packages

```bash
sudo dnf --disablerepo='*' --enablerepo=base list available
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| dnf | Package management utility |
| --disablerepo='*' | Temporarily disables all repositories |
| --enablerepo=base | Enables only the base repository |
| list available | Lists available software packages |

This verifies that package information is retrieved
specifically from the newly configured repository.

## Step 9: Test Package Installation

If the repository contains the tree package:

```bash
sudo dnf --disablerepo='*' --enablerepo=base install tree
```

Verify the installation:

```bash
rpm -q tree
```

Display the installed package version:

```bash
tree --version
```

Package installation requires compatible packages and
all necessary dependencies to be available.

## Step 10: Verify Persistence

The repository configuration is stored permanently
under /etc/yum.repos.d/.

Reboot the lab system if required:

```bash
sudo reboot
```

After logging back in:

```bash
sudo dnf repolist
```

The base repository should remain enabled.

## Repository Architecture

Linux Client
     |
     v
DNF Package Manager
     |
     v
/etc/yum.repos.d/base.repo
     |
     v
HTTP Repository Server
     |
     v
Repository Metadata and RPM Packages
     |
     v
Package Installation and Updates

## Important Repository Commands

| Command | Purpose |
|---------|---------|
| dnf repolist | Lists enabled repositories |
| dnf repolist --all | Lists all repositories |
| dnf repoinfo | Displays repository information |
| dnf clean all | Removes cached repository data |
| dnf makecache | Downloads repository metadata |
| dnf list available | Lists available packages |
| dnf list installed | Lists installed packages |
| dnf search | Searches for packages |
| dnf install | Installs packages |
| dnf remove | Removes packages |
| dnf upgrade | Updates installed packages |
| rpm -q | Verifies package installation |

## Troubleshooting

### Problem 1: Repository Does Not Appear

Check the configuration file:

```bash
cat /etc/yum.repos.d/base.repo
```

Ensure the following setting exists:

```ini
enabled=1
```

The correct parameter is enabled, not enable.

### Problem 2: Cannot Resolve Repository Hostname

```bash
getent hosts server.domain11.example.com
cat /etc/resolv.conf
nmcli device show
```

Verify DNS configuration and network connectivity.

### Problem 3: Failed to Download Metadata

```bash
curl -I http://server.domain11.example.com/pub/x86_64/Server/repodata/repomd.xml
```

Check the repository URL, server availability,
network connectivity, and repository metadata.

### Problem 4: Outdated Repository Cache

```bash
sudo dnf clean all
sudo dnf makecache
```

### Problem 5: Package Not Found

```bash
sudo dnf search tree
sudo dnf repolist
```

Verify that the package exists in an enabled and
compatible repository.

### Problem 6: GPG Signature Verification Failure

Verify the repository's trusted GPG key and package
signatures.

Do not permanently disable signature verification
as a general production troubleshooting solution.

## RHCSA Exam Quick Answer

Create the repository configuration:

```bash
sudo vi /etc/yum.repos.d/base.repo
```

Add:

```ini
[base]
name=Base Repository
baseurl=http://server.domain11.example.com/pub/x86_64/Server
enabled=1
gpgcheck=0
```

Verify:

```bash
sudo dnf clean all
sudo dnf repolist
sudo dnf --disablerepo='*' --enablerepo=base makecache
sudo dnf --disablerepo='*' --enablerepo=base list available
```

## Interview Questions and Answers

### Q1. What is a Linux software repository?

A centralized location containing software packages
and metadata used by package managers.

### Q2. Where are repository configuration files stored?

```text
/etc/yum.repos.d/
```

### Q3. What is the purpose of baseurl?

It specifies the location of the repository packages
and metadata.

### Q4. What does enabled=1 mean?

The repository is enabled and available for normal
package management operations.

### Q5. What does gpgcheck=0 mean?

It disables RPM package signature verification for
that repository.

### Q6. How do you list enabled repositories?

```bash
dnf repolist
```

### Q7. How do you refresh repository metadata?

```bash
sudo dnf makecache
```

### Q8. What is the purpose of dnf clean all?

It removes cached package and repository information
without uninstalling installed software.

### Q9. What is the difference between RPM and DNF?

RPM manages individual RPM packages.

DNF manages packages, repositories, and automatically
resolves available software dependencies.

### Q10. Does repository configuration survive a reboot?

Yes. Repository configuration files stored under
/etc/yum.repos.d/ are persistent.

### Q11. What is repomd.xml?

It is a repository metadata index that references
other metadata files used by the package manager.

### Q12. How do you temporarily use only one repository?

```bash
sudo dnf --disablerepo='*' --enablerepo=base list available
```

### Q13. What is the default port for an HTTP repository?

TCP port 80. HTTPS normally uses TCP port 443.

### Q14. Why is GPG verification important?

It helps verify package authenticity and integrity
using trusted cryptographic signatures.

### Q15. Does enabling a repository disable other repositories?

No. Other enabled repositories remain available.

## Skills Demonstrated

- Linux system administration
- YUM and DNF package management
- Remote repository configuration
- RPM package management
- Repository metadata management
- Software dependency management
- DNS troubleshooting
- HTTP connectivity testing
- Persistent system configuration
- Package signature verification concepts

## Lab Completion Checklist

- [ ] Checked existing repositories.
- [ ] Verified DNS resolution.
- [ ] Verified repository connectivity.
- [ ] Created repository configuration.
- [ ] Enabled the repository.
- [ ] Cleaned existing metadata.
- [ ] Downloaded repository metadata.
- [ ] Verified available packages.
- [ ] Tested package installation.
- [ ] Verified persistent configuration.

## Resume Bullet Point

- Configured and validated HTTP-based software
  repositories on RHEL Linux through 10 configuration
  and verification stages, including DNF package
  management, repository metadata synchronization,
  DNS troubleshooting, and persistent configuration.

## Conclusion

This lab provides hands-on experience in configuring
remote software repositories, managing Linux packages,
troubleshooting repository connectivity, and maintaining
persistent enterprise package management configurations.

## Author

Farhan Muntasir
