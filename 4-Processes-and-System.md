# 🐧 Linux Commands for DevOps Engineers

## 📚 Series Navigation

- [Part 1 – Linux Basics and Log Management](README-01-Linux-Basics-and-Logs.md)
- [Part 2 – Processes, Services, and System Resources](README-02-Processes-and-System.md)
- [Part 3 – Networking, Access, and Administration](README-03-Networking-and-Security.md)
- [Part 4 – Automation, Containers, and Production Troubleshooting](README-04-Automation-and-Production.md)

---

# Part 2 – Processes, Services, and System Resources

## 2. File Reading and Log Analysis

Log analysis is one of the most common Linux tasks in DevOps and SRE work.

| Command | What it does | Example |
|---|---|---|
| `cat` | Prints file contents | `cat config.yml` |
| `less` | Reads large files interactively | `less application.log` |
| `head` | Shows the first lines | `head -n 20 app.log` |
| `tail` | Shows the last lines | `tail -n 100 app.log` |
| `tail -f` | Follows a log as it grows | `tail -f app.log` |
| `grep` | Searches for matching text | `grep -i "error" app.log` |
| `wc` | Counts lines, words, or bytes | `wc -l app.log` |
| `sort` | Sorts lines | `sort names.txt` |
| `uniq` | Filters adjacent duplicate lines | `sort names.txt \| uniq` |
| `cut` | Extracts delimited fields | `cut -d: -f1 /etc/passwd` |
| `awk` | Processes text by fields and patterns | `awk '{print $1}' access.log` |
| `sed` | Transforms text streams | `sed 's/dev/prod/g' file.txt` |

### Production example: Find application errors

```bash
# Watch new log entries
tail -f /var/log/myapp/application.log

# Search for errors (case-insensitive)
grep -i "error" /var/log/myapp/application.log

# Search for Java exceptions
grep -i "exception" /var/log/myapp/application.log

# Review the latest 100 lines
tail -n 100 /var/log/myapp/application.log
```

### Useful log combinations

```bash
# Count error lines
grep -i "error" application.log | wc -l

# Find the most common HTTP status codes in a typical access log
awk '{print $9}' access.log | sort | uniq -c | sort -nr

# Search logs for a request or correlation ID
grep "request-id-123" application.log
```

**Production tip:** Prefer `less`, `grep`, and targeted searches for large logs instead of opening huge files in an editor.

---

## 3. Process and Service Management

Applications run as processes. Linux services are commonly managed by `systemd` on modern distributions.

| Command | What it does | Example |
|---|---|---|
| `ps aux` | Lists processes | `ps aux` |
| `top` | Live process and resource view | `top` |
| `htop` | Interactive process viewer (if installed) | `htop` |
| `pgrep` | Finds processes by name or pattern | `pgrep -a java` |
| `pidof` | Finds a program's process ID | `pidof nginx` |
| `kill` | Sends a signal to a process | `kill 1234` |
| `jobs` | Lists jobs in the current shell | `jobs` |
| `bg` | Resumes a stopped job in the background | `bg %1` |
| `fg` | Brings a shell job to the foreground | `fg %1` |
| `nohup` | Runs a command immune to terminal hangup | `nohup ./start.sh &` |
| `systemctl` | Manages systemd services | `systemctl status nginx` |
| `journalctl` | Reads systemd journal logs | `journalctl -u nginx` |

### Practical service commands

```bash
# Check service status
sudo systemctl status nginx

# Start, stop, or restart a service
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx

# Enable service at boot
sudo systemctl enable nginx

# View recent service logs
sudo journalctl -u nginx -n 100 --no-pager

# Follow service logs
sudo journalctl -u nginx -f
```

### Production example: Investigate a Java process

```bash
pgrep -a java
ps -p <PID> -o pid,ppid,%cpu,%mem,etime,cmd
top
```

Replace `<PID>` with the actual process ID.

**Important:** Do not use `kill -9` as the first option. Try a normal termination signal and follow the application's recovery procedure. A forced kill can prevent graceful shutdown and cleanup.

---

## 4. CPU, Memory, and System Monitoring

| Command | What it does | Example |
|---|---|---|
| `uptime` | Shows uptime and load averages | `uptime` |
| `top` | Shows live CPU and memory usage | `top` |
| `free -h` | Shows memory and swap usage | `free -h` |
| `lscpu` | Shows CPU architecture and topology | `lscpu` |
| `nproc` | Shows available processing units | `nproc` |
| `vmstat` | Shows memory, process, and system statistics | `vmstat 1` |
| `iostat` | Shows CPU and disk I/O statistics (sysstat package) | `iostat -xz 1` |
| `mpstat` | Shows CPU statistics (sysstat package) | `mpstat -P ALL 1` |
| `sar` | Reports historical system activity (sysstat package) | `sar -u 1 5` |
| `dmesg` | Displays kernel ring-buffer messages | `sudo dmesg -T \| tail -50` |
| `uname` | Shows kernel/system information | `uname -a` |
| `hostname` | Shows or sets the system hostname | `hostname` |
| `date` | Shows the system date and time | `date` |

### Production example: Investigate high CPU or memory

```bash
uptime
top
free -h
vmstat 1
```

For more detailed CPU and storage investigation, if `sysstat` is installed:

```bash
mpstat -P ALL 1
iostat -xz 1
```

**How to explain in an interview:**

"I start with `uptime` and `top` to understand system load and identify resource-heavy processes. I use `free -h` for memory and `iostat` for storage I/O. I correlate these results with application and system logs before deciding on a fix."

**Remember:** Load average is not the same as CPU percentage. Interpret it in the context of the machine's CPU capacity and workload.

---

---

**Continue:** See the next part in the [series navigation](README-04-Automation-and-Production.md).
