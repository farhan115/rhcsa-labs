# RHCSA Question 5 — Find and Copy Files by Owner

## Practice question

Find the regular files owned by the local user `harry` and copy them under `/opt/dir`.

## Answer

Create the destination and preview the matches on your lab VM:

```bash
sudo mkdir -p /opt/dir
sudo find / \( -path /proc -o -path /sys -o -path /dev -o -path /run -o -path /opt/dir \) -prune -o \
  -type f -user harry -print
```

Copy the matching files and verify the resulting paths and ownership:

```bash
sudo find / \( -path /proc -o -path /sys -o -path /dev -o -path /run -o -path /opt/dir \) -prune -o \
  -type f -user harry -exec cp -p --parents -t /opt/dir -- {} +
sudo find /opt/dir -type f -user harry -print
```

## Why each part is used

| Part | Purpose |
|---|---|
| `sudo mkdir -p /opt/dir` | Creates the destination with elevated privileges. The `-p` option permits an existing directory. |
| `find /` | Starts at the filesystem root. |
| `\( ... \)` and `-o` | Groups the excluded paths and uses OR to match any of them. The backslashes pass literal parentheses through the shell. |
| `-prune -o` | Skips excluded trees, including the destination, so the copy operation does not find its own output. The search also skips virtual and runtime trees on this VM. |
| `-type f -user harry` | Matches regular files by owner. Both conditions must be true. |
| `-print` | Lists matching paths for inspection without copying. |
| `-exec ... {} +` | Runs the copy command with matched paths in batches. The `{}` marks where those paths go. |
| `cp -p` | Preserves mode, ownership, and timestamps when possible. Running as root allows the copies to retain Harry’s ownership. |
| `--parents -t /opt/dir` | Keeps the source directory structure under the destination. Two source files with the same basename can remain separate. |
| `--` | Ends option parsing before the source paths. |

## Verified lab results

The first search listed five files. The destination check before copying returned no matches. After copying, the final verification found all five paths under `/opt/dir` with `harry` as the owner.

| Original path | Verified copy |
|---|---|
| `/var/spool/mail/harry` | `/opt/dir/var/spool/mail/harry` |
| `/home/harry/.bash_logout` | `/opt/dir/home/harry/.bash_logout` |
| `/home/harry/.bash_profile` | `/opt/dir/home/harry/.bash_profile` |
| `/home/harry/.bashrc` | `/opt/dir/home/harry/.bashrc` |
| `/home/admins/harry-test` | `/opt/dir/home/admins/harry-test` |

The initial preview reported disappearing entries in `/proc` and permission errors from session mounts under `/run/user/1000`. The copy command pruned those trees and completed with no errors shown.

## Practice Q&A

**Why did the first check of the destination show nothing?**  
The preview used `-print`, which lists matches. The `-exec cp ...` step performs the copy.

**Why use `-type f`?**  
It restricts the search to regular files, including hidden files such as `.bashrc`. Recursively copying a matched directory could include files owned by other users.

**What could happen without `--parents`?**  
Files with the same basename would map to the same destination path, so a later copy could overwrite an earlier one.

**How do I inspect a copy’s metadata?**  
Run `sudo stat -c '%U %G %a %y %n' /opt/dir/home/harry/.bashrc`. It shows the owner, group, octal permissions, modification time, and path.

**What does the final `-user harry` check prove?**  
Every listed copy is owned by Harry. Comparing the five destination paths with the preview confirms each expected file has a corresponding copy. A separate `cmp` check can verify the contents of any pair.
