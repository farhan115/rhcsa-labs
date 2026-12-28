# RHCSA Lab 68 – Apache HTTPS SSL/TLS Configuration

## Overview

This lab demonstrates how to configure a secure
Apache web server using SSL/TLS encryption on RHEL.

The lab implements HTTPS virtual hosting, self-signed
certificate generation, private key protection,
SELinux configuration and firewall management.

## Environment

- RHEL 9/10
- Apache HTTP Server
- OpenSSL
- mod_ssl
- Firewalld
- SELinux

## Lab Requirements

| Component | Value |
|---|---|
| Domain | www.rhce.com |
| Protocol | HTTPS |
| Port | TCP 443 |
| Document Root | /var/www/rhce |
| Certificate | Self-signed |
| RSA Key Size | 2048 bits |
| Certificate Validity | 365 days |

## Step 1: Install Required Packages

```bash
sudo dnf install -y httpd mod_ssl openssl
```

## Step 2: Create Website Content

```bash
sudo mkdir -p /var/www/rhce

echo '<h1>RHCSA Lab 68 - Secure Apache Server</h1>' \
| sudo tee /var/www/rhce/index.html
```

## Step 3: Generate SSL/TLS Certificate

```bash
sudo openssl req -x509 -nodes -newkey rsa:2048 \
-keyout /etc/pki/tls/private/rhce.key \
-out /etc/pki/tls/certs/rhce.crt \
-days 365 \
-subj "/CN=www.rhce.com" \
-addext "subjectAltName=DNS:www.rhce.com"
```

## Step 4: Protect the Private Key

```bash
sudo chmod 600 /etc/pki/tls/private/rhce.key
sudo chmod 644 /etc/pki/tls/certs/rhce.crt
```

## Step 5: Configure Apache Virtual Host

```bash
sudo vim /etc/httpd/conf.d/rhce-ssl.conf
```

Add:

```apache
<VirtualHost *:443>
    ServerName www.rhce.com
    DocumentRoot /var/www/rhce
    DirectoryIndex index.html

    SSLEngine on
    SSLCertificateFile /etc/pki/tls/certs/rhce.crt
    SSLCertificateKeyFile /etc/pki/tls/private/rhce.key

    <Directory /var/www/rhce>
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog logs/rhce_ssl_error.log
    CustomLog logs/rhce_ssl_access.log combined
</VirtualHost>
```

## Step 6: Restore SELinux Contexts

```bash
sudo restorecon -Rv /var/www/rhce
sudo restorecon -v /etc/pki/tls/private/rhce.key
sudo restorecon -v /etc/pki/tls/certs/rhce.crt
```

## Step 7: Validate and Start Apache

```bash
sudo apachectl configtest
sudo systemctl enable --now httpd
sudo systemctl restart httpd
```

## Step 8: Allow HTTPS Through Firewall

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

## Step 9: Configure Name Resolution

Add the actual server IP and www.rhce.com
to the client's /etc/hosts file if DNS is unavailable.

## Step 10: Verify HTTPS

```bash
curl -k https://www.rhce.com

curl --cacert /etc/pki/tls/certs/rhce.crt \
https://www.rhce.com
```

## Step 11: Verify Services and Ports

```bash
systemctl is-active httpd
systemctl is-enabled httpd
sudo ss -tlnp | grep ':443'
sudo firewall-cmd --list-services
```

## Expected Results

- Apache serves website content over HTTPS.
- TCP port 443 is available.
- A 2048-bit RSA private key is configured.
- The certificate is valid for 365 days.
- Private key permissions are restricted.
- SELinux remains enabled.
- Apache starts automatically after reboot.
- HTTPS certificate verification succeeds when
  the self-signed certificate is explicitly trusted.

## Security Considerations

- Never upload private keys to GitHub.
- Use trusted CA certificates in production.
- Do not disable SELinux or the firewall.
- Use modern TLS instead of obsolete SSL protocols.
- Avoid disabling certificate verification in production.

## Skills Practiced

- Linux System Administration
- Apache Web Server Administration
- SSL/TLS Configuration
- Public Key Infrastructure
- Digital Certificates
- RSA Key Management
- Virtual Host Configuration
- Firewalld
- SELinux
- Network Troubleshooting
- Log Monitoring

## Author

Farhan Muntasir

## Lab Series

RHCSA Practice – Lab 68
