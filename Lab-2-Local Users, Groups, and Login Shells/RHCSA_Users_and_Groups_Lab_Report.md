# RHCSA Lab Report — Local Users, Groups, and Login Shells

**Farhan Muntasir · November 29, 2026 · RHEL 9 on Oracle VirtualBox**

## Practice question

Create three local users named `harry`, `natasha`, and `tom`. Add Harry and Natasha to the `admin` group as a supplementary group. Configure Tom with a non-interactive login shell.

## Answer

Run these commands from an account with sudo access. The group must exist before either user can be assigned to it.

```bash
getent group admin || sudo groupadd admin

sudo useradd -G admin harry
sudo useradd -G admin natasha
sudo useradd -s /sbin/nologin tom
```

| Command or term | Meaning and purpose |
|---|---|
| `getent group admin` | Looks up the named group in the system group database. |
| `\|\|` | Runs the command on the right if the lookup on the left fails. Here, `groupadd` creates the local group if the lookup returns no entry. |
| `useradd -G admin` | Creates a user with `admin` as a supplementary group. Supplementary membership can grant access to resources assigned to that group. |
| `-g` and `-G` | Lowercase `-g` selects the primary group. Uppercase `-G` selects supplementary groups. In this lab, Harry and Natasha each received a primary group matching their username. |
| `useradd -s /sbin/nologin` | Creates a user and sets its login shell. When invoked as the shell, `nologin` denies shell access. The account can still own files. |
| `sudo` | Runs the account-management command with elevated privileges. A group named `admin` grants sudo access only if sudo policy explicitly allows it. |

## Verification

```text
$ id harry
uid=1004(harry) gid=1006(harry) groups=1006(harry),1005(admin)

$ id natasha
uid=1005(natasha) gid=1007(natasha) groups=1007(natasha),1005(admin)

$ getent group admin
admin:x:1005:harry,natasha

$ getent passwd tom
tom:x:1006:1008::/home/tom:/sbin/nologin
```

- **Harry and Natasha** each have their own primary group, shown by `gid=`. The `groups=` field includes both the primary group and supplementary memberships. Both users show `1005(admin)`.
- **The admin group** has GID `1005` and explicitly lists `harry,natasha` in its final field.
- **Tom** has UID `1006`, primary GID `1008`, and `/home/tom` as the home directory recorded in the account database. The last field confirms his configured shell is `/sbin/nologin`. The screenshot verifies the shell setting. It does not show an attempted login.

UIDs and GIDs identify users and groups, respectively. The numeric IDs shown here came from this VM and can differ on another system.

## Troubleshooting

If the users already exist, modify the existing accounts.

```bash
sudo usermod -aG admin harry
sudo usermod -aG admin natasha
sudo usermod -s /sbin/nologin tom
```

With `usermod`, `-aG` appends the supplementary group and preserves existing memberships. Use the lowercase username `natasha` in all commands. If group membership was changed during an existing login session, start a new session before testing permissions in that session.

**Result:** The terminal output verified all three requirements. Harry and Natasha are supplementary members of `admin`, and Tom’s account is configured with `/sbin/nologin`.
