# RHCSA Lab 90 – NTP and Chrony Configuration

## Lab Overview

This lab demonstrates how to configure persistent Network Time Protocol (NTP) synchronization using Chrony on RHEL 9/10.

Accurate time synchronization is essential for authentication, security auditing, Kerberos, Active Directory, certificate validation, and enterprise infrastructure.

## Lab Objectives

- Install the Chrony package.
- Configure the NTP server.
- Enable automatic time synchronization.
- Configure the service to start at boot.
- Verify NTP connectivity and synchronization.
- Ensure configuration persists after reboot.

## Lab Environment

| Component | Configuration |
|-----------|---------------|
| Operating System | RHEL 9/10 |
| NTP Server | 192.168.0.254 |
| Service | chronyd |
| Protocol | NTP |
| Port | UDP 123 |
| Configuration File | /etc/chrony.conf |

## Step 1: Install Chrony

```bash
sudo dnf install -y chrony
```

Chrony is the modern NTP implementation used by RHEL.

## Step 2: Check Current Time Settings

```bash
timedatectl
```

Displays the system time, time zone, and synchronization status.

## Step 3: Configure the NTP Server

```bash
sudo vi /etc/chrony.conf
```

Add the following configuration:

```ini
server 192.168.0.254 iburst
```

Comment out existing server or pool entries if only the specified server should be used.

### Configuration Explanation

- `server`: Specifies the NTP server.
- `192.168.0.254`: IP address of the NTP server.
- `iburst`: Accelerates initial time synchronization.

Save and exit using `:wq`.

## Step 4: Enable and Start Chrony

```bash
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
```

### Command Explanation

- `enable`: Configures the service to start automatically at boot.
- `--now`: Starts the service immediately.
- `restart`: Reloads the updated configuration.

## Step 5: Verify Service Status

```bash
systemctl status chronyd
systemctl is-enabled chronyd
```

Expected service status:

```text
Active: active (running)
```

Expected boot configuration:

```text
enabled
```

## Step 6: Verify NTP Sources

```bash
chronyc sources -v
```

Example successful output:

```text
MS Name/IP address     Stratum Poll Reach
=========================================
^* 192.168.0.254             2    6   377
```

| Symbol | Meaning |
|--------|---------|
| ^* | Selected NTP server |
| ^+ | Acceptable additional source |
| ^- | Source not selected |
| ^? | Unreachable or insufficient measurements |
| 377 | Eight successful polling responses |

## Step 7: Verify Clock Synchronization

```bash
chronyc tracking
timedatectl
```

Expected result after synchronization:

```text
System clock synchronized: yes
NTP service: active
```

## Step 8: Verify Persistence

Reboot the lab system:

```bash
sudo reboot
```

After logging back in:

```bash
systemctl is-enabled chronyd
systemctl is-active chronyd
chronyc sources -v
timedatectl
```

Verify that the service starts automatically and synchronization resumes.

## Alternative Home Lab Configuration

If the provided NTP server is unavailable in the home lab, use a public NTP pool instead.

```bash
sudo vi /etc/chrony.conf
```

Configure:

```ini
pool pool.ntp.org iburst
```

Restart and verify:

```bash
sudo systemctl restart chronyd
chronyc sources -v
chronyc tracking
```

Internet connectivity and DNS resolution are required for this alternative.

## Troubleshooting

### Check Network Connectivity

```bash
ip route
ping -c 4 192.168.0.254
```

A successful ping confirms basic IP connectivity but does not prove that NTP is available.

### Check Chrony Logs

```bash
sudo journalctl -u chronyd -n 30
```

### Check NTP Sources

```bash
chronyc sources -v
chronyc activity
```

### Check Configuration

```bash
grep -E '^(server|pool)' /etc/chrony.conf
```

## Important Commands

| Command | Description |
|---------|-------------|
| timedatectl | Displays system time settings |
| chronyc sources -v | Displays NTP sources |
| chronyc tracking | Displays synchronization details |
| chronyc activity | Displays source activity |
| chronyc makestep | Immediately corrects clock offset |
| systemctl status chronyd | Checks service status |
| journalctl -u chronyd | Displays service logs |

## RHEL 6 vs. RHEL 9/10

| Task | RHEL 6 | RHEL 9/10 |
|------|--------|-----------|
| NTP Service | ntpd | chronyd |
| Configuration | /etc/ntp.conf | /etc/chrony.conf |
| Service Management | service | systemctl |
| Boot Configuration | chkconfig | systemctl enable |
| Verification | ntpq -p | chronyc sources -v |

## Interview Questions and Answers

### 1. What is NTP?

Network Time Protocol synchronizes system clocks across network-connected devices.

### 2. What port does NTP use?

UDP port 123.

### 3. What is Chrony?

Chrony is an NTP implementation that synchronizes system clocks with network time sources.

### 4. What is the Chrony configuration file?

/etc/chrony.conf

### 5. What does iburst do?

It accelerates initial synchronization by sending a burst of NTP requests.

### 6. What is NTP stratum?

Stratum represents the distance from a reference clock in the NTP hierarchy.

### 7. How do you verify successful synchronization?

```bash
chronyc tracking
chronyc sources -v
timedatectl
```

### 8. Why is NTP important for IAM?

Accurate time supports Kerberos authentication, certificate validation, security auditing, and authentication log correlation.

### 9. Does an NTP client require an inbound firewall rule?

Normally, no. An ordinary NTP client requires connectivity to the remote NTP server on UDP port 123.

### 10. How do you make Chrony persistent after reboot?

```bash
sudo systemctl enable chronyd
```

## Skills Demonstrated

- Linux System Administration
- Network Time Protocol (NTP)
- Chrony Configuration
- Systemd Service Management
- Network Troubleshooting
- Persistent Service Configuration
- Identity and Access Management
- Security Log Correlation
- Enterprise Infrastructure Management
- RHCSA EX200 Preparation

## Resume Bullet Point

- Configured persistent NTP synchronization using Chrony on RHEL Linux, validating time sources, service availability, and clock synchronization to support secure authentication and enterprise logging.

## Conclusion

This lab demonstrates how to configure, manage, troubleshoot, and verify persistent NTP time synchronization using Chrony on modern Red Hat Enterprise Linux systems.

The original RHEL 6 graphical configuration method has been replaced with modern RHEL 9/10 command-line administration.

## Author

Farhan Muntasir

GitHub: https://github.com/farhan115
