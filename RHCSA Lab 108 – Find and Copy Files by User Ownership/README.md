# RHCSA Lab 108 – Find and Copy Files by User Ownership

## Overview

This lab demonstrates how to locate files owned by a specific
Linux user and copy them into a designated directory while
preserving file ownership, permissions, timestamps, and
original directory structure.

## Lab Environment

- Operating System: RHEL 9/10
- Topic: File Management and Ownership
- Difficulty: Beginner
- Estimated Time: 5–10 minutes
- Tools: find, cp, mkdir, stat, id

## Lab Requirements

- Locate all regular files owned by the user ira.
- Create the /root/findresults directory.
- Copy all matching files into the destination directory.
- Preserve file ownership and permissions.
- Verify the copied files.

## Step 1: Verify the User Account

```bash
id ira
getent passwd ira
```

If the user does not exist in the practice environment:

```bash
sudo useradd -m ira
```

## Step 2: Create the Destination Directory

```bash
sudo mkdir -p /root/findresults
```

### Command Explanation

- sudo: Executes with administrative privileges.
- mkdir: Creates a directory.
- -p: Creates missing parent directories.
- /root/findresults: Destination directory.

## Step 3: Locate Files Owned by ira

```bash
sudo find / -path /root/findresults -prune -o \
-type f -user ira -print
```

### Command Explanation

| Component | Purpose |
|---|---|
| find | Searches the filesystem |
| / | Starts searching from the root directory |
| -path | Matches a specified path |
| -prune | Excludes the destination directory |
| -o | Logical OR operator |
| -type f | Searches for regular files |
| -user ira | Matches files owned by ira |
| -print | Displays matching file paths |

Example output:

```text
/home/ira/.bashrc
/home/ira/.bash_profile
/home/ira/report.txt
/tmp/ira-notes.txt
```

## Step 4: Copy All Matching Files

```bash
sudo find / -path /root/findresults -prune -o \
-type f -user ira -exec cp -a --parents {} /root/findresults/ \;
```

### Command Explanation

| Component | Purpose |
|---|---|
| -exec | Executes a command on matching files |
| cp | Copies files |
| -a | Preserves file attributes |
| --parents | Preserves original directory structure |
| {} | Represents each matching file |
| /root/findresults/ | Destination directory |
| \; | Terminates the exec command |

The --parents option prevents files with identical names
from overwriting each other.

The -prune option prevents the find command from searching
inside the destination directory.

## Step 5: Verify the Copied Files

```bash
sudo ls -laR /root/findresults
```

Verify file ownership:

```bash
sudo find /root/findresults -type f -user ira -ls
```

Count the copied files:

```bash
sudo find /root/findresults -type f -user ira | wc -l
```

Verify individual file attributes, if the example file exists:

```bash
sudo stat /root/findresults/home/ira/report.txt
```

## Step 6: Create Sample Files for Practice (Optional)

```bash
sudo -u ira touch /home/ira/file1.txt
sudo -u ira touch /home/ira/file2.txt
sudo -u ira touch /tmp/ira-file3.txt
```

Verify ownership:

```bash
ls -l /home/ira/file*.txt /tmp/ira-file3.txt
```

Repeat the find and copy command to copy the sample files.

## RHCSA Quick Solution

```bash
sudo mkdir -p /root/findresults

sudo find / -path /root/findresults -prune -o \
-type f -user ira -exec cp -a --parents {} /root/findresults/ \;

sudo find /root/findresults -type f -user ira -ls
```

## Important Notes

- Redirecting find output with > only saves file paths.
  It does not copy the actual files.
- The -type f option restricts results to regular files.
- The cp -a option preserves ownership and permissions.
- The --parents option prevents filename collisions.
- The -prune option excludes the destination directory.
- Review any search or copy errors before considering
  the lab complete.

## Commands Used

| Command | Purpose |
|---|---|
| id | Display user identity |
| getent passwd | Retrieve user account information |
| mkdir -p | Create directories |
| find -user | Search files by user ownership |
| find -type f | Search regular files |
| find -prune | Exclude directories |
| find -exec | Execute commands on matching files |
| cp -a | Copy files while preserving attributes |
| cp --parents | Preserve directory structure |
| ls -laR | Recursively display file information |
| stat | Display detailed file attributes |
| wc -l | Count output lines |

## Interview Questions and Answers

### Q1. How do you find files owned by a specific user?

```bash
sudo find / -type f -user ira
```

### Q2. What is the difference between find and locate?

find searches the filesystem directly, while locate
searches a previously generated file database.

### Q3. What does -exec do?

It executes a specified command against matching
search results.

### Q4. What does {} represent in a find command?

It represents the matching file or directory path.

### Q5. Why use cp -a instead of cp?

The archive option preserves file ownership,
permissions, timestamps, and other attributes.

### Q6. What is the difference between -user and -uid?

-user matches ownership by username or user ID,
while -uid matches the numerical user ID.

### Q7. What is the purpose of -prune?

It prevents find from descending into a matching
directory.

### Q8. How do you find files without a valid owner?

```bash
sudo find / -nouser
```

### Q9. How do you find files larger than 100 MiB?

```bash
sudo find / -type f -size +100M
```

### Q10. How do you find files owned by a specific group?

```bash
sudo find / -type f -group admin
```

## Skills Practiced

- Linux system administration
- File ownership management
- File discovery and filtering
- Linux command-line automation
- File attribute preservation
- Directory management
- Identity-based file searches
- File permission verification
- Backup and recovery fundamentals

## Lab Completion Checklist

- [ ] Verified user ira exists.
- [ ] Created the destination directory.
- [ ] Located files owned by ira.
- [ ] Copied all matching regular files.
- [ ] Preserved file ownership and permissions.
- [ ] Preserved original directory structure.
- [ ] Prevented filename collisions.
- [ ] Verified and counted copied files.

## Resume Bullet

- Implemented ownership-based file discovery and automated
  file copying on RHEL using 8 Linux command-line utilities,
  preserving file permissions, ownership, timestamps,
  and directory structures.

## Conclusion

This lab demonstrates essential Linux file management,
ownership-based searching, command execution, and file
attribute preservation skills relevant to RHCSA certification,
Linux system administration, IAM, and backup operations.
