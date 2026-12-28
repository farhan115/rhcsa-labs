
# RHCSA Lab 87 – LDAP Authentication and AutoFS

## Lab Overview

This lab demonstrates centralized Linux authentication using LDAP, SSSD, PAM, and NSS, combined with automatic NFS home directory mounting using AutoFS.

The original RHEL 6 exercise has been modernized for RHEL 9/10.

## Objectives

- Configure centralized LDAP authentication.
- Establish TLS-secured LDAP communication.
- Configure SSSD and authselect.
- Verify LDAP user and group resolution.
- Configure automatic NFS home directory mounting.
- Configure persistent SELinux settings.
- Verify authentication and configuration persistence.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | RHEL 9/10 |
| LDAP Server | 192.168.0.254 |
| LDAP Hostname | instructor.example.com |
| Base DN | dc=example,dc=com |
| LDAP User | ldapuser1 |
| Authentication | SSSD |
| Remote Filesystem | NFS |
| Automount Service | AutoFS |

The station number is assumed to be 1. The LDAP hostname, certificate, and NFS export path must match the actual lab environment.

## Step 1: Install Required Packages

```bash
sudo dnf install -y sssd sssd-ldap sssd-tools \
openldap-clients authselect autofs nfs-utils
```

These packages provide centralized authentication, LDAP utilities, and automatic filesystem mounting.

## Step 2: Verify Network Connectivity

```bash
ping -c 4 192.168.0.254
getent hosts instructor.example.com
```

Verify that the LDAP server is reachable and its hostname resolves correctly.

## Step 3: Configure the CA Certificate

```bash
sudo cp EXAMPLE-CA-CERT \
/etc/pki/ca-trust/source/anchors/ldap-ca.crt

sudo update-ca-trust
```

The trusted CA certificate allows the client to validate the LDAP server's TLS certificate.

Test LDAP connectivity:

```bash
ldapsearch -x -ZZ \
-H ldap://instructor.example.com \
-b "dc=example,dc=com"
```

## Step 4: Configure SSSD

```bash
sudo vi /etc/sssd/sssd.conf
```

Add the following configuration:

```ini
[sssd]
services = nss, pam
domains = example.com
config_file_version = 2

[domain/example.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldap://instructor.example.com
ldap_search_base = dc=example,dc=com
ldap_id_use_start_tls = true
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/pki/tls/certs/ca-bundle.crt
cache_credentials = true
```

### Secure the Configuration

```bash
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf
sudo sssctl config-check
```

Permission 600 restricts configuration access to the root user.

## Step 5: Configure Authentication

```bash
sudo authselect select sssd
sudo systemctl enable --now sssd
```

Verify:

```bash
authselect current
systemctl status sssd
```

SSSD integrates centralized identities with Linux authentication through PAM and NSS.

## Step 6: Verify LDAP Users

```bash
getent passwd ldapuser1
id ldapuser1
```

Example output:

```text
ldapuser1:x:10001:10001:LDAP User:/home/ldapuser1:/bin/bash
```

The UID, GID, and home directory depend on the LDAP server configuration.

## Step 7: Discover NFS Exports

```bash
showmount -e 192.168.0.254
```

Identify the exported directory containing LDAP user home directories.

## Step 8: Configure AutoFS

Create a master map:

```bash
sudo vi /etc/auto.master.d/ldap-home.autofs
```

Add:

```text
/home /etc/auto.ldap-home --timeout=60
```

Create the indirect map:

```bash
sudo vi /etc/auto.ldap-home
```

Add:

```text
* -fstype=nfs,rw,hard 192.168.0.254:/home/&
```

### AutoFS Configuration Explanation

| Parameter | Description |
|---|---|
| * | Matches requested usernames |
| fstype=nfs | Specifies the NFS filesystem |
| rw | Enables read and write access |
| hard | Retries unavailable NFS requests |
| & | Substitutes the requested username |
| timeout=60 | Allows idle mounts to expire |

When ldapuser1 accesses /home/ldapuser1, AutoFS mounts the corresponding remote NFS directory.

Note: The /home export is an example. Avoid masking existing local home directories. Use a dedicated LDAP home directory parent or direct maps when necessary.

## Step 9: Enable AutoFS

```bash
sudo systemctl enable --now autofs
sudo systemctl restart autofs
systemctl status autofs
```

The enable option ensures that AutoFS starts automatically after reboot.

## Step 10: Configure SELinux

```bash
sudo setsebool -P use_nfs_home_dirs on
```

Verify:

```bash
getsebool use_nfs_home_dirs
```

Expected output:

```text
use_nfs_home_dirs --> on
```

This SELinux Boolean permits supported access to NFS-mounted home directories.

## Step 11: Test LDAP Authentication

From a regular non-root account:

```bash
su - ldapuser1
```

Enter the password provided by the lab administrator.

Verify:

```bash
whoami
id
pwd
ls -la
```

## Step 12: Verify Automatic Mounting

```bash
findmnt -T /home/ldapuser1
df -hT
```

Test write permissions:

```bash
touch ~/ldap-test.txt
ls -l ~/ldap-test.txt
```

## Step 13: Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-enabled sssd
systemctl is-enabled autofs
systemctl is-active sssd
systemctl is-active autofs
getent passwd ldapuser1
getsebool use_nfs_home_dirs
```

Authenticate again and verify that the remote home directory mounts automatically.

## Troubleshooting Commands

```bash
sudo sssctl config-check
sudo journalctl -u sssd -n 50
sudo journalctl -u autofs -n 50
sudo automount -m
findmnt -t nfs,nfs4
```

## Important Ports

| Service | Port |
|---|---|
| LDAP / StartTLS | TCP 389 |
| LDAPS | TCP 636 |
| NFSv4 | TCP 2049 |

## Interview Questions and Answers

### 1. What is LDAP?

LDAP stands for Lightweight Directory Access Protocol. It provides access to centralized directory information, including users and groups.

### 2. What is SSSD?

SSSD stands for System Security Services Daemon. It integrates Linux systems with centralized identity and authentication providers.

### 3. What is AutoFS?

AutoFS is a Linux service that automatically mounts filesystems when they are accessed.

### 4. What is the difference between LDAP and NFS?

LDAP provides identity information and authentication capabilities, while NFS provides remote filesystem access.

### 5. Why is TLS important for LDAP?

TLS encrypts LDAP communication and protects authentication credentials from interception.

### 6. Why does sssd.conf require permission 600?

It prevents unauthorized access to sensitive authentication configuration.

### 7. What is the difference between AutoFS and fstab?

AutoFS mounts filesystems on demand, while standard fstab entries generally mount filesystems during boot or through explicit mount commands.

### 8. How do you verify LDAP user resolution?

```bash
getent passwd ldapuser1
id ldapuser1
```

### 9. How do you verify an NFS mount?

```bash
findmnt -t nfs,nfs4
```

### 10. How do you permanently enable a service?

```bash
sudo systemctl enable --now service-name
```

## Skills Demonstrated

- Linux System Administration
- Identity and Access Management (IAM)
- LDAP Authentication
- SSSD Configuration
- PAM and NSS Integration
- TLS Certificate Management
- NFS Administration
- AutoFS Configuration
- SELinux Administration
- Systemd Service Management
- Authentication Troubleshooting

## Lab Completion Checklist

- [ ] Install required packages
- [ ] Verify network connectivity
- [ ] Configure TLS certificate
- [ ] Configure SSSD
- [ ] Configure centralized authentication
- [ ] Verify LDAP user resolution
- [ ] Configure NFS automount
- [ ] Enable AutoFS
- [ ] Configure SELinux
- [ ] Verify user authentication
- [ ] Verify home directory mounting
- [ ] Verify persistence after reboot

## Resume Bullet Point

After successful completion:

- Implemented centralized Linux identity authentication using LDAP, SSSD, PAM, and NSS, integrated TLS-secured communication, and configured persistent NFS home directory automounting using AutoFS and SELinux.

## Conclusion

This lab demonstrates how enterprise Linux systems integrate with centralized identity providers and remote storage services. It develops practical skills relevant to RHCSA, Linux administration, IAM engineering, and infrastructure security.

## Author

Farhan Muntasir

GitHub: https://github.com/farhan115
