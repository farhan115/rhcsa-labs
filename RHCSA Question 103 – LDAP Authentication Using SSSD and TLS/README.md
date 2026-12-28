# RHCSA Lab 103 – LDAP Authentication Using SSSD and TLS

## Overview

This lab demonstrates how to configure centralized Linux
authentication using LDAP, SSSD, Authselect, and TLS
certificate validation on Red Hat Enterprise Linux.

LDAP provides centralized user account information and
authentication, allowing users to access multiple systems
without creating separate local accounts.

## Objectives

- Configure centralized LDAP authentication.
- Install and configure SSSD.
- Configure LDAP identity and authentication providers.
- Secure LDAP communication using TLS.
- Configure PAM and NSS integration.
- Verify remote LDAP user authentication.
- Enable persistent authentication services.
- Troubleshoot LDAP connectivity and authentication.

## Environment

- Red Hat Enterprise Linux 9/10
- VMware or VirtualBox
- LDAP server: ldap.example.com
- Base DN: dc=domain11,dc=example,dc=com
- LDAP username: ldapuser11
- Root or sudo privileges

## Step 1: Install Required Packages

```bash
sudo dnf install -y sssd sssd-ldap \
sssd-tools openldap-clients authselect
```

### Package Explanation

| Package | Purpose |
|---------|---------|
| sssd | Centralized identity and authentication |
| sssd-ldap | LDAP provider integration |
| sssd-tools | SSSD management and troubleshooting |
| openldap-clients | LDAP testing utilities |
| authselect | PAM and NSS configuration |

## Step 2: Verify DNS Resolution

```bash
getent hosts ldap.example.com
getent hosts host.domain11.example.com
```

These commands verify that the LDAP server and certificate
server can be resolved through the system's name service.

## Step 3: Download the CA Certificate

```bash
curl -fL \
http://host.domain11.example.com/pub/domain11.crt \
-o /tmp/domain11.crt
```

Inspect the certificate:

```bash
openssl x509 -in /tmp/domain11.crt \
-noout -subject -issuer -fingerprint -sha256
```

Verify the certificate fingerprint against a trusted
source before installing it.

Install the verified certificate:

```bash
sudo install -m 644 /tmp/domain11.crt \
/etc/pki/ca-trust/source/anchors/domain11.crt
```

Update the system certificate trust store:

```bash
sudo update-ca-trust extract
```

The CA certificate allows the Linux client to verify
the LDAP server's TLS certificate.

## Step 4: Configure SSSD

```bash
sudo vi /etc/sssd/sssd.conf
```

Add the following configuration on a dedicated lab system:

```ini
[sssd]
services = nss, pam
domains = domain11

[domain/domain11]
id_provider = ldap
auth_provider = ldap

ldap_uri = ldap://ldap.example.com
ldap_search_base = dc=domain11,dc=example,dc=com

ldap_id_use_start_tls = true
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/pki/ca-trust/source/anchors/domain11.crt

cache_credentials = true
enumerate = false
```

Save and exit:

```text
:wq
```

## SSSD Configuration Explanation

| Parameter | Purpose |
|-----------|---------|
| services | Enables NSS and PAM integration |
| domains | Defines the SSSD authentication domain |
| id_provider | Retrieves LDAP user information |
| auth_provider | Authenticates LDAP users |
| ldap_uri | Specifies the LDAP server |
| ldap_search_base | Defines the LDAP search location |
| ldap_id_use_start_tls | Enables TLS for identity lookups |
| ldap_tls_reqcert | Requires certificate verification |
| ldap_tls_cacert | Specifies the trusted CA certificate |
| cache_credentials | Enables cached authentication |
| enumerate | Controls user enumeration |

## Step 5: Secure the Configuration File

```bash
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf
sudo restorecon -v /etc/sssd/sssd.conf
```

SSSD requires restrictive permissions to protect
authentication configuration information.

Verify:

```bash
ls -l /etc/sssd/sssd.conf
```

Expected permissions:

```text
-rw-------. 1 root root
```

## Step 6: Configure System Authentication

Check the current authentication profile:

```bash
authselect current
```

Select the SSSD authentication profile:

```bash
sudo authselect select sssd
```

Verify:

```bash
authselect current
authselect check
```

Do not enable the with-mkhomedir feature because the
LDAP user's home directory will be mounted later
using AutoFS.

## Step 7: Validate the SSSD Configuration

```bash
sudo sssctl config-check
```

This command checks the SSSD configuration for errors
before starting the authentication service.

## Step 8: Enable and Start SSSD

```bash
sudo systemctl enable --now sssd
sudo systemctl restart sssd
```

Verify:

```bash
systemctl status sssd
systemctl is-enabled sssd
```

Expected service status:

```text
Active: active (running)
```

Expected startup configuration:

```text
enabled
```

## Step 9: Test LDAP Connectivity and TLS

```bash
ldapsearch -x -ZZ \
-H ldap://ldap.example.com \
-b "dc=domain11,dc=example,dc=com" \
"(uid=ldapuser11)"
```

### Command Explanation

- -x: Uses simple LDAP authentication.
- -ZZ: Requires successful StartTLS encryption.
- -H: Specifies the LDAP server URI.
- -b: Specifies the Base Distinguished Name.
- uid: Filters the search by username.

This example assumes the LDAP server permits anonymous
directory searches. Otherwise, an authorized bind
account must be configured.

## Step 10: Verify LDAP User Information

```bash
id ldapuser11
getent passwd ldapuser11
```

Example output:

```text
ldapuser11:x:10011:10011::/home/guests/ldapuser11:/bin/bash
```

The actual UID, GID, home directory, and login shell
depend on the LDAP server configuration.

## Step 11: Test LDAP Authentication

From a non-root user account, run:

```bash
su - ldapuser11
```

Enter the password provided by the lab administrator.

Verify the authenticated identity:

```bash
whoami
id
```

Expected username:

```text
ldapuser11
```

Exit the LDAP user session:

```bash
exit
```

A missing home directory warning is acceptable at
this stage because AutoFS has not been configured.

Testing from a non-root account is important because
root can normally switch users without providing
their passwords.

## Step 12: Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-active sssd
systemctl is-enabled sssd
id ldapuser11
getent passwd ldapuser11
```

Repeat the non-root authentication test to verify
that LDAP authentication remains functional.

## Authentication Workflow

1. The user submits login credentials.
2. PAM processes the authentication request.
3. SSSD communicates with the LDAP server.
4. TLS protects the network communication.
5. LDAP verifies the user's credentials.
6. NSS retrieves the user's identity information.
7. The system grants access if authentication and
   account authorization succeed.

## Troubleshooting Commands

```bash
sudo journalctl -u sssd -n 50
```

```bash
sudo sssctl domain-status domain11
```

```bash
sudo sssctl user-checks ldapuser11
```

```bash
sudo sss_cache -E
```

```bash
sudo sssctl config-check
```

## Common Issues

| Issue | Possible Cause |
|-------|----------------|
| User not found | Incorrect Base DN or LDAP URI |
| Authentication failure | Incorrect password or PAM configuration |
| TLS connection failure | Invalid or untrusted certificate |
| Hostname mismatch | Certificate does not match LDAP server name |
| SSSD startup failure | Configuration or permission errors |
| Connection refused | Network or firewall issue |
| Home directory missing | AutoFS not configured |

## LDAP and Identity Management Components

| Technology | Purpose |
|------------|---------|
| LDAP | Centralized directory access protocol |
| SSSD | Linux identity provider integration |
| PAM | Authentication framework |
| NSS | User and group information lookup |
| TLS | Encrypted network communication |
| Authselect | Authentication profile management |
| AutoFS | Automatic remote filesystem mounting |
| Active Directory | Enterprise directory and identity service |

## Why This Lab Is Important

Centralized authentication allows organizations to manage
user identities across multiple Linux systems.

Instead of maintaining separate local accounts on every
server, administrators can use a centralized directory
service to simplify identity management.

TLS protects authentication credentials and directory
information during network communication.

This configuration is relevant to enterprise IAM,
Linux administration, cybersecurity, and access management.

## Interview Questions and Answers

### 1. What is LDAP?

LDAP stands for Lightweight Directory Access Protocol.
It provides access to centralized directory information,
including users, groups, and organizational resources.

### 2. What is SSSD?

System Security Services Daemon integrates Linux systems
with centralized identity and authentication providers.

### 3. What ports does LDAP use?

- TCP 389: LDAP and LDAP with StartTLS.
- TCP 636: LDAPS.

### 4. What is a Base DN?

The Base Distinguished Name defines the starting
location for searches within an LDAP directory.

### 5. What is PAM?

Pluggable Authentication Modules provide a framework
for authentication and account management on Linux.

### 6. What is NSS?

Name Service Switch determines how Linux retrieves
information about users, groups, hosts, and other resources.

### 7. Why is TLS important?

TLS encrypts network communication and helps protect
authentication credentials from interception.

### 8. What permissions should sssd.conf have?

The configuration file should be owned by root
and have permission mode 600.

### 9. What is the difference between LDAP and SSSD?

LDAP is a directory access protocol. SSSD is a Linux
service that integrates with centralized identity providers.

### 10. What is the purpose of Authselect?

Authselect manages Linux authentication profiles,
including PAM and NSS integration.

### 11. What is credential caching?

Credential caching allows previously authenticated
users to authenticate when the identity provider
is temporarily unavailable, subject to configuration.

### 12. Why is AutoFS required?

AutoFS automatically mounts remote user home directories
when they are accessed.

### 13. What is the difference between authentication
and authorization?

Authentication verifies a user's identity.
Authorization determines which resources and actions
the authenticated user is permitted to access.

### 14. How do you verify an LDAP user exists?

```bash
id ldapuser11
getent passwd ldapuser11
```

### 15. How do you troubleshoot SSSD?

```bash
sudo journalctl -u sssd
sudo sssctl config-check
sudo sssctl domain-status domain11
```

## Skills Practiced

- Linux system administration
- LDAP authentication
- SSSD configuration
- PAM authentication
- NSS integration
- TLS certificate management
- PKI and certificate trust
- Centralized identity management
- Identity and Access Management (IAM)
- Authentication troubleshooting
- DNS troubleshooting
- Systemd service management
- Linux security administration
- Enterprise directory services

## Resume Bullet Point

After successful lab completion:

- Implemented centralized Linux authentication using LDAP,
  SSSD, PAM, and TLS, configuring secure identity lookups,
  certificate validation, persistent authentication services,
  and credential verification across enterprise Linux systems.

## Expected Result

- LDAP user information is successfully retrieved.
- LDAP credentials are successfully authenticated.
- LDAP communication is encrypted using TLS.
- The SSSD service starts automatically after reboot.
- Local home directory creation is not enabled.
- The system is prepared for subsequent AutoFS integration.

## Lab Limitations

The original exercise uses the legacy
system-config-authentication utility.

This guide uses modern RHEL authentication tools instead.

The original screenshot contains conflicting LDAP server
names. This guide uses ldap.example.com as the LDAP server
and host.domain11.example.com as the certificate server.

A functioning LDAP server, compatible user attributes,
trusted CA certificate, and network connectivity are
required to complete this lab.

The commands represent a proposed lab configuration
and have not been verified against the actual LDAP server.

## Author

Farhan Muntasir

RHCSA Hands-on Lab Series
