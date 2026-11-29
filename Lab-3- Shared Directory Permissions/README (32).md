# RHCSA Question 3 — Shared Directory Permissions

## Practice question

Create `/home/admins` with `admin` as its owning group. Members of `admin` must be able to list, enter, and write to the directory. Other regular users must have no access. New files created inside the directory must inherit the `admin` group.

## Solution and command explanations

```bash
getent group admin || sudo groupadd admin
sudo mkdir -p /home/admins
sudo chgrp admin /home/admins
sudo chmod 2770 /home/admins
```

| Command | Why it is used |
|---|---|
| `getent group admin` | Looks up the group. If the lookup fails, the shell operator `\|\|` runs `sudo groupadd admin` to create it. The group must exist before you can assign it. |
| `sudo mkdir -p /home/admins` | Creates the directory with elevated privileges. The `-p` option also allows the command to succeed if the directory already exists. |
| `sudo chgrp admin /home/admins` | Assigns `admin` as the directory’s owning group. |
| `sudo chmod 2770 /home/admins` | Sets permissions for the owner, group, and others, and enables setgid for group inheritance. |

| Digit in `2770` | Meaning |
|---|---|
| `2` | Enables **setgid**. New files and subdirectories inherit the directory’s owning group. |
| First `7` | Gives the owner read, write, and execute permissions. |
| Second `7` | Gives group members the same permissions. Read lists entry names, execute lets members traverse the directory, and write together with execute lets them create, rename, and remove entries. |
| `0` | Gives others no permissions. |

Each `7` is the sum of read (`4`), write (`2`), and execute (`1`).

## Verify the configuration

```bash
stat -c '%A %a %G %n' /home/admins
```

Expected output:

```text
drwxrws--- 2770 admin /home/admins
```

| Part | What it displays |
|---|---|
| `stat` | Reads file or directory metadata. |
| `-c` | Uses the custom format string. The single quotes keep that string together as one argument. |
| `%A` | File type and symbolic permissions, such as `drwxrws---`. The leading `d` means directory. Lowercase `s` in the group position means both setgid and group execute are enabled. |
| `%a` | Octal permission mode, including the special bits. |
| `%G` | Owning group name. |
| `%n` | Path supplied to `stat`. |

### Test group inheritance and restricted access

Replace `member` and `outsider` with existing regular usernames. Use a member whose primary group differs from `admin` to demonstrate inheritance. Choose an outsider who is outside `admin` and does not own the directory.

```bash
id member
id outsider
sudo -u member mktemp /home/admins/inheritance.XXXXXX
sudo -u outsider ls /home/admins
```

The member’s command should create a file and print its path. Run `stat -c '%U %G %n'` followed by that path. The output should show the member as owner and `admin` as owning group. The outsider’s command should report `Permission denied`. These are expected lab results.

## Practice Q&A

**Why is `770` alone insufficient on a new directory?**  
It gives the owner and group `rwx` and denies access to others. Apply `chmod g+s /home/admins` to add setgid, or use `chmod 2770 /home/admins` to set both at once.

**What does uppercase `S` in the group position mean?**  
Setgid is enabled and group execute is missing. Group members need execute to traverse the directory.

**Can one member edit every file another member creates?**  
Setgid assigns the file’s owning group. The file’s own permissions determine whether group members can edit its contents. Those permissions can depend on the creation mode, umask, and any default ACL.

**Does setgid change the owning group of existing files?**  
It applies when entries are created. Existing entries retain their owning groups.

**Why test as a regular user?**  
A regular user is subject to the directory’s normal permission checks. Root can bypass those checks.

**What should you check if an admin member gets `Permission denied`?**  
Check membership with `id`, verify the directory’s owning group and mode with `stat`, and check that the member can traverse the parent directories. If membership changed during an existing login session, start a fresh session before testing again.
