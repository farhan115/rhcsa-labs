# RHCSA Lab 95 - SELinux Enforcing Mode

## Lab Overview

This lab demonstrates how to configure Security-Enhanced
Linux (SELinux) in enforcing mode on RHEL Linux.

The objective is to enable SELinux enforcement immediately
and ensure that the configuration remains persistent
after a system reboot.

## Lab Requirements

- Check the current SELinux status.
- Configure SELinux in enforcing mode.
- Make the configuration permanent.
- Verify SELinux security settings.
- Confirm persistence after reboot.

## Environment

- Operating System: RHEL 9/10
- Security Framework: SELinux
- Configuration File: /etc/selinux/config
- Required Mode: Enforcing
- Policy Type: Targeted
- Estimated Time: 5-10 minutes

## What is SELinux?

SELinux stands for Security-Enhanced Linux.

It provides Mandatory Access Control (MAC), which
restricts how users, processes, applications, and
services access system resources.

SELinux provides an additional security layer beyond
traditional Linux ownership and file permissions.

## SELinux Modes

| Mode | Description |
|------|-------------|
| Enforcing | Enforces security policies and logs violations |
| Permissive | Logs violations without enforcing policies |
| Disabled | SELinux security policy is inactive |

## Step 1: Check Current SELinux Mode

```bash
getenforce
```

Possible outputs:

```text
Enforcing
Permissive
Disabled
```

For detailed information:

```bash
sestatus
```

The sestatus command displays the current SELinux mode,
loaded policy, and persistent configuration.

## Step 2: Enable Enforcing Mode Immediately

If SELinux is currently in permissive mode:

```bash
sudo setenforce 1
```

### Command Explanation

| Component | Purpose |
|-----------|---------|
| sudo | Executes with administrative privileges |
| setenforce | Changes the running SELinux mode |
| 1 | Enables enforcing mode |
| 0 | Enables permissive mode |

Verify:

```bash
getenforce
```

Expected output:

```text
Enforcing
```

The setenforce command changes the runtime configuration
but does not make the change permanent.

If SELinux is disabled, setenforce cannot enable it.
SELinux must first be re-enabled through the appropriate
boot configuration and filesystem relabeling procedure.

## Step 3: Configure Permanent Enforcing Mode

Back up the configuration file:

```bash
sudo cp /etc/selinux/config /etc/selinux/config.bak
```

Edit the SELinux configuration:

```bash
sudo vi /etc/selinux/config
```

Ensure the following settings exist:

```text
SELINUX=enforcing
SELINUXTYPE=targeted
```

Save and exit:

```text
:wq
```

### Configuration Explanation

| Setting | Purpose |
|---------|---------|
| SELINUX=enforcing | Enables enforcement at boot |
| SELINUXTYPE=targeted | Uses the targeted security policy |

The targeted policy restricts selected processes
and services according to SELinux security rules.

## Step 4: Verify Persistent Configuration

```bash
grep '^SELINUX=' /etc/selinux/config
grep '^SELINUXTYPE=' /etc/selinux/config
```

Expected output:

```text
SELINUX=enforcing
SELINUXTYPE=targeted
```

## Step 5: Verify SELinux Status

```bash
sestatus
```

Expected relevant output:

```text
SELinux status:                 enabled
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
```

Both the current mode and the configured mode should
display enforcing.

## Step 6: Verify Persistence After Reboot

```bash
sudo reboot
```

After logging back in:

```bash
getenforce
sestatus
```

Expected output:

```text
Enforcing
```

This confirms that SELinux remains in enforcing mode
after restarting the system.

## SELinux Architecture

Application or Process
          |
          v
Traditional Linux Permissions (DAC)
          |
          v
SELinux Security Policy (MAC)
          |
          v
Access Allowed or Denied
          |
          v
System Resources

Access must satisfy both traditional Linux permissions
and applicable SELinux security policies.

## Important SELinux Commands

| Command | Purpose |
|---------|---------|
| getenforce | Displays current SELinux mode |
| sestatus | Displays detailed SELinux status |
| setenforce 1 | Enables enforcing mode |
| setenforce 0 | Enables permissive mode |
| ls -Z | Displays file security contexts |
| ps -eZ | Displays process security contexts |
| restorecon | Restores default security contexts |
| semanage | Manages SELinux policy settings |
| getsebool -a | Lists SELinux booleans |
| ausearch | Searches audit records |

## Additional Practice

### Display File Security Contexts

```bash
ls -lZ /etc/passwd
```

### Display Process Security Contexts

```bash
ps -eZ
```

### Display SELinux Booleans

```bash
getsebool -a
```

### Search for SELinux Access Denials

```bash
sudo ausearch -m AVC,USER_AVC -ts recent
```

AVC stands for Access Vector Cache.

AVC denial messages help administrators identify
access blocked by SELinux security policies.

### Restore Default Security Context

```bash
sudo restorecon -v /etc/passwd
```

The restorecon command restores the expected SELinux
security context according to the installed policy.

## Troubleshooting

### Problem 1: SELinux is in Permissive Mode

```bash
sudo setenforce 1
getenforce
```

### Problem 2: SELinux Returns to Permissive After Reboot

Check the persistent configuration:

```bash
cat /etc/selinux/config
```

Ensure:

```text
SELINUX=enforcing
```

### Problem 3: SELinux is Disabled

Check the kernel boot parameters:

```bash
cat /proc/cmdline
```

Look for parameters such as:

```text
selinux=0
enforcing=0
```

If SELinux was disabled, follow the appropriate RHEL
procedure to re-enable it, relabel the filesystem,
and transition safely into enforcing mode.

### Problem 4: Application Access Is Denied

```bash
sudo ausearch -m AVC -ts recent
ls -lZ /path/to/file
```

Investigate security contexts and applicable policies
instead of permanently disabling SELinux.

## RHCSA Exam Quick Answer

Assuming SELinux is already enabled:

```bash
getenforce

sudo setenforce 1

sudo vi /etc/selinux/config
```

Configure:

```text
SELINUX=enforcing
SELINUXTYPE=targeted
```

Verify:

```bash
getenforce
sestatus
```

## Interview Questions and Answers

### Q1. What is SELinux?

SELinux is a Linux security framework that implements
Mandatory Access Control to restrict access to system
resources according to security policies.

### Q2. What are the three SELinux modes?

- Enforcing
- Permissive
- Disabled

### Q3. How do you check the current SELinux mode?

```bash
getenforce
```

### Q4. How do you enable enforcing mode immediately?

```bash
sudo setenforce 1
```

### Q5. How do you temporarily enable permissive mode?

```bash
sudo setenforce 0
```

### Q6. Where is the persistent SELinux configuration?

```text
/etc/selinux/config
```

### Q7. What is the difference between DAC and MAC?

Discretionary Access Control (DAC) uses traditional
ownership and file permissions.

Mandatory Access Control (MAC) uses centrally defined
security policies to restrict access.

### Q8. What is an SELinux security context?

A security context is a label assigned to a file,
process, or other resource that SELinux uses when
making access-control decisions.

### Q9. What is the purpose of restorecon?

It restores the expected SELinux security context
according to the configured policy.

### Q10. Does setenforce survive a reboot?

No. The setenforce command changes the running mode.

Persistent settings must be configured in:

/etc/selinux/config

### Q11. What is an AVC denial?

An AVC denial is an audit message indicating that
SELinux blocked an operation based on its policy.

### Q12. Should administrators disable SELinux when
an application fails?

No. Administrators should investigate audit logs,
security contexts, booleans, and applicable policies
to resolve the underlying problem.

## Skills Demonstrated

- Linux security administration
- SELinux configuration
- Mandatory Access Control
- Discretionary Access Control
- Runtime security management
- Persistent security configuration
- Security context management
- Linux audit log analysis
- Operating system hardening
- Security troubleshooting

## Lab Completion Checklist

- [ ] Checked current SELinux mode.
- [ ] Enabled enforcing mode.
- [ ] Backed up the configuration file.
- [ ] Configured persistent enforcing mode.
- [ ] Verified SELinux status.
- [ ] Verified security contexts.
- [ ] Reviewed SELinux audit logs.
- [ ] Verified persistence after reboot.

## Resume Bullet Point

- Implemented SELinux security hardening on RHEL Linux
  through 6 configuration and validation stages,
  including mandatory access control, runtime policy
  enforcement, persistent security configuration,
  audit log analysis, and post-reboot verification.

## Conclusion

This lab provides hands-on experience in configuring
SELinux, enforcing mandatory access control, hardening
Linux systems, and maintaining persistent enterprise
security configurations.

## Author

Farhan Muntasir
