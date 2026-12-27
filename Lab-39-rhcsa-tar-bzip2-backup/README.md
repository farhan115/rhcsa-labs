# RHCSA Lab 39 – Backup and Compression Using tar and bzip2

## Overview

This hands-on RHCSA lab demonstrates Linux backup creation, file archiving, bzip2 compression, data restoration, and backup integrity verification on Red Hat Enterprise Linux (RHEL 9/10).

## Lab Objectives

- Create a backup of /usr/local.
- Compress the archive using bzip2.
- Save the backup as /root/backup.tar.bz2.
- Inspect and verify archive contents.
- Restore files from the backup.
- Verify restored data integrity.

## Step 1 – Obtain Root Access

```bash
sudo -i
```

## Step 2 – Install Required Packages

```bash
dnf install -y tar bzip2
```

## Step 3 – Inspect the Source Directory

```bash
ls -la /usr/local
du -sh /usr/local
```

## Step 4 – Create the Backup

```bash
tar -cjvf /root/backup.tar.bz2 -C /usr/local .
```

### Command Explanation

| Option | Description |
|---|---|
| -c | Create a new archive |
| -j | Use bzip2 compression |
| -v | Display processing details |
| -f | Specify the archive filename |
| -C | Change the working directory |
| . | Include all directory contents |

## Step 5 – Verify the Backup

```bash
ls -lh /root/backup.tar.bz2
file /root/backup.tar.bz2
tar -tjvf /root/backup.tar.bz2
```

## Step 6 – Check Backup Integrity

```bash
bzip2 -t /root/backup.tar.bz2
echo $?
```

Expected exit status: 0.

## Step 7 – Restore the Backup

Ensure /test is empty before extracting.

```bash
mkdir -p /test
tar -xjvf /root/backup.tar.bz2 -C /test
```

## Step 8 – Verify Restored Data

```bash
diff -r --no-dereference /usr/local /test
echo $?
```

Expected result: No differences and exit status 0, assuming the source directory has not changed.

## Expected Results

- Backup archive successfully created.
- Archive compressed using bzip2.
- Original directory contents preserved.
- Backup integrity verified.
- Files successfully restored.

## Interview Questions and Answers

### 1. What is tar?

A Linux utility used to combine files and directories into a single archive.

### 2. What is bzip2?

A lossless compression utility used to reduce file size.

### 3. What is the difference between gzip and bzip2?

gzip generally provides faster compression, while bzip2 often provides better compression ratios.

### 4. Which tar option enables bzip2 compression?

The -j option.

### 5. How do you list archive contents?

```bash
tar -tjf backup.tar.bz2
```

### 6. How do you extract a bzip2 archive?

```bash
tar -xjf backup.tar.bz2
```

### 7. Why is backup verification important?

It confirms that backup data is readable and can be successfully restored.

## Real-World Applications

- Linux server backup management
- Disaster recovery
- System administration
- Configuration file backups
- DevOps infrastructure maintenance
- Data integrity verification

## Skills Practiced

- Linux System Administration
- Backup and Recovery
- File Archiving
- bzip2 Compression
- Data Integrity Verification
- RHCSA EX200 Preparation

## Resume Bullet Point

- Implemented a five-stage Linux backup and recovery workflow using tar and bzip2, including archive creation, compression, integrity testing, data restoration, and content verification.

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 39
