# RHCSA Lab 63 – Centralized Rsyslog Server

## Overview

This lab demonstrates centralized log management
using Rsyslog on Red Hat Enterprise Linux.

The objective is to configure a central logging
server capable of receiving logs from remote
Linux systems.

## Lab Environment

- Operating System: RHEL 9/10
- Central Log Server: 192.168.1.100
- Client Server: 192.168.1.101
- Logging Service: Rsyslog
- Protocols: TCP and UDP
- Port: 514

## Objectives

- Install and configure Rsyslog.
- Enable remote TCP and UDP logging.
- Configure persistent firewall rules.
- Forward logs from a remote client.
- Generate and verify test log messages.
- Understand centralized log storage.

## Server Configuration

```bash
sudo dnf install -y rsyslog
sudo systemctl enable --now rsyslog
sudo vi /etc/rsyslog.d/10-remote.conf
```

Add the following configuration:

```text
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
```

Validate and restart:

```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
```

## Firewall Configuration

Use the appropriate active firewall zone.

```bash
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --reload
```

## Client Configuration

```bash
sudo dnf install -y rsyslog
sudo systemctl enable --now rsyslog
sudo vi /etc/rsyslog.d/90-forward.conf
```

Add:

```text
*.* @@192.168.1.100:514
```

Validate and restart:

```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
```

## Generate Test Logs

```bash
logger -t RHCSA-LAB63 "Remote logging test"
```

## Verification

Execute on the central log server:

```bash
sudo ss -tulnp | grep ':514'
sudo firewall-cmd --list-ports
sudo grep "RHCSA-LAB63" /var/log/messages
```

## Expected Results

- Rsyslog runs automatically at system startup.
- TCP and UDP port 514 accept remote logs.
- Firewall configuration persists after reboot.
- Remote client messages appear on the server.
- Centralized log monitoring is operational.

## Security Considerations

- Restrict incoming traffic to authorized clients.
- Use TLS encryption in production environments.
- Configure log rotation and retention policies.
- Protect log files from unauthorized modification.
- Monitor available storage capacity.

## Skills Practiced

- Linux System Administration
- Centralized Logging
- Rsyslog Administration
- TCP/IP Networking
- Firewalld Configuration
- Systemd Service Management
- Security Monitoring
- Log Analysis and Troubleshooting

## Author

Farhan Muntasir

## Lab Series

RHCSA EX200 – Lab 63
