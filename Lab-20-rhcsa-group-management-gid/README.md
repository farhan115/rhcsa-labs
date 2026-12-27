# RHCSA Lab 20 - Linux Group Management and Custom GID

## Overview

This hands-on RHCSA lab demonstrates Linux group
administration, custom Group ID configuration,
identity management, and group database verification
on Red Hat Enterprise Linux.

## Lab Requirements

- Group Name: admin
- Group ID: 600
- Operating System: RHEL
- Configuration File: /etc/group

## Objectives

- Understand Linux group management.
- Check existing group names and GIDs.
- Create a group with a custom GID.
- Verify group configuration.
- Understand group-based access control.

## Check Existing Groups

```bash
getent group admin
getent group 600
```

## Create the Admin Group

If the group name and GID are available:

```bash
sudo groupadd -g 600 admin
```

## Command Explanation

- groupadd: Creates a Linux group.
- -g: Specifies a custom Group ID.
- 600: Required Group ID.
- admin: Name of the group.

## Verification

```bash
getent group admin
getent group 600
grep '^admin:' /etc/group
```

Expected output for a newly created group:

```text
admin:x:600:
```

## Modify an Existing Group

If the lab group already exists with a different GID
and GID 600 is available:

```bash
sudo groupmod -g 600 admin
```

Changing a GID may require correcting existing
file ownership.

## Optional Group Membership

If the users already exist:

```bash
sudo usermod -aG admin harry
sudo usermod -aG admin natasha
id harry
id natasha
getent group admin
```

## Expected Results

- Admin group exists.
- Group ID is configured as 600.
- Local group database contains the correct entry.
- Group configuration persists after reboot.

## Skills Practiced

- Linux system administration
- Linux group management
- Custom GID configuration
- Identity and Access Management
- Group-based access control
- User lifecycle administration
- Linux security administration
- RHCSA EX200 preparation

## Author

Farhan Muntasir
