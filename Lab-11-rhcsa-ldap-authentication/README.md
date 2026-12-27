# RHCSA Lab 11 - LDAP Authentication Using SSSD

## Overview

This hands-on Linux IAM lab demonstrates centralized
LDAP identity management and authentication using SSSD
on Red Hat Enterprise Linux.

## Objectives

- Configure centralized LDAP authentication.
- Install and configure SSSD.
- Configure LDAP server connectivity.
- Install a trusted CA certificate.
- Enable secure LDAP communication using StartTLS.
- Verify remote LDAP user identity and authentication.

## Lab Environment

- Operating System: RHEL
- LDAP Server: instructor.example.com
- Base DN: dc=example,dc=com
- Test User: ldapuser40
- Authentication Provider: LDAP
- Authentication Service: SSSD

## Implementation

1. Install SSSD and LDAP client packages.
2. Verify LDAP server hostname resolution.
3. Download and install the CA certificate.
4. Configure /etc/sssd/sssd.conf.
5. Secure the configuration with 600 permissions.
6. Configure authentication using authselect.
7. Enable and start the SSSD service.
8. Verify LDAP identity resolution.
9. Test LDAP user authentication.

## Verification Commands

```bash
getent passwd ldapuser40
id ldapuser40
sudo systemctl status sssd
sudo journalctl -u sssd
su - ldapuser40
whoami
```

## Expected Results

- LDAP server is reachable.
- SSSD service is active.
- TLS certificate validation succeeds.
- LDAP user identity is resolved.
- LDAP user authentication succeeds.

## Skills Practiced

- Identity and Access Management (IAM)
- LDAP authentication
- Centralized identity management
- SSSD administration
- PAM and NSS integration
- TLS certificate management
- Linux security administration
- Authentication troubleshooting

## Author

Farhan Muntasir
