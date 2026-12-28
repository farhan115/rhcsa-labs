# RHCSA Lab 106 – User Creation with Custom UID

## Overview

This lab demonstrates Linux user account management by creating
a local user with a specific User ID (UID), configuring a password,
and verifying account information and authentication.

## Lab Environment

- Operating System: RHEL 9/10
- Topic: User and Group Management
- Difficulty: Beginner
- Estimated Time: 5–10 minutes

## Lab Requirements

- Create a user named alex.
- Assign UID 3400.
- Set the password to redhat.
- Verify the user account and authentication.

## Step 1: Check User and UID Availability

```bash
getent passwd alex
getent passwd 3400
```

These commands verify that the username and UID are not
already assigned to another account.

## Step 2: Create the User

```bash
sudo useradd -u 3400 alex
```

### Command Explanation

- sudo: Executes the command with administrative privileges.
- useradd: Creates a new Linux user account.
- -u: Specifies a custom user ID.
- 3400: The required UID.
- alex: The username.

## Step 3: Configure the Password

```bash
sudo passwd alex
```

Enter redhat twice when prompted.

Note: This weak password is used only for lab practice.

## Step 4: Verify User Information

```bash
id alex
getent passwd alex
```

Example output:

```text
uid=3400(alex) gid=3400(alex) groups=3400(alex)
```

The GID may vary depending on system configuration.

## Step 5: Test User Authentication

From a non-root account, execute:

```bash
su - alex
whoami
id
pwd
```

Expected username and home directory:

```text
alex
/home/alex
```

Exit the user session:

```bash
exit
```

## Commands Used

| Command | Purpose |
|---|---|
| useradd -u | Create a user with a specific UID |
| passwd | Configure a user password |
| id | Display user and group information |
| getent passwd | Retrieve user account information |
| su - | Switch to another user's login environment |
| whoami | Display the current username |
| pwd | Display the current working directory |

## Interview Questions and Answers

### Q1. What is a UID?

A UID is a unique numerical identifier used by Linux
to identify a user account.

### Q2. What is the UID of root?

The root user has UID 0.

### Q3. Where is local user information stored?

In /etc/passwd.

### Q4. Where are user password hashes stored?

In /etc/shadow.

### Q5. What is the difference between UID and GID?

UID identifies a user, while GID identifies a group.

### Q6. How do you modify an existing user's UID?

```bash
sudo usermod -u 3500 alex
```

File ownership outside the user's home directory may
also need to be updated.

## Skills Practiced

- Linux system administration
- Identity and Access Management (IAM)
- User account provisioning
- Custom UID assignment
- Password management
- Authentication testing
- User identity verification

## Resume Bullet

- Practiced Linux identity and access management by provisioning
  a local user with a custom UID, configuring authentication,
  and verifying account information using six Linux utilities.

## Conclusion

This lab demonstrates fundamental Linux user administration,
custom identity assignment, password configuration, and
authentication verification relevant to RHCSA preparation
and Linux IAM administration.
