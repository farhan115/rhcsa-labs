# RHCSA Lab 101 – Collaborative Directory and SGID

## Overview

This lab demonstrates how to configure a secure collaborative
directory in Red Hat Enterprise Linux using group ownership,
Linux permissions, and the Set Group ID (SGID) special permission.

## Objectives

- Create the /home/admins directory.
- Assign adminuser as the group owner.
- Grant full directory access to group members.
- Deny access to unauthorized users.
- Enable automatic group ownership inheritance using SGID.

## Environment

- Red Hat Enterprise Linux 9/10
- Linux terminal
- Root or sudo privileges

## Step 1: Verify the Group

```bash
getent group adminuser
```

If the group does not exist, create it:

```bash
sudo groupadd adminuser
```

## Step 2: Create the Directory

```bash
sudo mkdir -p /home/admins
```

The -p option creates missing parent directories and prevents
an error if the directory already exists.

## Step 3: Configure Ownership

```bash
sudo chown root:adminuser /home/admins
```

This assigns root as the user owner and adminuser as
the group owner.

## Step 4: Configure Permissions and SGID

```bash
sudo chmod 2770 /home/admins
```

| Value | Description |
|-------|-------------|
| 2 | Enable SGID |
| 7 | Owner: read, write, execute |
| 7 | Group: read, write, execute |
| 0 | Others: no permissions |

SGID ensures that newly created files and directories
inherit the group ownership of the parent directory.

## Step 5: Verify Permissions

```bash
ls -ld /home/admins
```

Expected output:

```text
drwxrws---. 2 root adminuser 4096 /home/admins
```

Additional verification:

```bash
stat -c '%A %a %U %G %n' /home/admins
```

Expected output:

```text
drwxrws--- 2770 root adminuser /home/admins
```

## Step 6: Test Group Inheritance

Assuming natasha is a member of adminuser:

```bash
id natasha
sudo -u natasha touch /home/admins/test.txt
ls -l /home/admins/test.txt
```

The newly created file should belong to the adminuser group.

## Step 7: Test Unauthorized Access

Assuming sarah is not a member of adminuser:

```bash
sudo -u sarah ls /home/admins
```

Expected output:

```text
Permission denied
```

## Why This Configuration Is Important

Collaborative directories allow authorized team members
to share resources while preventing unauthorized access.

SGID simplifies group ownership management and supports
consistent access control in multi-user Linux environments.

SGID controls group inheritance, but group write permissions
on new files depend on the umask or default ACL configuration.

## Interview Questions and Answers

### 1. What is SGID?

SGID stands for Set Group ID. On a directory, it makes
newly created files inherit the directory's group ownership.

### 2. What does chmod 2770 mean?

It enables SGID, grants full permissions to the owner
and group, and denies permissions to others.

### 3. What is the numeric value of SGID?

2000.

### 4. How do you remove SGID?

```bash
chmod g-s /home/admins
```

### 5. Does SGID survive a system reboot?

Yes. SGID is stored in filesystem permission metadata.

### 6. Does SGID automatically grant group write access?

No. Group write access depends on file creation permissions,
umask, or default ACLs.

## Skills Practiced

- Linux system administration
- User and group management
- Linux filesystem permissions
- SGID special permissions
- Group ownership inheritance
- Identity and Access Management (IAM)
- Least-privilege access control
- Permission troubleshooting

## Resume Bullet Point

- Configured secure collaborative directories on RHEL Linux
  using SGID, group ownership, and permission mode 2770,
  validating automatic group inheritance and least-privilege
  access controls.

## Expected Result

The /home/admins directory is accessible to authorized
adminuser group members, denies unauthorized users,
and automatically assigns adminuser group ownership
to newly created files and directories.

## Author

Farhan Muntasir

RHCSA Hands-on Lab Series
