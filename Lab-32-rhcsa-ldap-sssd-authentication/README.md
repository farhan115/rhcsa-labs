# RHCSA Lab 32 - LDAP Authentication with SSSD and TLS

## Overview

This hands-on Linux administration lab demonstrates
centralized identity management using LDAP, SSSD,
PAM, NSS, and TLS certificate validation on RHEL.

## Objectives

- Configure an external LDAP identity provider.
- Configure centralized password authentication.
- Secure LDAP connections using StartTLS.
- Configure SSSD and authselect.
- Verify remote user identity and authentication.
- Ensure configuration persists after reboot.

## Environment

- Operating System: RHEL 9/10
- LDAP Server: server.domain11.example.com
- Base DN: dc=example,dc=com
- Test User: ldapuser1
- Authentication: LDAP
- Encryption: StartTLS
- Port: TCP 389

A reachable LDAP server and trusted CA are required.

## Install Packages

```bash
sudo dnf install -y sssd sssd-ldap \
openldap-clients authselect ca-certificates curl
```

## Configure CA Certificate

```bash
sudo curl --fail --show-error --location \
http://server.domain11.example.com/pub/EXAMPLE-CA-CERT \
-o /etc/pki/ca-trust/source/anchors/EXAMPLE-CA-CERT.crt
```

Inspect the certificate and verify its fingerprint
against a trusted source before importing it.

```bash
sudo update-ca-trust extract
```

## Configure SSSD

Edit /etc/sssd/sssd.conf:

```ini
[sssd]
config_file_version = 2
services = nss, pam
domains = example.com

[domain/example.com]
id_provider = ldap
auth_provider = ldap
access_provider = permit

ldap_uri = ldap://server.domain11.example.com
ldap_search_base = dc=example,dc=com

ldap_id_use_start_tls = true
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/pki/ca-trust/source/anchors/EXAMPLE-CA-CERT.crt

cache_credentials = true
enumerate = false
```

## Secure Configuration

```bash
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf
sudo restorecon -v /etc/sssd/sssd.conf
```

## Configure Authentication

On a standalone lab machine:

```bash
sudo authselect select sssd
authselect check
```

## Enable SSSD

```bash
sudo systemctl enable --now sssd
sudo systemctl restart sssd
```

## Verification

```bash
systemctl status sssd
id ldapuser1
getent passwd ldapuser1
```

From a non-root account:

```bash
su - ldapuser1
whoami
id
```

The user's home directory will be configured
in a subsequent AutoFS lab.

## Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-active sssd
systemctl is-enabled sssd
id ldapuser1
```

## Troubleshooting

```bash
sudo journalctl -u sssd -b
authselect check
getent passwd ldapuser1
```

## Expected Results

- LDAP identities resolve successfully.
- LDAP password authentication works.
- LDAP connections are encrypted using TLS.
- Server certificates are validated.
- SSSD starts automatically after reboot.
- Remote home directory configuration is deferred.

## Skills Practiced

- Linux identity management
- LDAP authentication
- SSSD administration
- PAM and NSS integration
- TLS certificate validation
- Centralized access management
- Linux security
- Authentication troubleshooting
- RHCSA preparation

## Author

Farhan Muntasir
