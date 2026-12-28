# RHCSA Lab 98 - User and Group Management

## Lab Overview

This lab demonstrates Linux identity and access
management through user account creation, secondary
group assignments, password configuration, and
interactive shell restrictions.

The objective is to configure three users with
different access requirements on RHEL Linux.

## Lab Objectives

- Create a Linux security group.
- Create three local user accounts.
- Configure secondary group memberships.
- Restrict interactive shell access.
- Configure user passwords.
- Verify user identities and group memberships.
- Understand Linux access control.

## Environment

- Operating System: RHEL 9/10
- Category: User and Group Administration
- Users: natasha, harry, sarah
- Group: adminuser
- Restricted Shell: /sbin/nologin
- Estimated Time: 10-15 minutes

## Lab Requirements

| User | Secondary Group | Login Shell | Password |
|------|-----------------|-------------|----------|
| natasha | adminuser | /bin/bash | redhat |
| harry | adminuser | /bin/bash | redhat |
| sarah | Not adminuser | /sbin/nologin | redhat |

The password is used only for this practice lab.

## Step 1: Check Existing Users and Groups

```bash
getent group adminuser
getent passwd natasha
getent passwd harry
getent passwd sarah
```

These commands check whether the required accounts
and group already exist.

If they exist, modify the existing accounts rather
than attempting to create duplicate accounts.

## Step 2: Create the Group

```bash
sudo groupadd adminuser
```

### Command Explanation

- sudo: Executes with administrative privileges.
- groupadd: Creates a new Linux group.
- adminuser: Name of the new group.

Verify:

```bash
getent group adminuser
```

Example output:

```text
adminuser:x:1005:
```

The GID may differ depending on the system.

## Step 3: Create User Natasha

```bash
sudo useradd -G adminuser natasha
```

### Command Explanation

- useradd: Creates a new user account.
- -G: Specifies supplementary group membership.
- adminuser: Supplementary group.
- natasha: Username.

Verify:

```bash
id natasha
```

Example output:

```text
uid=1006(natasha) gid=1006(natasha)
groups=1006(natasha),1005(adminuser)
```

Natasha has her own primary group and belongs
to adminuser as a secondary group.

## Step 4: Create User Harry

```bash
sudo useradd -G adminuser harry
```

Verify:

```bash
id harry
```

Example output:

```text
uid=1007(harry) gid=1007(harry)
groups=1007(harry),1005(adminuser)
```

Harry also belongs to adminuser as a
secondary group.

## Step 5: Create User Sarah

```bash
sudo useradd -s /sbin/nologin sarah
```

### Command Explanation

- useradd: Creates a user account.
- -s: Specifies the user's login shell.
- /sbin/nologin: Denies interactive shell access.
- sarah: Username.

Verify:

```bash
getent passwd sarah
```

Example output:

```text
sarah:x:1008:1008::/home/sarah:/sbin/nologin
```

Check group membership:

```bash
id sarah
```

Example output:

```text
uid=1008(sarah) gid=1008(sarah)
groups=1008(sarah)
```

Sarah must not belong to adminuser.

## Step 6: Configure User Passwords

```bash
sudo passwd natasha
sudo passwd harry
sudo passwd sarah
```

Enter the following password for each account:

```text
redhat
```

Root may receive a warning because the password
does not meet normal password complexity standards.

This password is intended only for the lab.

### Alternative Method

```bash
printf 'natasha:redhat\nharry:redhat\nsarah:redhat\n' \
| sudo chpasswd
```

The chpasswd command accepts username and password
pairs through standard input.

Avoid putting real production passwords directly
into commands or shell history.

## Step 7: Verify Group Membership

```bash
getent group adminuser
```

Expected example:

```text
adminuser:x:1005:natasha,harry
```

Verify individual users:

```bash
id natasha
id harry
id sarah
```

The expected result is:

- Natasha belongs to adminuser.
- Harry belongs to adminuser.
- Sarah does not belong to adminuser.

## Step 8: Verify Password Status

```bash
sudo passwd -S natasha
sudo passwd -S harry
sudo passwd -S sarah
```

These commands display password status information
without exposing the actual passwords.

A status of PS on RHEL indicates that a usable
password is configured.

## Step 9: Test Interactive Shell Access

Test Natasha:

```bash
sudo su - natasha
whoami
id
exit
```

Expected output:

```text
natasha
```

Test Harry:

```bash
sudo su - harry
whoami
id
exit
```

Expected output:

```text
harry
```

Test Sarah:

```bash
sudo su - sarah
```

Expected output:

```text
This account is currently not available.
```

This confirms that Sarah's configured login shell
does not provide interactive shell access.

Note: nologin is not equivalent to completely
disabling an account or every authentication method.

## Step 10: Verify Account Configuration Files

### User Account Database

```bash
grep -E '^(natasha|harry|sarah):' /etc/passwd
```

The /etc/passwd file stores account information,
including usernames, UIDs, GIDs, home directories,
and login shells.

### Group Database

```bash
grep '^adminuser:' /etc/group
```

The /etc/group file stores local group information
and supplementary group memberships.

### Password Database

The /etc/shadow file stores password hashes
and password aging information.

Use passwd -S to verify password status instead
of exposing password hashes.

## Understanding /etc/passwd

Example:

```text
sarah:x:1008:1008::/home/sarah:/sbin/nologin
```

| Field | Meaning |
|-------|---------|
| sarah | Username |
| x | Password hash stored in /etc/shadow |
| 1008 | User ID |
| 1008 | Primary group ID |
| Empty | User description |
| /home/sarah | Home directory |
| /sbin/nologin | Login shell |

UID and GID values may vary.

## Primary vs Secondary Groups

| Primary Group | Secondary Group |
|---------------|-----------------|
| Default group of a user | Additional group membership |
| One primary group | Multiple secondary groups |
| Configured with -g | Configured with -G |
| Used for default file ownership | Provides additional access |

Example primary group assignment:

```bash
sudo useradd -g adminuser exampleuser
```

Example secondary group assignment:

```bash
sudo useradd -G adminuser exampleuser
```

This lab requires secondary group membership.

## Modifying Existing Users

If Natasha already exists:

```bash
sudo usermod -aG adminuser natasha
```

If Harry already exists:

```bash
sudo usermod -aG adminuser harry
```

If Sarah already exists:

```bash
sudo usermod -s /sbin/nologin sarah
```

If Sarah belongs to adminuser as a secondary group:

```bash
sudo gpasswd -d sarah adminuser
```

If adminuser is Sarah's primary group, change her
primary group to an appropriate existing group.

Always verify the final configuration using id.

## Understanding usermod -aG

| Option | Purpose |
|--------|---------|
| usermod | Modifies an existing user |
| -a | Appends supplementary group membership |
| -G | Specifies supplementary groups |

Using usermod -G without -a can remove existing
supplementary group memberships.

## Important Linux Account Files

| File | Purpose |
|------|---------|
| /etc/passwd | User account information |
| /etc/shadow | Password hashes and aging |
| /etc/group | Group information |
| /etc/gshadow | Protected group information |
| /etc/login.defs | Account creation defaults |
| /etc/default/useradd | Default useradd settings |
| /etc/skel | Default home directory contents |
| /etc/shells | List of recognized login shells |

## Troubleshooting

### Problem 1: Group Already Exists

```bash
getent group adminuser
```

Use the existing group if it satisfies the
lab requirements.

### Problem 2: User Already Exists

```bash
getent passwd natasha
```

Modify the existing user:

```bash
sudo usermod -aG adminuser natasha
```

### Problem 3: Group Membership Not Updated

```bash
id natasha
getent group adminuser
```

An existing login session may need to log out
and log back in to receive updated group membership.

### Problem 4: Sarah Can Access an Interactive Shell

Check the configured shell:

```bash
getent passwd sarah
```

Correct the configuration:

```bash
sudo usermod -s /sbin/nologin sarah
```

Test:

```bash
sudo su - sarah
```

### Problem 5: Sarah Is Incorrectly in adminuser

```bash
id sarah
sudo gpasswd -d sarah adminuser
id sarah
```

This removes supplementary membership only.

## RHCSA Exam Quick Answer

```bash
sudo groupadd adminuser

sudo useradd -G adminuser natasha
sudo useradd -G adminuser harry
sudo useradd -s /sbin/nologin sarah

sudo passwd natasha
sudo passwd harry
sudo passwd sarah

id natasha
id harry
id sarah

getent group adminuser
getent passwd sarah
```

Set the password for each user to redhat.

## Interview Questions and Answers

### Q1. How do you create a Linux group?

```bash
sudo groupadd adminuser
```

### Q2. How do you create a Linux user?

```bash
sudo useradd natasha
```

### Q3. How do you assign a secondary group during
user creation?

```bash
sudo useradd -G adminuser natasha
```

### Q4. What is the difference between -g and -G?

-g specifies the primary group.

-G specifies supplementary groups.

### Q5. How do you add an existing user to a group?

```bash
sudo usermod -aG adminuser natasha
```

### Q6. How do you prevent interactive shell access?

```bash
sudo usermod -s /sbin/nologin sarah
```

### Q7. What is the purpose of /sbin/nologin?

It prevents normal interactive login shell access
while allowing the user account to exist.

### Q8. What is the difference between nologin
and locking a password?

nologin prevents normal interactive shell access.

Locking a password prevents password-based
authentication but may not prevent authentication
using other mechanisms.

### Q9. Where is Linux user account information stored?

```text
/etc/passwd
```

### Q10. Where are Linux password hashes stored?

```text
/etc/shadow
```

### Q11. How do you verify group membership?

```bash
id natasha
groups natasha
```

### Q12. How do you remove a supplementary group
membership?

```bash
sudo gpasswd -d sarah adminuser
```

### Q13. Why should you use usermod -aG instead
of usermod -G?

The -a option preserves existing supplementary
group memberships while adding a new group.

### Q14. What is a UID?

A User ID is a numeric identifier used by Linux
to identify a user account.

### Q15. What is a GID?

A Group ID is a numeric identifier used by Linux
to identify a group.

### Q16. Does a group named adminuser automatically
provide administrative privileges?

No. Administrative privileges must be configured
separately through mechanisms such as sudoers.

### Q17. Can a non-interactive account own files?

Yes. A user with /sbin/nologin can still own
files and directories.

### Q18. How do you verify password status?

```bash
sudo passwd -S sarah
```

## Security Concepts

- Identity and Access Management (IAM)
- Least Privilege
- Role-Based Access Control concepts
- User Account Provisioning
- Group-Based Authorization
- Restricted Shell Access
- Password Management
- Separation of Duties
- Account Verification

## Skills Demonstrated

- Linux user administration
- Linux group administration
- Secondary group management
- Password configuration
- Interactive shell restrictions
- Account provisioning
- UID and GID management
- Linux identity verification
- Access control troubleshooting
- Security administration

## Lab Completion Checklist

- [ ] Created adminuser group.
- [ ] Created natasha account.
- [ ] Created harry account.
- [ ] Created sarah account.
- [ ] Assigned natasha to adminuser.
- [ ] Assigned harry to adminuser.
- [ ] Verified sarah is not in adminuser.
- [ ] Configured sarah with /sbin/nologin.
- [ ] Configured all three passwords.
- [ ] Verified user account information.
- [ ] Verified group memberships.
- [ ] Tested interactive shell restrictions.

## Resume Bullet Points

- Provisioned 3 Linux user accounts and 1 security
  group on RHEL, implementing supplementary group
  assignments, password configuration, and
  non-interactive shell restrictions.

- Validated Linux identity and access controls
  through 12 configuration and verification tasks,
  including UID/GID inspection, group-based
  authorization, and restricted account testing.

## Conclusion

This lab demonstrates fundamental Linux identity
and access management skills through account
provisioning, group-based authorization, password
management, and interactive shell restrictions.

These skills are applicable to Linux system
administration, cybersecurity, IAM engineering,
DevOps, and enterprise infrastructure management.

## Author

Farhan Muntasir
