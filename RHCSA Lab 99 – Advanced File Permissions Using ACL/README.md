# RHCSA Lab 99 - Advanced File Permissions Using ACL

## Lab Overview

This lab demonstrates how to configure advanced
Linux file permissions using Access Control Lists
(ACLs), standard UNIX permissions, and file ownership.

The objective is to assign different permissions
to individual users while maintaining root ownership
and restricting unauthorized access.

## Lab Objectives

- Copy a system configuration file.
- Configure file ownership.
- Configure standard Linux permissions.
- Assign user-specific ACL permissions.
- Deny access to a specific user.
- Remove executable permissions.
- Verify effective access permissions.
- Understand the ACL mask.
- Implement the principle of least privilege.

## Environment

- Operating System: RHEL 9/10
- Category: Linux Security and Access Control
- Source File: /etc/fstab
- Destination File: /var/tmp/fstab
- Users: natasha, harry
- File Owner: root
- File Group: root
- Estimated Time: 10-15 minutes

## Lab Requirements

| User | Read | Write | Execute |
|------|------|-------|---------|
| root | Yes | Yes | No |
| natasha | Yes | Yes | No |
| harry | No | No | No |
| Other users | Yes | No | No |

## What is an ACL?

An Access Control List (ACL) provides additional
file and directory permissions beyond traditional
Linux owner, group, and other permissions.

ACLs allow administrators to assign specific
permissions to individual users and groups without
changing the original file ownership.

## Step 1: Verify Required Users

```bash
id natasha
id harry
```

These commands verify that the required users exist.

If the users do not exist, create them:

```bash
sudo useradd natasha
sudo useradd harry
```

Users created in Lab 98 can be reused.

## Step 2: Verify ACL Utilities

```bash
rpm -q acl
```

If the package is not installed:

```bash
sudo dnf install -y acl
```

The acl package provides:

- setfacl
- getfacl

## Step 3: Copy the File

```bash
sudo cp /etc/fstab /var/tmp/fstab
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| sudo | Executes with administrative privileges |
| cp | Copies a file |
| /etc/fstab | Source configuration file |
| /var/tmp/fstab | Destination file |

The original /etc/fstab file remains unchanged.

Verify:

```bash
ls -l /var/tmp/fstab
```

## Step 4: Configure File Ownership

```bash
sudo chown root:root /var/tmp/fstab
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| chown | Changes file ownership |
| root | Sets the user owner |
| :root | Sets the group owner |
| /var/tmp/fstab | Target file |

Verify:

```bash
stat -c '%U %G %n' /var/tmp/fstab
```

Expected output:

```text
root root /var/tmp/fstab
```

## Step 5: Remove Existing Extended ACLs

```bash
sudo setfacl -b /var/tmp/fstab
```

The -b option removes existing extended ACL entries.

This ensures that unexpected permissions from
previous configurations do not affect the lab.

## Step 6: Configure Standard File Permissions

```bash
sudo chmod 644 /var/tmp/fstab
```

### Permission Breakdown

| Category | Numeric | Permission |
|----------|---------|------------|
| Owner | 6 | rw- |
| Group | 4 | r-- |
| Others | 4 | r-- |

### Linux Permission Values

| Permission | Numeric Value |
|------------|---------------|
| Read | 4 |
| Write | 2 |
| Execute | 1 |
| No permission | 0 |

6 = 4 + 2 = Read and Write

4 = Read Only

The file is not executable by any user through
its configured permission bits.

Verify:

```bash
ls -l /var/tmp/fstab
```

Expected output:

```text
-rw-r--r--. 1 root root ... /var/tmp/fstab
```

## Step 7: Grant Natasha Read and Write Access

```bash
sudo setfacl -m u:natasha:rw- /var/tmp/fstab
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| setfacl | Configures access control lists |
| -m | Modifies an ACL entry |
| u | Specifies a user |
| natasha | Target username |
| rw- | Read and write without execute |
| /var/tmp/fstab | Target file |

Natasha can now read and modify the file without
being its owner or belonging to the root group.

## Step 8: Deny Harry All Access

```bash
sudo setfacl -m u:harry:--- /var/tmp/fstab
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| setfacl | Configures ACL permissions |
| -m | Modifies an ACL entry |
| u:harry | Specifies the user Harry |
| --- | Denies read, write, and execute |
| /var/tmp/fstab | Target file |

Harry cannot read, modify, or execute the file
through his ordinary user permissions.

His named ACL entry takes precedence over the
permissions assigned to other users.

## Step 9: Verify the ACL Configuration

```bash
getfacl /var/tmp/fstab
```

Expected output:

```text
# file: var/tmp/fstab
# owner: root
# group: root
user::rw-
user:harry:---
user:natasha:rw-
group::r--
mask::rw-
other::r--
```

### ACL Output Explanation

| ACL Entry | Meaning |
|-----------|---------|
| user::rw- | Owner has read and write access |
| user:harry:--- | Harry has no access |
| user:natasha:rw- | Natasha has read and write |
| group::r-- | Owning group has read access |
| mask::rw- | Maximum group-class ACL permissions |
| other::r-- | Other users have read access |

## Step 10: Verify Standard Permissions

```bash
ls -l /var/tmp/fstab
```

Expected output:

```text
-rw-rw-r--+ 1 root root ... /var/tmp/fstab
```

The plus sign indicates the presence of extended ACLs.

The group permission bits displayed by ls represent
the ACL mask when an extended access ACL exists.

Although ls displays rw- in the group position,
the owning root group's actual ACL entry remains r--.

Use getfacl to inspect the complete permissions.

## Step 11: Test Natasha's Permissions

Test read access:

```bash
sudo -u natasha cat /var/tmp/fstab
```

Expected result:

The file contents are displayed successfully.

Test write access:

```bash
sudo -u natasha test -w /var/tmp/fstab \
&& echo "Write access granted"
```

Expected output:

```text
Write access granted
```

Test execute permission:

```bash
sudo -u natasha test -x /var/tmp/fstab \
|| echo "Execute access denied"
```

Expected output:

```text
Execute access denied
```

## Step 12: Test Harry's Permissions

Test read access:

```bash
sudo -u harry cat /var/tmp/fstab
```

Expected output:

```text
cat: /var/tmp/fstab: Permission denied
```

Test write access:

```bash
sudo -u harry test -w /var/tmp/fstab \
|| echo "Write access denied"
```

Expected output:

```text
Write access denied
```

Test execute permission:

```bash
sudo -u harry test -x /var/tmp/fstab \
|| echo "Execute access denied"
```

Expected output:

```text
Execute access denied
```

## Step 13: Test Other Users

Create a temporary test user if needed:

```bash
sudo useradd acltest
```

Test read permission:

```bash
sudo -u acltest cat /var/tmp/fstab
```

Expected result:

The file contents are displayed successfully.

Test write permission:

```bash
sudo -u acltest test -w /var/tmp/fstab \
|| echo "Write access denied"
```

Test execute permission:

```bash
sudo -u acltest test -x /var/tmp/fstab \
|| echo "Execute access denied"
```

The test user should have read-only access.

Remove the temporary account after testing if it
was created exclusively for this lab:

```bash
sudo userdel -r acltest
```

## Understanding the ACL Mask

The ACL mask determines the maximum effective
permissions available to:

- Named users
- Named groups
- The owning group

The ACL mask does not restrict:

- The file owner
- Other users

Example:

```text
user:natasha:rw-
mask::r--
```

Although Natasha has rw- configured, her effective
permission is read-only because the mask allows
only read access.

Restore the required mask:

```bash
sudo setfacl -m m::rw- /var/tmp/fstab
```

Verify:

```bash
getfacl /var/tmp/fstab
```

## ACL Permission Evaluation

Linux evaluates ordinary file access permissions
in the following general order:

1. File owner.
2. Matching named user ACL.
3. Matching group ACL entries.
4. Other users.

The ACL mask limits applicable named-user and
group permissions.

Harry matches a named user ACL with no permissions.
Therefore, he cannot fall back to the other-users
read permission.

Privileged processes may bypass discretionary
access controls through Linux capabilities.

## Important ACL Commands

| Command | Purpose |
|---------|---------|
| getfacl file | Displays ACL permissions |
| setfacl -m u:user:rw file | Grants user read/write |
| setfacl -m u:user:--- file | Denies user access |
| setfacl -m g:group:rw file | Assigns group ACL |
| setfacl -m m::rw file | Configures ACL mask |
| setfacl -x u:user file | Removes named user ACL |
| setfacl -b file | Removes extended ACLs |
| setfacl -R | Applies ACL operations recursively |
| setfacl -d | Configures default directory ACLs |

## Troubleshooting

### Problem 1: User Does Not Exist

```bash
id natasha
getent passwd natasha
```

Create the user if required.

### Problem 2: setfacl Command Not Found

```bash
sudo dnf install -y acl
```

### Problem 3: Natasha Cannot Write

```bash
getfacl /var/tmp/fstab
```

Check the named user entry and ACL mask.

Restore the required permissions:

```bash
sudo setfacl -m u:natasha:rw-,m::rw- /var/tmp/fstab
```

### Problem 4: Harry Can Still Read the File

Check whether the named ACL entry exists:

```bash
getfacl /var/tmp/fstab
```

Restore the denied permissions:

```bash
sudo setfacl -m u:harry:--- /var/tmp/fstab
```

Test using Harry's identity instead of root:

```bash
sudo -u harry cat /var/tmp/fstab
```

### Problem 5: Unexpected Effective Permissions

Check:

```bash
getfacl /var/tmp/fstab
ls -l /var/tmp/fstab
namei -l /var/tmp/fstab
```

Verify the ACL mask and parent directory permissions.

If discretionary permissions are correct, investigate
SELinux restrictions:

```bash
ls -Z /var/tmp/fstab
getenforce
```

Do not disable SELinux as a general troubleshooting
solution.

## RHCSA Exam Quick Answer

```bash
sudo cp /etc/fstab /var/tmp/fstab
sudo chown root:root /var/tmp/fstab
sudo setfacl -b /var/tmp/fstab
sudo chmod 644 /var/tmp/fstab
sudo setfacl -m u:natasha:rw- /var/tmp/fstab
sudo setfacl -m u:harry:--- /var/tmp/fstab
getfacl /var/tmp/fstab
ls -l /var/tmp/fstab
```

## Interview Questions and Answers

### Q1. What is an ACL in Linux?

An Access Control List provides granular file
and directory permissions for individual users
and groups.

### Q2. What is the difference between chmod and setfacl?

chmod configures standard owner, group, and other
permissions.

setfacl configures extended user-specific and
group-specific permissions.

### Q3. How do you display ACL permissions?

```bash
getfacl filename
```

### Q4. How do you grant a user read and write access?

```bash
setfacl -m u:natasha:rw- filename
```

### Q5. How do you deny all permissions to a user?

```bash
setfacl -m u:harry:--- filename
```

### Q6. What is the ACL mask?

The ACL mask limits the effective permissions of
named users, named groups, and the owning group.

### Q7. What does the plus sign in ls -l mean?

It indicates that additional access control
information, such as an extended ACL, exists.

### Q8. How do you remove a specific ACL entry?

```bash
setfacl -x u:harry filename
```

Removing Harry's ACL entry allows normal group
or other permission evaluation to apply again.

### Q9. How do you remove all extended ACL entries?

```bash
setfacl -b filename
```

### Q10. Can a named user have permissions without
being the file owner?

Yes. ACLs allow individual users to receive
permissions without changing file ownership.

### Q11. What does chmod 644 mean?

The owner has read and write access.

The group and other users have read-only access.

No execute permission is assigned.

### Q12. What is a default ACL?

A default ACL is configured on a directory and
provides inherited ACL permissions for newly
created files and subdirectories.

### Q13. Why can Harry not read the file even though
other users have read access?

Harry has a matching named user ACL with no
permissions. Linux uses that entry instead of
falling back to the other-users permissions.

### Q14. Do ACL permissions survive a reboot?

Yes. ACLs are stored as filesystem metadata on
supported filesystems.

### Q15. How do ACLs relate to IAM?

ACLs implement authorization by determining
which identities can access specific resources
and what operations they can perform.

They support granular access control and the
principle of least privilege.

## Skills Demonstrated

- Linux system administration
- Identity and Access Management
- Access Control Lists
- File ownership management
- Linux discretionary access control
- User-specific authorization
- Least privilege implementation
- ACL mask management
- Linux security troubleshooting
- Permission verification
- Access control testing
- RHEL security administration

## Lab Completion Checklist

- [ ] Verified required users.
- [ ] Verified ACL utilities.
- [ ] Copied the configuration file.
- [ ] Configured root ownership.
- [ ] Removed existing extended ACLs.
- [ ] Configured standard permissions.
- [ ] Granted Natasha read and write access.
- [ ] Denied Harry all access.
- [ ] Verified ACL mask.
- [ ] Tested Natasha's permissions.
- [ ] Tested Harry's permissions.
- [ ] Verified read-only access for other users.
- [ ] Verified no execute permissions.

## Resume Bullet Point

- Implemented granular Linux identity and access
  controls using POSIX ACLs, configuring 5 access
  categories and validating read, write, and execute
  permissions through 13 administration and
  verification stages on RHEL Linux.

## Conclusion

This lab demonstrates practical Linux security
administration through standard file permissions,
extended ACLs, user-specific authorization, and
effective access verification.

These skills are applicable to Linux administration,
cybersecurity, IAM, DevOps, and enterprise
infrastructure management.

## Author

Farhan Muntasir
