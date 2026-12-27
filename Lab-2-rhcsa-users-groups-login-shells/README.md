# RHCSA Lab 02 - Local Users, Groups and Login Shells

## Overview

This hands-on RHCSA lab demonstrates Linux user
and group administration, supplementary group
membership, and non-interactive login shells.

## Objectives

- Create 3 local Linux user accounts.
- Create an administrative group.
- Assign 2 users to a supplementary group.
- Configure 1 non-interactive user account.
- Verify user and group configurations.

## Implementation

```bash
sudo groupadd admin
sudo useradd -G admin harry
sudo useradd -G admin natasha
sudo useradd -s /sbin/nologin tom
```

## Verification

```bash
id harry
id natasha
getent group admin
getent passwd tom
sudo su - tom
```

## Skills Practiced

- Linux user administration
- Group management
- Supplementary group membership
- Login shell restrictions
- Identity and access management
- Linux account security
- RHCSA EX200 preparation

## Author

Farhan Muntasir
