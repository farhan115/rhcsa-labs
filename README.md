# RHCSA Day 2 Practice – User, Permissions, SELinux

## System Info
- OS: Red Hat Enterprise Linux 9
- Hostname: server2.lab.local
- Virtualization: VirtualBox

## Tasks Completed
- Configured static IP using nmcli
- Created users and groups
- Configured shared directory with setgid
- Verified group-based access
- Verified SELinux enforcing mode
- Used sudo for administrative tasks

## Commands Used

### Networking
nmcli con show  
nmcli con mod enp0s3 ipv4.method manual ipv4.addresses 192.168.1.50/24  
nmcli con down enp0s3  
nmcli con up enp0s3  

### Users & Groups
groupadd devops  
useradd -G devops john  
passwd john  

### Permissions
mkdir /shared  
chown root:devops /shared  
chmod 2770 /shared  

### SELinux
getenforce  
ls -Z /shared  
restorecon -Rv /shared  

## Notes
- Root access handled via sudo
- SELinux was not disabled
- Permissions tested using non-root user
## Verification
- Verified user access using non-root account
- Verified SELinux enforcing mode
- Verified network connectivity after gateway correction
- Successfully pushed lab to GitHub
