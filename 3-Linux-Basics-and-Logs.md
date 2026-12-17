# 🐧 Linux Commands for DevOps Engineers

A practical, production-focused reference to the Linux commands most commonly used by DevOps Engineers, SREs, and Linux System Administrators.

This repository is designed for **hands-on learning and technical interview preparation**. It explains what each command does, when to use it, and how it helps during real production incidents.

---

## 📚 Table of Contents

1. [Why Linux Matters in DevOps](#-why-linux-matters-in-devops)
2. [File and Directory Management](#1-file-and-directory-management)
3. [File Reading and Log Analysis](#2-file-reading-and-log-analysis)
4. [Process and Service Management](#3-process-and-service-management)
5. [CPU, Memory, and System Monitoring](#4-cpu-memory-and-system-monitoring)
6. [Disk and Filesystem Management](#5-disk-and-filesystem-management)
7. [Networking and Connectivity](#6-networking-and-connectivity)
8. [Users, Groups, and Permissions](#7-users-groups-and-permissions)
9. [Archive and Compression](#8-archive-and-compression)
10. [Package Management](#9-package-management)
11. [SSH and Remote File Transfer](#10-ssh-and-remote-file-transfer)
12. [Scheduling and Automation](#11-scheduling-and-automation)
13. [Environment Variables and Shell Utilities](#12-environment-variables-and-shell-utilities)
14. [Docker and Kubernetes Troubleshooting](#13-docker-and-kubernetes-troubleshooting)
15. [Production Troubleshooting Scenario](#-production-troubleshooting-scenario)
16. [Top 25 Commands to Master](#-top-25-commands-to-master)
17. [Hands-on Labs](#-hands-on-labs)
18. [Safety Notes](#-safety-notes)

---

## 🎯 Why Linux Matters in DevOps

Linux is the foundation of many production workloads. Applications, CI/CD runners, containers, Kubernetes worker nodes, databases, and cloud virtual machines commonly run on Linux.

Imagine this incident:

> A Jenkins pipeline deploys a Java application. A few minutes later, users report that the application is unavailable. The server has high CPU usage, the disk is almost full, and the application log contains errors.

A DevOps Engineer uses Linux commands to:

- 🔍 Check server health and running processes.
- 🚨 Find CPU, memory, disk, and inode problems.
- 📄 Inspect application and system logs.
- 🌐 Troubleshoot DNS, ports, routes, and connectivity.
- 🔒 Verify user access, ownership, and permissions.
- 🚀 Validate services and deployments.

The goal is not to memorize hundreds of commands. The goal is to use the right command to find evidence, identify the root cause, and safely restore service.

---

## 📚 Series Navigation

- [Part 1 – Linux Basics and Log Management](README-01-Linux-Basics-and-Logs.md)
- [Part 2 – Processes, Services, and System Resources](README-02-Processes-and-System.md)
- [Part 3 – Networking, Access, and Administration](README-03-Networking-and-Security.md)
- [Part 4 – Automation, Containers, and Production Troubleshooting](README-04-Automation-and-Production.md)

---

# Part 1 – Linux Basics and Log Management



## 1. File and Directory Management

| Command | What it does | Example |
|---|---|---|
| `pwd` | Prints the current directory | `pwd` |
| `ls` | Lists files and directories | `ls -lah` |
| `cd` | Changes directory | `cd /var/log` |
| `mkdir` | Creates a directory | `mkdir project` |
| `touch` | Creates an empty file or updates its timestamp | `touch app.log` |
| `cp` | Copies files or directories | `cp app.conf app.conf.bak` |
| `mv` | Moves or renames files | `mv old.txt new.txt` |
| `rm` | Removes files | `rm app.log` |
| `rmdir` | Removes an empty directory | `rmdir old-folder` |
| `find` | Searches for files and directories | `find /var/log -name "*.log"` |
| `tree` | Displays a directory tree (if installed) | `tree /opt/app` |

### Practical example: Prepare an application directory

```bash
sudo mkdir -p /opt/myapp/{releases,logs,backup}
cd /opt/myapp
pwd
ls -lah
```

**Why this matters:** Deployment automation often creates directories for application releases, logs, and backups.

---

---

**Continue:** See the next part in the [series navigation](README-04-Automation-and-Production.md).
