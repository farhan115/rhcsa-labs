# RHCSA Question 3 — Shared Directory Permissions

Create `/home/admins` so members of `admin` can list, enter, and write to it. Other users have no access, and new files inherit the `admin` group.

    getent group admin || sudo groupadd admin
    sudo mkdir -p /home/admins
    sudo chgrp admin /home/admins
    sudo chmod 2770 /home/admins
    stat -c '%A %a %G %n' /home/admins

Expected output: `drwxrws--- 2770 admin /home/admins`

**Why `2770`?** `2` enables setgid for group inheritance, each `7` grants `rwx` to the owner and group, and `0` denies access to others.
