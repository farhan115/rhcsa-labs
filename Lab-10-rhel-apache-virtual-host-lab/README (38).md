# RHEL Apache HTTP Server and Name-Based Virtual Host Lab

**Author:** Farhan Muntasir  
**Suggested repository name:** `rhel-apache-virtual-host-lab`  
**Environment:** Red Hat Enterprise Linux lab VM, Apache HTTP Server 2.4.62, HTTP on TCP port 80

## Objective

Configure Apache to serve a static home page at `http://station.domain40.example.com/`. Practice managing a systemd service, configuring a name-based virtual host, opening HTTP in firewalld, and diagnosing an HTTP error.

## Results

| Check | Observed result |
| --- | --- |
| Apache configuration syntax | `Syntax OK` |
| Apache startup and firewalld commands | Service enabled and firewall commands returned `success` |
| First local request | `403 Forbidden` while the expected index file was missing |
| Local request after creating the test page | `HTTP/1.1 200 OK` with `<h1>Apache lab is working</h1>` |
| Original exercise page | Pending a valid source URL for `example.html` |
| Client access through DNS or a hosts file | Still to verify from another machine |

## Setup and why each step matters

### 1. Install Apache

```bash
sudo dnf install -y httpd
```

`dnf` installs the `httpd` package. `-y` accepts the package installation prompt.

### 2. Configure the virtual host

```bash
sudo tee /etc/httpd/conf.d/station.conf > /dev/null <<'EOF'
<VirtualHost *:80>
    ServerName station.domain40.example.com
    DocumentRoot /var/www/html
</VirtualHost>
EOF

sudo apachectl configtest
```

- **`sudo tee`** writes the configuration with root privileges. `> /dev/null` suppresses the copy that `tee` normally prints.
- **`<<'EOF'`** passes the enclosed lines as literal input to `tee`.
- **`<VirtualHost *:80>`** defines a virtual host for HTTP requests on port 80. **`ServerName`** gives Apache the hostname to match. **`DocumentRoot`** identifies the directory containing the site files.
- **`apachectl configtest`** checks syntax before you apply the configuration. Continue after `Syntax OK`.

### 3. Start Apache and allow HTTP

```bash
sudo systemctl enable --now httpd
sudo systemctl reload httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

- **`enable --now`** starts the service and enables it at boot. **`reload`** applies the configuration if Apache was already running.
- With firewalld active, **`--permanent --add-service=http`** saves the HTTP allowance and **`--reload`** applies it. If the VM uses multiple zones, check `sudo firewall-cmd --get-active-zones` and apply the rule to the zone used by the client-facing interface.

### 4. Create a practice page

On a fresh lab VM, create `index.html` so Apache has a page to return for `/`.

```bash
printf '%s\n' '<h1>Apache lab is working</h1>' | sudo tee /var/www/html/index.html
sudo chmod 644 /var/www/html/index.html
sudo restorecon -v /var/www/html/index.html
```

**`chmod 644`** gives the owner read and write permissions and gives the group and others read permissions. **`restorecon -v`** applies the SELinux label expected at this path and reports any change. Apache can serve updated HTML immediately.

### 5. Verify the response

```bash
curl -i --resolve station.domain40.example.com:80:127.0.0.1 \
  http://station.domain40.example.com/
```

**`-i`** includes the HTTP response headers. **`--resolve`** directs this request to the VM's loopback address while preserving the requested hostname. The lab returned:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.62 (Red Hat Enterprise Linux)
Content-Type: text/html; charset=UTF-8

<h1>Apache lab is working</h1>
```

For client-side verification, map the hostname to the VM's reachable IP using DNS or the client's hosts file. From that client, run `curl -i http://station.domain40.example.com/` and check the status and body.

### 6. Install the supplied page when its URL is available

Enter the actual source URL at the prompt. Use `Ctrl+C` to exit if you only have the placeholder shown in the exercise.

```bash
(
  read -r -p 'Enter the full URL for example.html: ' page_url
  download_file=$(mktemp) || exit 1
  trap 'rm -f -- "$download_file"' EXIT
  curl --fail --show-error "$page_url" -o "$download_file" &&
    sudo install -m 644 "$download_file" /var/www/html/index.html &&
    sudo restorecon -v /var/www/html/index.html
)
```

`curl --fail` returns an error for HTTP failures such as 404. The `&&` chain installs the download only after a successful transfer. `mktemp` creates a unique temporary file, and the exit trap removes it. Rerun the local request and confirm that the response contains the supplied page.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `chmod` or `restorecon` reports “No such file or directory” | Use `ls -l /var/www/html/` to check whether `index.html` exists. Review the download output before retrying permissions or labeling. |
| `403 Forbidden` | Check that the index file exists, Apache can read it, and SELinux labels are correct with `ls -lZ /var/www/html/index.html`. Check `sudo tail -n 20 /var/log/httpd/error_log` for the specific denial. |
| `curl: (6) Could not resolve host: SOURCE_IP` | Replace the placeholder with the real hostname or IP of the source server. The destination Apache VM may have a different address. |
| Apache returns its default page | Confirm the index file and its contents and inspect loaded virtual hosts with `sudo apachectl -S`. |
| Local request works but a remote client fails | Check hostname resolution from the client, the VM network, and the active firewalld zone. Run `sudo ss -ltnp 'sport = :80'` to confirm Apache is listening. |

## Interview Q&A

1. **How did you diagnose the initial 403?**  
   The request reached Apache, and earlier commands showed that `index.html` was missing. I created an index page, applied its expected SELinux label, and repeated the same request. The response changed to `200 OK` with my page.

2. **How does Apache select a name-based virtual host?**  
   Apache selects the applicable IP and port, then uses the HTTP `Host` header to match `ServerName` or `ServerAlias`. If no name matches, Apache can serve the first virtual host for that address and port.

3. **What is the difference between DNS and `ServerName`?**  
   DNS tells the client which IP address to connect to. `ServerName` tells Apache which site configuration matches the hostname in the request.

4. **What did `curl --resolve` verify?**  
   It confirmed that Apache could serve the page locally when the request used the intended hostname. A client using normal name resolution needs a separate test.

5. **When do you reload Apache?**  
   After changing Apache configuration, run a syntax check and reload the service. Editing a static HTML file takes effect on the next request.

6. **Can a readable file still get a 403?**  
   Yes. Check parent-directory permissions, Apache access directives, and SELinux labels. Start with the Apache error log to narrow down the cause.

7. **Why did the exercise's download command fail in this lab?**  
   The URL used a placeholder for the source host. The supplied page needs a real reachable source URL. The local test page let me validate Apache while that dependency was pending.
