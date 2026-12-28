# RHCSA Lab 91 – Anonymous FTP Server Configuration

## Lab Overview

This lab demonstrates how to install, configure, secure, and manage an anonymous FTP server using VSFTPD on RHEL 9/10.

The FTP server allows remote users to download publicly available files without requiring individual user accounts.

## Lab Objectives

- Install the VSFTPD package.
- Configure anonymous FTP authentication.
- Allow anonymous file downloads.
- Prevent unauthorized uploads.
- Configure firewall rules.
- Configure SELinux file contexts.
- Enable automatic service startup.
- Verify local and remote FTP connectivity.
- Verify persistence after reboot.

## Lab Environment

| Component | Configuration |
|-----------|---------------|
| Operating System | RHEL 9/10 |
| Package | vsftpd |
| Service | vsftpd.service |
| Protocol | FTP |
| Control Port | TCP 21 |
| Configuration | /etc/vsftpd/vsftpd.conf |
| FTP Root | /var/ftp |
| Download Directory | /var/ftp/pub |
| Authentication | Anonymous |

## Step 1: Install VSFTPD

```bash
sudo dnf install -y vsftpd
rpm -q vsftpd
```

VSFTPD stands for Very Secure FTP Daemon.

It provides FTP server functionality on Linux systems.

## Step 2: Back Up the Configuration

```bash
sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.bak
```

Creating a backup allows administrators to restore the original configuration if necessary.

## Step 3: Configure Anonymous FTP

```bash
sudo vi /etc/vsftpd/vsftpd.conf
```

Modify the following settings without creating duplicate entries:

```ini
anonymous_enable=YES
local_enable=NO
write_enable=NO
anon_world_readable_only=YES
anon_upload_enable=NO
anon_mkdir_write_enable=NO
```

### Configuration Explanation

| Setting | Purpose |
|---------|---------|
| anonymous_enable=YES | Allows anonymous authentication |
| local_enable=NO | Disables local user authentication |
| write_enable=NO | Prevents FTP write operations |
| anon_world_readable_only=YES | Restricts anonymous downloads to publicly readable files |
| anon_upload_enable=NO | Prevents anonymous uploads |
| anon_mkdir_write_enable=NO | Prevents anonymous directory creation |

Save and exit using `:wq`.

## Step 4: Create a Downloadable File

```bash
sudo mkdir -p /var/ftp/pub
```

Create a test file:

```bash
echo "RHCSA Lab 91 - FTP Download Test" | sudo tee /var/ftp/pub/test.txt
```

Configure ownership and permissions:

```bash
sudo chown root:root /var/ftp/pub/test.txt
sudo chmod 644 /var/ftp/pub/test.txt
sudo chmod 755 /var/ftp/pub
```

### Permission Explanation

- 644: Owner can read and write; everyone else can read.
- 755: Owner has full directory access; everyone else can read and traverse.

## Step 5: Configure SELinux

```bash
sudo restorecon -Rv /var/ftp
ls -lZ /var/ftp/pub
getenforce
```

The restorecon command restores the default SELinux security contexts.

SELinux should remain in enforcing mode.

## Step 6: Start and Enable VSFTPD

```bash
sudo systemctl enable --now vsftpd
sudo systemctl restart vsftpd
```

### Command Explanation

- enable: Configures automatic startup at boot.
- --now: Starts the service immediately.
- restart: Applies the updated configuration.

## Step 7: Configure the Firewall

Identify the active firewall zone:

```bash
sudo firewall-cmd --get-active-zones
```

If the default zone applies to the lab interface:

```bash
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

The FTP service should appear in the allowed services.

If passive FTP connections fail, configure a restricted passive port range in VSFTPD and allow that range in the appropriate firewall zone.

## Step 8: Verify Service Status

```bash
systemctl status vsftpd
systemctl is-active vsftpd
systemctl is-enabled vsftpd
```

Expected output:

```text
active
enabled
```

Verify that FTP is listening on TCP port 21:

```bash
sudo ss -tlnp | grep ':21'
```

## Step 9: Test Anonymous FTP Locally

List available files:

```bash
curl ftp://localhost/pub/
```

Download the test file:

```bash
curl ftp://localhost/pub/test.txt -o /tmp/test.txt
```

Verify the downloaded file:

```bash
cat /tmp/test.txt
```

Expected output:

```text
RHCSA Lab 91 - FTP Download Test
```

## Step 10: Test Remote FTP Access

Find the FTP server IP address:

```bash
hostname -I
```

From another Linux system:

```bash
curl ftp://192.168.1.100/pub/test.txt
```

From Windows PowerShell:

```powershell
curl.exe ftp://192.168.1.100/pub/test.txt
```

Replace 192.168.1.100 with the actual FTP server IP address.

## Step 11: Verify Upload Restrictions

```bash
curl -T /tmp/test.txt ftp://localhost/pub/upload.txt
```

Expected result:

The server rejects the upload because anonymous write access is disabled.

## Step 12: Verify Persistence After Reboot

```bash
sudo reboot
```

After logging back in:

```bash
systemctl is-active vsftpd
systemctl is-enabled vsftpd
curl ftp://localhost/pub/test.txt
```

The FTP service should remain active and available after reboot.

## Troubleshooting

### Check Service Logs

```bash
sudo journalctl -u vsftpd -n 30
```

### Check Firewall Rules

```bash
sudo firewall-cmd --list-all
```

### Check SELinux Contexts

```bash
getenforce
ls -ldZ /var/ftp/pub
```

### Check FTP Configuration

```bash
grep -E '^(anonymous_enable|local_enable|write_enable)' /etc/vsftpd/vsftpd.conf
```

### Check Listening Ports

```bash
sudo ss -tlnp | grep ':21'
```

## Important Commands

| Command | Description |
|---------|-------------|
| dnf install vsftpd | Installs FTP server |
| systemctl start vsftpd | Starts FTP service |
| systemctl enable vsftpd | Enables automatic startup |
| systemctl restart vsftpd | Restarts FTP service |
| firewall-cmd | Manages firewall rules |
| restorecon | Restores SELinux contexts |
| chmod | Changes file permissions |
| chown | Changes file ownership |
| curl | Tests and downloads files |
| ss | Displays listening network ports |
| journalctl | Displays service logs |

## RHEL 6 vs. RHEL 9/10

| Task | RHEL 6 | RHEL 9/10 |
|------|--------|-----------|
| Package Management | yum | dnf |
| Start Service | service vsftpd start | systemctl start vsftpd |
| Enable Service | chkconfig vsftpd on | systemctl enable vsftpd |
| Firewall | iptables | firewalld |
| Network Verification | netstat | ss |

## Interview Questions and Answers

### 1. What is FTP?

File Transfer Protocol allows files to be transferred between network-connected systems.

### 2. What is VSFTPD?

Very Secure FTP Daemon is an FTP server implementation for Linux.

### 3. What port does FTP use?

FTP uses TCP port 21 for control connections, TCP port 20 for traditional active-mode data connections, and negotiated ports for passive-mode data connections.

### 4. What is anonymous FTP?

Anonymous FTP allows users to access publicly available files without requiring individual user accounts.

### 5. How do you enable anonymous FTP?

```ini
anonymous_enable=YES
```

### 6. How do you prevent anonymous uploads?

```ini
write_enable=NO
anon_upload_enable=NO
```

### 7. Where is the VSFTPD configuration file?

/etc/vsftpd/vsftpd.conf

### 8. How do you enable FTP after reboot?

```bash
sudo systemctl enable vsftpd
```

### 9. What is the difference between FTP and SFTP?

FTP transfers data without encryption by default. SFTP transfers files securely using SSH encryption.

### 10. What is the default anonymous FTP directory?

/var/ftp

### 11. Why is SELinux important for FTP?

SELinux provides mandatory access control and restricts unauthorized access to system resources.

### 12. How do you troubleshoot FTP service failures?

```bash
systemctl status vsftpd
sudo journalctl -u vsftpd
sudo firewall-cmd --list-all
sudo ss -tlnp
```

## Security Best Practices

- Keep SELinux in enforcing mode.
- Disable unnecessary write permissions.
- Restrict anonymous access to public files.
- Limit firewall exposure to authorized networks.
- Monitor FTP service logs.
- Use SFTP or HTTPS for sensitive file transfers.
- Never store confidential information in anonymous FTP directories.

## Skills Demonstrated

- Linux System Administration
- FTP Server Configuration
- VSFTPD Administration
- Systemd Service Management
- Firewall Configuration
- SELinux Administration
- Linux File Permissions
- Network Troubleshooting
- Anonymous Authentication
- Access Control
- Remote File Transfer
- Persistent Service Configuration

## Resume Bullet Point

- Deployed and configured a persistent VSFTPD server on RHEL Linux, implementing 6 access-control settings, firewall rules, SELinux security contexts, and local and remote file transfer validation.

## Conclusion

This lab demonstrates how to configure a persistent, read-only anonymous FTP server using modern Linux administration tools while maintaining firewall protection and SELinux enforcement.

Traditional FTP does not encrypt network traffic and should only be used for intentionally public files in controlled environments.

This lab modernizes a legacy RHEL practice question and does not establish FTP configuration as a current EX200 exam objective.

## Author

Farhan Muntasir

GitHub: https://github.com/farhan115
