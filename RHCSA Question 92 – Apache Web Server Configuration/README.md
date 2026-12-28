# RHCSA Lab 92 - Apache Web Server Configuration

## Lab Overview

This lab demonstrates how to install, configure, and manage
an Apache HTTP web server on RHEL Linux.

The objective is to download a webpage from a remote server,
deploy it as the default webpage, and ensure the Apache
service remains operational after a system reboot.

## Lab Objectives

- Install Apache HTTP Server.
- Download and deploy an HTML webpage.
- Configure file ownership and permissions.
- Restore SELinux security contexts.
- Configure HTTP firewall access.
- Enable Apache to start automatically at boot.
- Verify web server functionality.

## Environment

- Operating System: RHEL 9/10
- Web Server: Apache HTTP Server
- Service: httpd
- Protocol: HTTP
- Port: TCP 80
- Document Root: /var/www/html

## Step 1: Install Required Packages

```bash
sudo dnf install -y httpd wget
```

Installs Apache and the wget download utility.

## Step 2: Download the Webpage

```bash
sudo wget http://instructor.example.com/pub/server1.html \
-O /var/www/html/index.html
```

Replace server1 with the assigned station number.

If the instructor server is unavailable, create a test page:

```bash
echo '<h1>RHCSA Lab 92 - Apache Web Server</h1>' \
| sudo tee /var/www/html/index.html
```

## Step 3: Configure File Permissions

```bash
sudo chown root:root /var/www/html/index.html
sudo chmod 644 /var/www/html/index.html
```

Ensures root owns the webpage and Apache can read it.

## Step 4: Configure SELinux Context

```bash
sudo restorecon -Rv /var/www/html
ls -lZ /var/www/html/index.html
```

Expected SELinux type:

```text
httpd_sys_content_t
```

## Step 5: Start and Enable Apache

```bash
sudo systemctl enable --now httpd
```

Starts Apache immediately and enables automatic startup
after reboot.

## Step 6: Configure Firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

Allows incoming HTTP traffic on TCP port 80.

This assumes the lab interface uses the default firewall zone.

## Step 7: Verify Apache Configuration

```bash
sudo apachectl configtest
systemctl is-active httpd
systemctl is-enabled httpd
sudo ss -tlnp | grep ':80'
```

Expected service results:

- Syntax OK
- active
- enabled
- TCP port 80 listening

## Step 8: Test Web Server

```bash
curl http://localhost
hostname -I
```

Access the server from a remote browser using:

```text
http://SERVER-IP
```

## Step 9: Verify Persistence

```bash
sudo reboot
```

After reboot:

```bash
systemctl is-active httpd
systemctl is-enabled httpd
curl http://localhost
```

## Troubleshooting Commands

```bash
systemctl status httpd
sudo journalctl -u httpd -n 30
sudo apachectl configtest
sudo tail /var/log/httpd/error_log
sudo firewall-cmd --list-all
getenforce
```

## Skills Demonstrated

- Linux system administration
- Apache web server deployment
- DNF package management
- Systemd service management
- Firewall configuration
- SELinux security management
- HTTP network troubleshooting
- Persistent service configuration

## Interview Questions and Answers

### 1. What is Apache?

Apache is an open-source HTTP web server used to deliver
web content to clients.

### 2. What is the default Apache document root?

/var/www/html

### 3. Which ports are used by HTTP and HTTPS?

HTTP uses TCP 80 and HTTPS uses TCP 443.

### 4. How do you enable Apache permanently?

systemctl enable --now httpd

### 5. What is the main Apache configuration file?

/etc/httpd/conf/httpd.conf

### 6. Why is restorecon used?

It restores the default SELinux security context.

### 7. How do you verify Apache configuration syntax?

apachectl configtest

## Resume Bullet Point

- Deployed and configured an Apache HTTP server on RHEL
  Linux through 9 implementation and validation steps,
  including systemd, SELinux, firewall configuration,
  webpage deployment, and persistent service management.

## Conclusion

This lab provides hands-on practice in deploying, securing,
managing, and troubleshooting an Apache web server in a
Linux enterprise environment.

## Author

Farhan Muntasir
