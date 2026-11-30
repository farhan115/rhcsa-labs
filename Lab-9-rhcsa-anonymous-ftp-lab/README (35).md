# RHCSA Lab — Anonymous FTP and DNF Repositories

## Practice question

Install an FTP server and verify that an anonymous client can download a file from `/var/ftp/pub`. Configure DNF to use the package repository provided by the lab.

## Worked answer

This RHEL 9.6 home lab installed `vsftpd` from an existing enabled repository, verified an anonymous download over loopback, and validated two local DNF repositories from the mounted RHEL ISO. The original exercise specifies an existing remote file server. Its repository URL was unavailable, so the remote repository step was unverified.

## 1. Install the FTP server

```bash
sudo dnf install -y vsftpd
rpm -q vsftpd
```

`dnf install` resolves and installs the FTP server package. `rpm -q` reports the installed version. The lab installed `vsftpd-3.0.5-6.el9.x86_64`.

## 2. Configure read-only anonymous access

```bash
sudo vi /etc/vsftpd/vsftpd.conf
```

Update the existing settings so each appears once.

```ini
anonymous_enable=YES
local_enable=NO
write_enable=NO
```

| Setting | Purpose |
| --- | --- |
| `anonymous_enable=YES` | Allows anonymous FTP sessions. |
| `local_enable=NO` | Disables FTP login for local system accounts. |
| `write_enable=NO` | Disables FTP writes, including uploads. |

## 3. Create a test file and start the service

```bash
echo 'Anonymous FTP download test' | sudo tee /var/ftp/pub/test.txt
sudo chmod 644 /var/ftp/pub/test.txt
sudo restorecon -v /var/ftp/pub/test.txt
sudo systemctl enable vsftpd
sudo systemctl restart vsftpd
```

`tee` writes the sample file with administrator privileges. Mode `644` gives the owner write access and allows reads by the anonymous FTP process. `restorecon` applies the default SELinux context for the path. `systemctl enable` configures startup at boot, and `restart` applies the configuration to the running service.

## 4. Verify an anonymous download

```bash
curl --fail --user 'anonymous:lab@example.test' \
  ftp://127.0.0.1/pub/test.txt
```

The anonymous FTP root maps to `/var/ftp`, so the client requests `/pub/test.txt`. The response below confirmed that the local client retrieved the file.

```text
Anonymous FTP download test
```

## 5. Configure and verify the ISO repositories

Locate the mounted repository metadata.

```bash
find /mnt /run/media -name repomd.xml 2>/dev/null
sudo vi /etc/yum.repos.d/lab.repo
```

Each `baseurl` points to the directory containing `repodata/`. Update the paths if the ISO is mounted elsewhere. For the remote-file-server version, use the repository URLs and trusted signing key supplied by the lab provider.

```ini
[lab-baseos]
name=RHEL 9.6 ISO BaseOS
baseurl=file:///run/media/farhan/RHEL-9-6-0-BaseOS-x86_64/BaseOS/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[lab-appstream]
name=RHEL 9.6 ISO AppStream
baseurl=file:///run/media/farhan/RHEL-9-6-0-BaseOS-x86_64/AppStream/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

`enabled=1` makes each repository available to DNF while the ISO is mounted. `gpgcheck=1` enables package signature verification, and `gpgkey` points to the Red Hat signing key.

```bash
sudo dnf --disablerepo='*' \
  --enablerepo=lab-baseos --enablerepo=lab-appstream makecache
```

This command limits metadata retrieval to the two ISO repositories. DNF listed both repositories and reported `Metadata cache created`, confirming metadata access.

## Practice and troubleshooting Q&A

**Why did `cd /etc/yum.repos.d/lab.repo` fail?**  
`lab.repo` is a file. Open it with an editor or use `cd /etc/yum.repos.d` to enter its parent directory.

**What does the subscription warning mean?**  
The VM reported that it was unregistered. In this run, DNF still read both repositories from the mounted ISO and created the cache.

**What if DNF cannot find `repomd.xml`?**  
Check that the ISO is still mounted. Confirm each `baseurl` points to the parent of `repodata/` and matches the path and capitalization shown by `find`.

**What if the FTP service is active but the download fails?**  
Check that the URL starts at `/pub/`, anonymous access is enabled, and the file is readable. Use `sudo journalctl -u vsftpd -b` to review service logs.

**What does the loopback download verify?**  
It verifies anonymous authentication and file transfer within the VM. To verify access from a second host, repeat the download from that host using the server’s lab IP.

## References

- [Red Hat Enterprise Linux 9 — Managing software with DNF](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/htmlsingle/managing_software_with_the_dnf_tool/index)
- [Red Hat Enterprise Linux 9 — Securing networks](https://docs.redhat.com/en-us/documentation/red_hat_enterprise_linux/9/html/securing_networks/)
