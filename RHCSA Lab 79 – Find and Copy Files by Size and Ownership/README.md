# RHCSA Lab 79 – Find Files by Size and Ownership

## Overview

This lab demonstrates Linux filesystem searching
using the find command, filtering by size and
ownership, and copying matching files and directories
while preserving their original attributes.

## Environment

- RHEL 9/10
- Bash
- Linux filesystem
- Root privileges

## Objectives

- Find items matching a size of 10 KiB.
- Find files and directories owned by Lucy.
- Copy matching items to /tmp/findfiles.
- Preserve ownership and permissions.
- Verify copied file attributes.

## Create Destination

```bash
mkdir -p /tmp/findfiles
chmod 700 /tmp/findfiles
```

## Search by Size

```bash
find /etc -size 10k
```

## Copy Matching Items

```bash
find /etc -size 10k -exec cp -a --parents {} /tmp/findfiles/ \;
```

## Search and Copy by Ownership

```bash
find / \( -path /tmp/findfiles -o -path /proc -o -path /sys -o -path /dev -o -path /run \) -prune -o -user lucy -exec cp -a --parents {} /tmp/findfiles/ \;
```

## Verification

```bash
ls -lR /tmp/findfiles
find /tmp/findfiles -user lucy
find /tmp/findfiles -type f -size 10k
```

## Security Considerations

- Restrict access to the destination directory.
- Preserve original ownership and permissions.
- Exclude virtual system directories.
- Avoid recursively searching the destination.
- Preserve source paths to prevent filename collisions.

## Skills Practiced

- Linux System Administration
- Filesystem Management
- File Ownership
- Linux Permissions
- Bash Commands
- File Attribute Preservation
- Automated File Searching

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 79
