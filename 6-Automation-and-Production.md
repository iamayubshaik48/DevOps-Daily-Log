# 🐧 Linux Commands for DevOps Engineers

## 📚 Series Navigation

- [Part 1 – Linux Basics and Log Management](README-01-Linux-Basics-and-Logs.md)
- [Part 2 – Processes, Services, and System Resources](README-02-Processes-and-System.md)
- [Part 3 – Networking, Access, and Administration](README-03-Networking-and-Security.md)
- [Part 4 – Automation, Containers, and Production Troubleshooting](README-04-Automation-and-Production.md)

---

# Part 4 – Automation, Containers, and Production Troubleshooting

## 9. Package Management

Package commands depend on the Linux distribution.

| Task | RHEL / Rocky / AlmaLinux | Ubuntu / Debian |
|---|---|---|
| Refresh package metadata | `sudo dnf makecache` | `sudo apt update` |
| Install a package | `sudo dnf install nginx` | `sudo apt install nginx` |
| Upgrade packages | `sudo dnf upgrade` | `sudo apt upgrade` |
| Remove a package | `sudo dnf remove nginx` | `sudo apt remove nginx` |
| Search packages | `dnf search nginx` | `apt search nginx` |
| Query installed package | `rpm -qi nginx` | `dpkg -s nginx` |

### Example: Install and start Nginx on Ubuntu

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

On RHEL-family distributions, use the appropriate `dnf` commands and repository configuration.

---

## 10. SSH and Remote File Transfer

| Command | What it does | Example |
|---|---|---|
| `ssh` | Connects to a remote server | `ssh user@192.168.1.100` |
| `scp` | Copies files over SSH | `scp app.jar user@server:/opt/app/` |
| `rsync` | Synchronizes files and directories | `rsync -av ./app/ user@server:/opt/app/` |
| `ssh-keygen` | Generates SSH keys | `ssh-keygen -t ed25519` |
| `ssh-copy-id` | Installs a public key on a remote account | `ssh-copy-id user@server` |

### Examples

```bash
# Connect to a remote server
ssh ubuntu@192.168.1.100

# Connect using a private key
ssh -i ~/.ssh/devops-key.pem ubuntu@server-ip

# Copy an application artifact
scp application.jar ubuntu@server-ip:/opt/app/

# Synchronize a directory
rsync -avz ./app/ ubuntu@server-ip:/opt/app/
```

**Security tip:** Protect private keys with appropriate permissions, use approved key-management practices, and avoid sharing private keys between users.

---

## 11. Scheduling and Automation

| Command | What it does | Example |
|---|---|---|
| `crontab -e` | Edits the current user's cron jobs | `crontab -e` |
| `crontab -l` | Lists cron jobs | `crontab -l` |
| `at` | Schedules a one-time command (if installed) | `at 23:00` |
| `watch` | Repeats a command at intervals | `watch -n 5 df -h` |
| `sleep` | Pauses for a specified duration | `sleep 10` |

### Example: Schedule a daily backup

Open the crontab:

```bash
crontab -e
```

Add this entry to run a script every day at midnight:

```cron
0 0 * * * /opt/scripts/backup.sh
```

Check disk usage every five seconds:

```bash
watch -n 5 df -h
```

**Production tip:** Cron jobs should use absolute paths, have clear logging, handle failures, and be tested under the same user account that will run them.

---

## 12. Environment Variables and Shell Utilities

| Command | What it does | Example |
|---|---|---|
| `echo` | Prints text or variable values | `echo "$APP_ENV"` |
| `export` | Exports a variable to child processes | `export APP_ENV=production` |
| `env` | Displays environment variables or runs with a modified environment | `env` |
| `printenv` | Prints environment variables | `printenv APP_ENV` |
| `which` | Finds a command in `PATH` | `which java` |
| `whereis` | Locates binary, source, and manual files | `whereis nginx` |
| `history` | Displays shell command history | `history` |
| `alias` | Defines a command shortcut | `alias ll='ls -lah'` |
| `source` | Reads a script into the current shell | `source ~/.bashrc` |
| `bash` | Starts Bash or runs a Bash script | `bash script.sh` |

### Example: Set an application environment

```bash
export APP_ENV=production
echo "$APP_ENV"
```

Check Java:

```bash
which java
java -version
```

Avoid putting credentials or secrets directly into shell history or source-controlled scripts.

---

---

## 🚨 Production Troubleshooting Scenario

### Incident: Internal application is unavailable

Imagine a semiconductor engineering team uses an internal application. After a deployment, users report that the application is not responding.

The DevOps Engineer investigates in a structured way.

### Step 1: Check overall server health

```bash
uptime
top
free -h
```

**Question:** Is the server under CPU or memory pressure?

### Step 2: Check disk and inode usage

```bash
df -h
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
```

**Question:** Is the filesystem full, or have inodes been exhausted?

### Step 3: Check the application process

```bash
pgrep -a java
ps aux | grep '[j]ava'
```

**Question:** Is the application process running?

### Step 4: Check application logs

```bash
tail -n 100 /var/log/myapp/application.log
grep -iE 'error|exception|fatal' /var/log/myapp/application.log
```

**Question:** Does the log reveal an application error or dependency failure?

### Step 5: Check the application port

```bash
sudo ss -ltnp | grep ':8080'
curl -v http://127.0.0.1:8080
```

**Question:** Is the application listening, and can the local server reach it?

### Step 6: Check service status and logs

```bash
sudo systemctl status myapp
sudo journalctl -u myapp -n 100 --no-pager
```

**Question:** Did systemd report a failed start, crash, or restart loop?

### Step 7: Apply a controlled fix and validate

After identifying the root cause:

1. Record the evidence and affected services.
2. Follow the incident and change-management process.
3. Apply the smallest safe corrective action.
4. Restart only if required and approved.
5. Validate health checks, logs, ports, and user access.
6. Document the root cause and preventive action.

**Senior-level lesson:** Do not restart production services blindly. Diagnose first, understand impact, preserve evidence, and validate after recovery.

---

## ⭐ Top 25 Linux Commands to Master

| # | Command | Why it matters |
|---:|---|---|
| 1 | `ls -lah` | Inspect files and permissions |
| 2 | `cd` | Navigate directories |
| 3 | `pwd` | Confirm current location |
| 4 | `find` | Locate files |
| 5 | `grep` | Search logs and configuration |
| 6 | `tail -f` | Follow live logs |
| 7 | `cat` | Read configuration files |
| 8 | `vi` / `vim` | Edit files |
| 9 | `ps aux` | Inspect processes |
| 10 | `top` | Monitor processes and resources |
| 11 | `free -h` | Check memory |
| 12 | `df -h` | Check filesystem capacity |
| 13 | `du -sh` | Check directory size |
| 14 | `uptime` | Check load averages |
| 15 | `systemctl` | Manage services |
| 16 | `journalctl` | Investigate service logs |
| 17 | `ss -tulnp` | Inspect listening sockets |
| 18 | `curl` | Test HTTP services and APIs |
| 19 | `ping` | Test ICMP reachability |
| 20 | `ip addr` | Inspect network addresses |
| 21 | `chmod` | Manage permissions |
| 22 | `chown` | Manage ownership |
| 23 | `ssh` | Connect to remote systems |
| 24 | `scp` | Transfer files securely |
| 25 | `tar` | Archive and extract files |

---

## 🧪 Hands-on Labs

Complete these labs in a Linux virtual machine or a disposable test environment.

| Lab | Task | Commands to practice |
|---|---|---|
| 1 | Explore the filesystem | `pwd`, `ls`, `cd`, `find` |
| 2 | Create an application directory structure | `mkdir`, `touch`, `cp`, `mv` |
| 3 | Search an application log for errors | `grep`, `tail`, `less`, `wc` |
| 4 | Inspect running processes | `ps`, `pgrep`, `top` |
| 5 | Check system health | `uptime`, `free`, `vmstat` |
| 6 | Investigate disk usage | `df`, `du`, `find` |
| 7 | Inspect network connectivity | `ip`, `ss`, `curl`, `dig`, `nc` |
| 8 | Practice file permissions | `chmod`, `chown`, `id` |
| 9 | Create and extract a backup | `tar`, `gzip` |
| 10 | Schedule a test task | `crontab`, `watch` |
| 11 | Connect to a test VM | `ssh`, `scp`, `rsync` |
| 12 | Troubleshoot a container | `docker ps`, `docker logs`, `docker stats` |

### Suggested practice project: Linux Production Troubleshooting Lab

**Objective:** Build a repeatable checklist for investigating a Linux-hosted application.

**Tasks:**

1. Create a test application directory under `/opt/myapp`.
2. Create a sample application log.
3. Add sample `INFO`, `WARN`, and `ERROR` entries.
4. Search for errors using `grep`.
5. Monitor new log entries using `tail -f`.
6. Check CPU, memory, disk, and inode usage.
7. Start a test web service and inspect its listening port.
8. Test the service using `curl`.
9. Create a compressed backup of the test directory.
10. Write a short incident report describing the evidence and resolution.

**Deliverable:** A GitHub repository containing your commands, screenshots or terminal output, troubleshooting notes, and incident report.

---

## 🔒 Safety Notes

- Practice destructive commands in a disposable VM or test environment first.
- Read a command's manual with `man <command>` before using unfamiliar options.
- Use `sudo` only when required and authorized.
- Avoid `rm -rf`, `kill -9`, and broad permission changes unless you fully understand the impact.
- Never expose passwords, API tokens, private keys, or production secrets in Git.
- Check the target host, namespace, and environment before running production commands.
- Follow your organization's change-management and incident-response procedures.

---

## 📖 Useful References

- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Linux man-pages Project](https://www.kernel.org/doc/man-pages/)
- [systemd Documentation](https://www.freedesktop.org/wiki/Software/systemd/)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Red Hat Enterprise Linux Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)

---

## 🎤 Interview Preparation: How to Explain Your Linux Skills

**Question: Which Linux commands do you use regularly as a DevOps Engineer?**

Sample answer:

"I regularly use Linux commands for server administration, application deployment, monitoring, and troubleshooting. For example, I use `top` and `free -h` to investigate CPU and memory utilization, `df -h` and `du` to identify disk usage, and `tail` and `grep` to analyze application logs. I use `systemctl` and `journalctl` to manage and troubleshoot services, while `ss`, `curl`, and `dig` help me investigate network and application connectivity. I also use SSH, SCP, permissions commands, and shell scripts as part of deployment and automation activities."

**Remember:** In an interview, explain the problem you were solving, the command you selected, what the output told you, and how you validated the fix.

---

## 🚀 Keep Learning

A strong DevOps Engineer does more than execute commands. They understand Linux processes, filesystems, networking, permissions, system performance, automation, and production reliability.

**Learn → Practice → Troubleshoot → Automate → Document.**

Happy Learning! 🐧
