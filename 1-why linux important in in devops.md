# Linux-Based DevOps Project: Deploy and Monitor Nginx on Ubuntu

A beginner-friendly, production-minded hands-on project to learn the Linux skills used in DevOps and SRE work.

## 1. Project overview

In this project, you will provision an Ubuntu Linux machine, connect over SSH, install Nginx, deploy a simple web page, manage permissions, inspect system health, troubleshoot a failure, and automate a basic service-health check with Bash.

### What you will practise

- Linux server administration
- SSH access
- Package installation
- Nginx service management
- File ownership and permissions
- CPU, memory, disk, process, and log inspection
- Basic incident troubleshooting
- Bash scripting

## 2. Architecture

```text
Your workstation
      |
      | SSH
      v
Ubuntu Linux VM
      |
      +-- systemd manages Nginx
      |
      +-- Nginx serves /var/www/html/index.html
      |
      +-- Logs: /var/log/nginx/
      |
      +-- Health-check script: /usr/local/bin/check-nginx.sh
      |
      v
Browser --> http://<VM-IP>
```

## 3. Prerequisites

- A computer with VirtualBox, VMware, or another virtualization platform; alternatively, an Ubuntu cloud VM.
- Ubuntu Server 22.04 LTS or 24.04 LTS.
- A user account with `sudo` privileges.
- Network access to install packages.
- For remote access, SSH connectivity to the VM.

> **Security note:** Do not expose SSH or the web server publicly without understanding firewall rules and access controls. Prefer a private network for a local lab.

## 4. Create and connect to the Ubuntu server

Find the server IP address:

```bash
ip addr
```

Connect from your workstation:

```bash
ssh <username>@<server-ip>
```

Confirm the operating system and kernel:

```bash
cat /etc/os-release
uname -r
hostnamectl
```

Update package metadata and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

## 5. Install and start Nginx

```bash
sudo apt install nginx -y
sudo systemctl enable --now nginx
```

Check service status:

```bash
sudo systemctl status nginx
```

Check whether Nginx is listening on HTTP port 80:

```bash
sudo ss -tulpn | grep ':80'
```

From your workstation, open:

```text
http://<server-ip>
```

If the page does not load, check the VM network mode and firewall rules before changing configuration.

## 6. Deploy a simple web page

Create a basic page:

```bash
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Linux DevOps Lab</title>
</head>
<body>
  <h1>Hello from Ubuntu and Nginx!</h1>
  <p>This page was deployed as part of my Linux DevOps project.</p>
</body>
</html>
EOF
```

Validate the response locally on the server:

```bash
curl -I http://localhost
curl http://localhost
```

Check the web root permissions:

```bash
ls -ld /var/www/html
ls -l /var/www/html
```

For this static page, keep ownership and permissions restrictive but readable by the Nginx worker. Avoid using `chmod 777`.

## 7. Learn Linux service and system commands

```bash
# Start, stop, restart, and reload Nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx

# Enable or disable startup at boot
sudo systemctl enable nginx
sudo systemctl disable nginx

# View service logs
sudo journalctl -u nginx -n 100 --no-pager
```

## 8. Monitor server health

Run these commands and record the output in your project notes:

```bash
# CPU, load, and running processes
uptime
top
ps aux --sort=-%cpu | head

# Memory
free -h

# Disk space and directory usage
df -h
sudo du -sh /var/log/nginx

# Listening ports and network sockets
sudo ss -tulpn

# Recent system messages
sudo journalctl -p warning -n 50 --no-pager
```

Interpret the output rather than just running the commands. For example, `df -h` reports filesystem capacity, while `du` reports the space used by a directory.

## 9. Troubleshooting exercise

### Scenario: The website is unavailable

Use this sequence to investigate:

1. Check whether Nginx is running:

   ```bash
   sudo systemctl status nginx
   ```

2. Check the configuration syntax:

   ```bash
   sudo nginx -t
   ```

3. Check whether port 80 is listening:

   ```bash
   sudo ss -tulpn | grep ':80'
   ```

4. Test locally:

   ```bash
   curl -v http://localhost
   ```

5. Inspect Nginx logs:

   ```bash
   sudo tail -n 100 /var/log/nginx/error.log
   sudo tail -n 100 /var/log/nginx/access.log
   ```

6. Check firewall status:

   ```bash
   sudo ufw status verbose
   ```

If UFW is enabled and you intend to allow HTTP in this lab, add a narrowly scoped rule:

```bash
sudo ufw allow 80/tcp
```

Do not disable the firewall as a troubleshooting shortcut. In a cloud environment, also check the VM's security group or network firewall.

### Controlled failure drill

Back up the page, temporarily rename it, and observe the result:

```bash
sudo cp /var/www/html/index.html /var/www/html/index.html.bak
sudo mv /var/www/html/index.html /var/www/html/index.html.disabled
curl -i http://localhost
```

Restore the page:

```bash
sudo mv /var/www/html/index.html.disabled /var/www/html/index.html
curl -i http://localhost
```

Record the symptom, evidence, root cause, fix, and prevention step. Do not perform this drill on a production server.

## 10. Create a Bash health-check script

Create the script:

```bash
sudo tee /usr/local/bin/check-nginx.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -u

SERVICE="nginx"

if systemctl is-active --quiet "$SERVICE"; then
  echo "OK: $SERVICE is running"
  exit 0
else
  echo "CRITICAL: $SERVICE is not running"
  systemctl status "$SERVICE" --no-pager
  exit 1
fi
EOF
```

Set safe permissions and run it:

```bash
sudo chmod 750 /usr/local/bin/check-nginx.sh
sudo /usr/local/bin/check-nginx.sh
```

Expected healthy output:

```text
OK: nginx is running
```

The script reports service health; it does not automatically restart the service. In production, alerting and remediation should be designed with appropriate safeguards.

## 11. Suggested repository structure

```text
linux-nginx-devops-lab/
├── README.md
├── scripts/
│   └── check-nginx.sh
├── docs/
│   ├── architecture.md
│   ├── troubleshooting.md
│   └── evidence/
└── screenshots/
    ├── nginx-status.png
    ├── browser-homepage.png
    └── health-check.png
```

You can move the health-check script into `scripts/` in your Git repository and keep the deployment notes and evidence alongside it.

## 12. Git: publish your project

On your workstation, create a repository and add your project files:

```bash
git init
git add README.md scripts/ docs/ screenshots/
git commit -m "Add Linux Nginx DevOps lab"
git branch -M main
git remote add origin <your-repository-url>
git push -u origin main
```

Replace `<your-repository-url>` with your own Git remote URL. Do not commit passwords, private keys, tokens, or sensitive server details.

## 13. Completion checklist

- [ ] Ubuntu VM created and reachable over SSH
- [ ] OS and kernel information collected
- [ ] Nginx installed and enabled at boot
- [ ] Custom HTML page deployed
- [ ] Page verified using `curl` and a browser
- [ ] Service, process, memory, disk, and network commands practised
- [ ] Nginx logs inspected
- [ ] Controlled failure reproduced and recovered
- [ ] Bash health-check script created and tested
- [ ] Project documented and pushed to Git

## 14. What to add for a stronger portfolio

After completing the base lab, consider these extensions:

1. Configure HTTPS with a trusted certificate for a domain you control.
2. Manage Nginx configuration with Ansible.
3. Build a CI pipeline to lint and deploy the static website.
4. Export metrics and create an infrastructure dashboard.
5. Add log rotation and disk-usage alerting.
6. Write a short incident report with timeline, root cause, recovery, and preventive actions.

## 15. Interview explanation

"I built a Linux-based Nginx deployment lab on Ubuntu. I connected to the server over SSH, installed and managed Nginx with systemd, deployed a static web page, checked file permissions, and verified the service using curl. I practised Linux troubleshooting using process, memory, disk, network, and log commands. I also created a Bash health-check script and documented a controlled failure and recovery. This project helped me understand the Linux administration and troubleshooting tasks that support DevOps and SRE operations."

---

**Project status:** Learning lab. Test changes in a non-production environment first.
