# RHCSA Lab 37 - Find and Copy Files by User Ownership

## Overview

This hands-on lab demonstrates Linux file
ownership searches, automated file copying,
metadata preservation, and administrative
file management on RHEL 9/10.

## Objectives

- Search the filesystem for files owned by jack.
- Create the /root/findresults directory.
- Copy matching regular files.
- Preserve file ownership and permissions.
- Verify the copied files.

## Environment

- Operating System: RHEL 9/10
- User: jack
- Search Location: /
- Destination: /root/findresults

## Step 1 - Verify User

```bash
id jack
```

If the user does not exist in the lab:

```bash
sudo useradd jack
```

## Step 2 - Create Destination

```bash
sudo mkdir -p /root/findresults
```

## Step 3 - Search Files

```bash
sudo find / -type f -user jack 2>/dev/null
```

## Step 4 - Copy Matching Files

```bash
sudo find / -path /root/findresults -prune -o \
-type f -user jack \
-exec cp -a {} /root/findresults/ \;
```

## Step 5 - Verify Results

```bash
sudo ls -la /root/findresults
sudo find /root/findresults -type f -user jack
sudo find /root/findresults -type f | wc -l
```

## Command Explanations

- find: Searches files and directories.
- -type f: Selects regular files.
- -user jack: Filters files by ownership.
- -prune: Excludes the destination directory.
- -exec: Executes commands on matching files.
- cp -a: Copies files and preserves metadata.
- {}: Represents the matching file.
- \;: Terminates the exec command.
- wc -l: Counts output lines.

## Important Considerations

Files with identical names may overwrite
one another when copied into one directory.

Use cp --parents -a to preserve the original
directory structure when necessary.

## Expected Results

- Files owned by jack are identified.
- Matching files are copied successfully.
- Original files remain unchanged.
- File ownership and permissions are preserved.

## Real-World Applications

- User account auditing
- Employee offboarding
- File ownership investigations
- Data migration
- Linux security administration
- Identity and access management

## Skills Practiced

- Linux file management
- File ownership
- File permissions
- Command-line automation
- Administrative troubleshooting
- RHCSA EX200 preparation

## Author

Farhan Muntasir
