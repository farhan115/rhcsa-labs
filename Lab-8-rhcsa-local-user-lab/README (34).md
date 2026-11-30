# RHCSA Lab — Create a Local User with a Specific UID

## Practice question

Create a local user named `alex` with UID `1234` and set the password to `alex111`. The password is for this practice VM only.

## Worked solution

### 1. Check whether the username or UID is already in use

```bash
getent passwd alex
getent passwd 1234
```

The first command looks up the username. The second looks up the numeric UID. If both return no entry, proceed. If either returns an entry, inspect the existing account before making changes.

### 2. Create the user

```bash
sudo useradd -u 1234 alex
```

`sudo` runs the command with administrator privileges. `useradd` creates the local account, and `-u 1234` assigns the requested UID. Linux uses numeric UIDs to identify users for file ownership and permissions.

### 3. Set the password

```bash
sudo passwd alex
```

Enter the lab password at both prompts. The terminal hides the characters as you type. Interactive entry keeps the password out of shell history.

The lab VM displayed `BAD PASSWORD` because the password was shorter than eight characters. It then reported `all authentication tokens updated successfully`, confirming that the privileged password change succeeded on this VM.

### 4. Verify the UID and password status

```bash
id alex
sudo passwd -S alex
```

The lab returned the following identity information.

```text
uid=1234(alex) gid=1234(alex) groups=1234(alex)
```

`uid=1234(alex)` confirms the requested UID. The primary group also received GID `1234` on this VM. The lab required only the UID. The `PS` status from `passwd -S alex` confirms that a password is set.

### 5. Test authentication

From your regular, non-root shell, run:

```bash
su - alex
```

Enter the lab password. If authentication succeeds, run the following inside the new shell:

```bash
whoami
id -u
exit
```

Expect `alex` from `whoami` and `1234` from `id -u`. The captured lab output verifies the UID and password status. This login test verifies whether the supplied password actually works.

## Practice and troubleshooting Q&A

**1. What is the difference between UID and GID?**  
A UID identifies a user. A GID identifies a group. `id alex` displays both, along with group memberships.

**2. What if UID `1234` is already assigned?**  
Run `getent passwd 1234` to identify the account that owns it. Use a clean practice VM if the exercise requires that UID and it is already assigned to another user.

**3. Did the `BAD PASSWORD` warning mean the reset failed?**  
The lab showed a success message after the warning. Password policy can vary between systems, so check the command's final result and verify with `passwd -S`.

**4. Does `PS` prove the requested password works?**  
`PS` confirms that a password is set. Test the specific password with `su - alex` from an unprivileged shell.

**5. Why use `su - alex` from an unprivileged shell?**  
It tests authentication and starts a login shell for `alex`. Running the switch as root can bypass the password prompt.

**6. What if `su - alex` fails even though the UID is correct?**  
Check `sudo passwd -S alex` for the current password status. If necessary, re-enter the intended password with `sudo passwd alex` and retry from your regular shell.
