# RHCSA Lab 89 – Advanced ACL and File Permissions

## Lab Overview

This lab demonstrates advanced Linux file permissions using Access Control Lists (ACLs), user management, UID assignment, file ownership, and granular access control on RHEL 9/10.

## Lab Objectives

- Copy `/etc/fstab` to `/var/tmp/fstab`.
- Configure root as the user and group owner.
- Assign Mary read and write permissions.
- Assign Alice read and execute permissions.
- Create Bob with UID 1000.
- Assign Bob read and write permissions.
- Allow all other users to read the file.
- Verify effective ACL permissions.

## Step 1: Install ACL Utilities

```bash
sudo dnf install -y acl
```

The ACL package provides `setfacl` and `getfacl` utilities.

## Step 2: Verify Users

```bash
id mary
id alice
getent passwd 1000
```

If Mary and Alice do not exist:

```bash
sudo useradd mary
sudo useradd alice
```

Create Bob if UID 1000 is available:

```bash
sudo useradd -u 1000 bob
id bob
```

Do not create Bob with a duplicate UID if UID 1000 is already assigned.

## Step 3: Copy the File

```bash
sudo cp /etc/fstab /var/tmp/fstab
```

This creates a separate copy without modifying the original system configuration.

## Step 4: Configure Ownership

```bash
sudo chown root:root /var/tmp/fstab
```

Assigns root as both the user owner and group owner.

## Step 5: Configure Standard Permissions

```bash
sudo chmod 644 /var/tmp/fstab
```

- Owner: Read and write.
- Group: Read only.
- Others: Read only.

## Step 6: Configure ACL Permissions

```bash
sudo setfacl -m u:mary:rw- /var/tmp/fstab
sudo setfacl -m u:alice:r-x /var/tmp/fstab
sudo setfacl -m u:bob:rw- /var/tmp/fstab
```

The `-m` option modifies ACL entries, while `u` specifies an individual user.

## Step 7: Verify Permissions

```bash
getfacl /var/tmp/fstab
ls -l /var/tmp/fstab
id bob
```

### Expected ACL Output

```text
# file: var/tmp/fstab
# owner: root
# group: root
user::rw-
user:mary:rw-
user:alice:r-x
user:bob:rw-
group::r--
mask::rwx
other::r--
```

## Permission Summary

| Identity | Read | Write | Execute |
|----------|------|-------|---------|
| Root owner | Yes | Yes | No |
| Mary | Yes | Yes | No |
| Alice | Yes | No | Yes |
| Bob | Yes | Yes | No |
| Root group | Yes | No | No |
| Others | Yes | No | No |

## Step 8: Test Effective Permissions

```bash
sudo -u mary test -w /var/tmp/fstab && echo "Write allowed"

sudo -u alice test -x /var/tmp/fstab && echo "Execute allowed"

sudo -u alice test ! -w /var/tmp/fstab && echo "Write denied"

sudo -u bob test -w /var/tmp/fstab && echo "Write allowed"

sudo -u nobody test -r /var/tmp/fstab && echo "Read allowed"
```

## Important Commands

| Command | Description |
|---------|-------------|
| useradd | Creates a user |
| useradd -u | Assigns a specific UID |
| chown | Changes ownership |
| chmod | Changes standard permissions |
| setfacl -m | Modifies ACL entries |
| setfacl -x | Removes a specific ACL entry |
| setfacl -b | Removes extended ACL entries |
| getfacl | Displays ACL permissions |

## Interview Questions and Answers

### 1. What is ACL in Linux?

ACL provides granular permissions for individual users and groups beyond traditional Linux permissions.

### 2. What is the difference between chmod and setfacl?

chmod manages standard permissions, while setfacl manages extended access permissions for specific identities.

### 3. What is an ACL mask?

The ACL mask determines the maximum effective permissions for named users, named groups, and the owning group.

### 4. How do you identify a file with ACL permissions?

Run `ls -l`. A plus sign (+) at the end of the permission string indicates extended ACL permissions.

### 5. Are ACL permissions persistent after reboot?

Yes. ACL permissions are stored in filesystem metadata.

### 6. How does ACL relate to IAM?

ACL supports granular authorization, identity-based access control, and the principle of least privilege.

## Skills Demonstrated

- Linux System Administration
- POSIX Access Control Lists
- Identity and Access Management (IAM)
- User and UID Management
- File Ownership and Permissions
- Least Privilege
- Access Verification
- Linux Security
- RHCSA EX200 Preparation

## Resume Bullet Point

- Configured granular Linux access controls for 3 named users using POSIX ACLs, implemented UID-based identity management, and validated effective permissions using Linux security utilities.

## Conclusion

This lab demonstrates how Linux ACLs provide flexible and granular authorization while maintaining standard file ownership and permissions.

## Author

Farhan Muntasir

GitHub: https://github.com/farhan115
