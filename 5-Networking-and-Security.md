# 🐧 Linux Commands for DevOps Engineers

## 📚 Series Navigation

- [Part 1 – Linux Basics and Log Management](README-01-Linux-Basics-and-Logs.md)
- [Part 2 – Processes, Services, and System Resources](README-02-Processes-and-System.md)
- [Part 3 – Networking, Access, and Administration](README-03-Networking-and-Security.md)
- [Part 4 – Automation, Containers, and Production Troubleshooting](README-04-Automation-and-Production.md)

---

# Part 3 – Networking, Access, and Administration

## 5. Disk and Filesystem Management

| Command | What it does | Example |
|---|---|---|
| `df -h` | Shows filesystem space in readable units | `df -h` |
| `df -i` | Shows inode utilization | `df -i` |
| `du -sh` | Shows total directory size | `du -sh /var/log` |
| `du -ah` | Shows file and directory sizes | `du -ah /var/log` |
| `lsblk` | Lists block devices | `lsblk` |
| `blkid` | Shows block-device filesystem metadata | `sudo blkid` |
| `findmnt` | Shows mounted filesystems | `findmnt` |
| `mount` | Shows or mounts filesystems | `mount` |
| `umount` | Unmounts a filesystem | `sudo umount /mnt/data` |
| `fdisk -l` | Lists partition tables (where supported) | `sudo fdisk -l` |

### Production example: Jenkins agent has run out of disk space

```bash
# Check filesystem capacity
df -h

# Check inode capacity
df -i

# Find large directories under /var
sudo du -xhd1 /var 2>/dev/null | sort -h

# Find files larger than 500 MB
sudo find /var/log -type f -size +500M -print
```

**Important distinction:**

- Disk space measures how much storage capacity is available.
- Inodes track filesystem objects such as files and directories.
- A filesystem can run out of inodes even when some disk space remains.

Do not delete production logs or files blindly. Confirm ownership, retention requirements, and whether the files are actively used. Prefer approved log rotation and cleanup policies.

---

## 6. Networking and Connectivity

Networking commands help investigate DNS failures, connection timeouts, routing problems, and unavailable application ports.

| Command | What it does | Example |
|---|---|---|
| `ip addr` | Shows network interfaces and IP addresses | `ip addr` |
| `ip route` | Shows routing table | `ip route` |
| `ping` | Tests ICMP reachability | `ping -c 4 example.com` |
| `curl` | Makes HTTP/API requests | `curl -I https://example.com` |
| `wget` | Downloads content | `wget https://example.com/file` |
| `ss` | Shows sockets and listening ports | `sudo ss -tulnp` |
| `nslookup` | Performs DNS queries | `nslookup example.com` |
| `dig` | Provides detailed DNS query output | `dig example.com` |
| `traceroute` | Traces the network path (if installed) | `traceroute example.com` |
| `nc` | Tests TCP/UDP connections | `nc -zv server.example.com 8080` |
| `hostname -I` | Prints configured IP addresses | `hostname -I` |

### Production example: Application is not reachable on port 8080

```bash
# Check whether a process is listening on port 8080
sudo ss -ltnp | grep ':8080'

# Test the application locally
curl -v http://127.0.0.1:8080

# Test TCP connectivity to a remote host
nc -zv 192.168.1.10 8080

# Check DNS resolution
dig example.com

# Check routes
ip route
```

### A useful troubleshooting order

1. Is the application process running?
2. Is the expected port listening?
3. Does a local request work?
4. Does DNS resolve to the expected address?
5. Can the client reach the server and port?
6. Are host firewalls, cloud security rules, proxies, or load balancers blocking traffic?

**Note:** A failed `ping` does not always mean a server is down. ICMP may be blocked while the application port remains reachable.

---

## 7. Users, Groups, and Permissions

Linux permissions help protect application files, deployment scripts, secrets, and system resources.

| Command | What it does | Example |
|---|---|---|
| `whoami` | Shows the current username | `whoami` |
| `id` | Shows user and group IDs | `id` |
| `who` | Shows logged-in users | `who` |
| `useradd` | Creates a user | `sudo useradd devops` |
| `passwd` | Changes a user's password | `sudo passwd devops` |
| `usermod` | Modifies a user account | `sudo usermod -aG docker devops` |
| `userdel` | Deletes a user account | `sudo userdel devops` |
| `groupadd` | Creates a group | `sudo groupadd developers` |
| `chmod` | Changes file permissions | `chmod 750 deploy.sh` |
| `chown` | Changes file ownership | `sudo chown app:app app.log` |
| `sudo` | Runs an authorized command with elevated privileges | `sudo systemctl status nginx` |

### Understand Linux permissions

Example:

```bash
ls -l deploy.sh
```

Possible output:

```text
-rwxr-x--- 1 app deploy 1200 Dec 17 10:00 deploy.sh
```

The permission sections are:

- Owner: `rwx` — read, write, execute.
- Group: `r-x` — read and execute.
- Others: `---` — no permissions.

### Common permission examples

```bash
# Owner can read, write, and execute; group can read and execute
chmod 750 deploy.sh

# Owner can read and write; group and others can read
chmod 644 app.conf

# Change file ownership
sudo chown app:app app.log

# Check user and group membership
id app
```

**Security best practice:** Follow least privilege. Avoid `chmod 777` as a routine fix. Do not expose private keys, passwords, or tokens in scripts, logs, or Git repositories.

---

## 8. Archive and Compression

| Command | What it does | Example |
|---|---|---|
| `tar -cvf` | Creates a tar archive | `tar -cvf backup.tar app/` |
| `tar -xvf` | Extracts a tar archive | `tar -xvf backup.tar` |
| `tar -czvf` | Creates a gzip-compressed tar archive | `tar -czvf app.tar.gz app/` |
| `tar -xzvf` | Extracts a gzip-compressed tar archive | `tar -xzvf app.tar.gz` |
| `gzip` | Compresses a file | `gzip app.log` |
| `gunzip` | Decompresses a gzip file | `gunzip app.log.gz` |
| `zip` | Creates a ZIP archive | `zip -r backup.zip app/` |
| `unzip` | Extracts a ZIP archive | `unzip backup.zip` |

### Example: Create an application backup

```bash
sudo tar -czvf myapp-backup.tar.gz /opt/myapp
```

List archive contents without extracting:

```bash
tar -tzvf myapp-backup.tar.gz
```

---

---

**Continue:** See the next part in the [series navigation](README-04-Automation-and-Production.md).
