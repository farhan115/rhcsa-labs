# RHCSA Lab 110 – Tar Bzip2 Backup and Restore

## Overview

This lab demonstrates how to create a compressed backup archive using tar and bzip2 on Red Hat Enterprise Linux. It also covers archive verification, compression integrity testing, file restoration, and data validation.

## Lab Objectives

- Create a backup of `/usr/local`.
- Store the backup as `/root/backup.tar.bz2`.
- Use bzip2 compression.
- Include hidden files and directories.
- Verify archive contents and compression integrity.
- Restore and compare the backed-up files.

## Environment

- Red Hat Enterprise Linux 9/10
- Bash Shell
- tar
- bzip2
- Root or sudo privileges

## Step 1: Install Required Packages

```bash
sudo dnf install -y tar bzip2
```

## Step 2: Verify the Source Directory

```bash
ls -la /usr/local
du -sh /usr/local
```

The `ls` command displays directory contents, while `du` reports disk usage.

## Step 3: Create the Compressed Backup

```bash
sudo tar -jcvf /root/backup.tar.bz2 -C /usr/local .
```

### Command Explanation

| Component | Description |
|---|---|
| sudo | Executes with root privileges |
| tar | Archive management utility |
| -j | Uses bzip2 compression |
| -c | Creates a new archive |
| -v | Displays processed files |
| -f | Specifies the archive filename |
| -C | Changes the working directory |
| . | Includes all directory contents, including hidden files |

## Step 4: Verify the Backup

```bash
sudo ls -lh /root/backup.tar.bz2
sudo file /root/backup.tar.bz2
```

Expected compression format:

```text
bzip2 compressed data
```

## Step 5: List Archive Contents

```bash
sudo tar -jtvf /root/backup.tar.bz2
```

The `-t` option lists archive contents without extracting files.

## Step 6: Test Compression Integrity

```bash
sudo bzip2 -t /root/backup.tar.bz2
echo $?
```

Expected exit code:

```text
0
```

An exit code of zero indicates that the compressed data passed the integrity test.

## Step 7: Restore the Backup

Create a restore directory:

```bash
sudo mkdir -p /test
```

Ensure `/test` is empty before extracting.

```bash
sudo tar -jxvf /root/backup.tar.bz2 -C /test
```

The `-x` option extracts files from the archive.

## Step 8: Verify Restored Files

```bash
sudo ls -la /test
sudo diff -qr /usr/local /test
```

Expected result: No differences, assuming the original files have not changed.

## Linux Compression Reference

| Compression | Extension | Create | Extract |
|---|---|---|---|
| Uncompressed | .tar | tar -cvf | tar -xvf |
| gzip | .tar.gz | tar -zcvf | tar -zxvf |
| bzip2 | .tar.bz2 | tar -jcvf | tar -jxvf |
| xz | .tar.xz | tar -Jcvf | tar -Jxvf |

## Skills Demonstrated

- Linux system administration
- Backup and recovery
- File archiving
- Bzip2 compression
- Archive extraction
- Data integrity verification
- Filesystem management
- Command-line administration

## Interview Questions and Answers

### 1. What is tar?

A Linux utility used to combine multiple files and directories into a single archive.

### 2. What is bzip2?

A lossless compression utility used to reduce file sizes.

### 3. Which tar option enables bzip2 compression?

The lowercase `-j` option.

### 4. What is the difference between archiving and compression?

Archiving combines multiple files into one archive, while compression reduces the amount of storage required.

### 5. How do you list archive contents without extracting them?

```bash
tar -jtvf backup.tar.bz2
```

### 6. How do you extract a bzip2 archive?

```bash
tar -jxvf backup.tar.bz2
```

### 7. Why use a dot instead of an asterisk when creating a backup?

The dot includes hidden files and directories, while an asterisk normally excludes hidden files at the top level.

### 8. How do you verify compression integrity?

```bash
bzip2 -t backup.tar.bz2
```

### 9. What is the purpose of the -C option?

It changes the working directory used by tar before processing files.

### 10. Does creating an archive remove the original files?

No. Normal archive creation preserves the original files.

## RHCSA Quick Reference

```bash
sudo tar -jcvf /root/backup.tar.bz2 -C /usr/local .
sudo tar -jtvf /root/backup.tar.bz2
sudo bzip2 -t /root/backup.tar.bz2
```

## Resume Bullet

- Implemented Linux backup and recovery procedures using tar and bzip2, performing compressed archive creation, extraction, integrity testing, and source-to-restore data validation.

## Expected Lab Outcome

A valid bzip2-compressed backup of `/usr/local` is created at `/root/backup.tar.bz2`, with archive contents and restoration verified.

## Author

Farhan Muntasir

## Project Category

RHCSA | Linux Administration | Backup and Recovery | RHEL | File Compression
