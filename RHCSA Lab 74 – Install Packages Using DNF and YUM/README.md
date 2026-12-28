# RHCSA Lab 74 – DNF and YUM Package Management

## Overview

This lab demonstrates Linux package management
using DNF, YUM and RPM to install and verify
the dialog package on Red Hat Enterprise Linux.

## Environment

- RHEL 9/10
- DNF Package Manager
- RPM Package Manager
- Linux Terminal

## Objectives

- Verify available software repositories.
- Search for software packages.
- Install packages using DNF.
- Verify installation using RPM.
- Test installed software.
- Understand package dependencies.

## Step 1: Check Repositories

```bash
sudo dnf repolist
```

## Step 2: Search for the Package

```bash
sudo dnf search dialog
sudo dnf info dialog
```

## Step 3: Install the Package

```bash
sudo dnf install -y dialog
```

Legacy YUM alternative:

```bash
sudo yum install -y dialog
```

## Step 4: Verify Installation

```bash
rpm -q dialog
which dialog
dialog --version
```

## Step 5: Test the Package

```bash
dialog --title "RHCSA Lab 74" \
       --msgbox "Installation successful." 10 50
```

## Step 6: Check Transaction History

```bash
sudo dnf history
```

## Troubleshooting

```bash
sudo dnf repolist --all
sudo dnf clean all
sudo dnf makecache
```

Use repositories compatible with the
installed RHEL version.

## Key Concepts

- DNF manages packages and dependencies.
- RPM manages and queries RPM packages.
- Repositories provide software packages.
- Dialog creates terminal-based interfaces.
- Package installations persist after reboot.

## Skills Practiced

- Linux System Administration
- DNF and YUM Package Management
- RPM Package Verification
- Repository Management
- Dependency Management
- Software Installation
- Linux Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 74
