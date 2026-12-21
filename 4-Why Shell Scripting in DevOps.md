# 🐚 Shell Scripting for DevOps Engineers

## 1. What is Shell Scripting?

Shell scripting is writing multiple Linux commands inside a file to automate repetitive tasks.

Instead of executing commands manually, we write them in a script and execute them together.

### Real-world example

Imagine you are a DevOps engineer managing 100 Linux servers. You need to check server health, monitor CPU and memory, check disk utilization, restart failed services, deploy applications, and take backups.

Performing these tasks manually takes time.

**Solution:** Use Shell Scripting to automate these activities.

---

## 2. What is a Shell?

A shell is an interface between the user and the Linux operating system. It accepts commands, interprets them, and requests the operating system to execute them.

### Types of shells

| Shell | Description |
|---|---|
| Bash | Commonly used for DevOps automation |
| sh | Basic Unix/POSIX shell |
| Zsh | Interactive shell |
| Ksh | Korn shell |
| Fish | User-friendly interactive shell |

**For DevOps engineers, start with Bash.**

---

## 3. Programming Languages and Formats Used in DevOps

| Language / Format | Main usage |
|---|---|
| Bash / Shell | Linux and server automation |
| Python | API, cloud, and complex automation |
| YAML | Ansible, Kubernetes, and CI/CD configuration |
| Groovy | Jenkins pipelines |
| HCL | Terraform infrastructure |
| Go | Cloud-native tools and Kubernetes ecosystem |

### Bash / Shell scripting
- Linux administration
- Server automation
- Application deployment
- Log monitoring
- Backup automation

### Python
- API automation
- AWS and cloud automation
- Resource management
- Monitoring automation
- Data processing

### YAML
- Ansible playbooks
- Kubernetes manifests
- CI/CD pipeline configuration

> YAML is a data serialization language, not a general-purpose programming language.

### Groovy
- Jenkins pipelines
- CI/CD automation
- Build and deployment workflows

### HCL
- Terraform infrastructure
- Infrastructure as Code (IaC)
- Cloud resource provisioning

### Go
- Cloud-native applications
- Kubernetes ecosystem
- Command-line tools

---

## 4. Why is Shell Scripting Important in DevOps?

Shell scripting helps automate repetitive operational tasks.

Common use cases:

1. Linux server administration
2. Application deployment
3. Server health monitoring
4. Log file monitoring
5. Automated backups
6. Disk space monitoring
7. Service management
8. CI/CD pipeline automation
9. Infrastructure configuration
10. Troubleshooting and incident response

---

## 5. Practical Shell Scripting Examples

### Example 1: Your first shell script

Create a file:

```bash
vi hello.sh
```

Add:

```bash
#!/bin/bash

echo "Hello DevOps Engineer!"
echo "Welcome to Shell Scripting"
```

Execute:

```bash
chmod +x hello.sh
./hello.sh
```

### Example 2: Variables

```bash
#!/bin/bash

NAME="DevOps Engineer"

echo "Welcome $NAME"
```

### Example 3: If/else condition

```bash
#!/bin/bash

DISK=85

if [ "$DISK" -gt 80 ]; then
    echo "WARNING: Disk usage is high"
else
    echo "Disk usage is normal"
fi
```

### Example 4: For loop

```bash
#!/bin/bash

for server in server1 server2 server3
do
    echo "Checking $server"
done
```

### Example 5: While loop

```bash
#!/bin/bash

COUNT=1

while [ "$COUNT" -le 5 ]
do
    echo "Number: $COUNT"
    COUNT=$((COUNT + 1))
done
```

### Example 6: Functions

```bash
#!/bin/bash

welcome() {
    echo "Welcome to DevOps Automation"
}

welcome
```

---

## 6. Real-World DevOps Automation Projects

### Project 1: Linux server health monitoring

Create `healthcheck.sh`:

```bash
#!/bin/bash

echo "===== SERVER HEALTH CHECK ====="

echo "Hostname:"
hostname

echo "CPU and load:"
uptime

echo "Memory:"
free -h

echo "Disk:"
df -h

echo "Failed services:"
systemctl --failed

echo "Health check completed"
```

Run:

```bash
bash healthcheck.sh
```

**Benefits:** Faster troubleshooting, reduced manual work, and better server visibility.

### Project 2: Disk space monitoring

Create `disk_check.sh`:

```bash
#!/bin/bash

THRESHOLD=90
USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: Root filesystem usage is ${USAGE}%"
else
    echo "Root filesystem usage is ${USAGE}% - normal"
fi
```

**Benefits:** Helps identify high disk utilization before it causes a disk-full incident.

### Project 3: Application deployment example

This example assumes that a systemd service named `myapp` exists and that `app.jar` is in the current directory.

```bash
#!/bin/bash

set -euo pipefail

APP_NAME="myapp"
JAR_FILE="app.jar"
TARGET_DIR="/opt/myapp"

if [ ! -f "$JAR_FILE" ]; then
    echo "ERROR: $JAR_FILE not found"
    exit 1
fi

echo "Stopping application..."
sudo systemctl stop "$APP_NAME"

echo "Deploying application..."
sudo install -D -m 0644 "$JAR_FILE" "$TARGET_DIR/app.jar"

echo "Starting application..."
sudo systemctl start "$APP_NAME"

echo "Checking application status..."
sudo systemctl is-active --quiet "$APP_NAME" \
    && echo "Application is running" \
    || { echo "Application failed to start"; exit 1; }
```

**Benefits:** Repeatable deployments and reduced manual errors.

> Production deployments should also include application-level health checks, versioned releases, rollback, logging, and appropriate permissions. Test scripts in a non-production environment first.

---

## 7. Shell Scripting with Jenkins

Jenkins can execute shell commands in pipeline stages.

Example `Jenkinsfile`:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh 'bash deploy.sh'
            }
        }
    }
}
```

Explanation:

- `sh` executes shell commands on the Jenkins agent.
- `mvn clean package` builds the Java application.
- `bash deploy.sh` runs the deployment script.

**Real-world scenario:** Jenkins can build and deploy an application when developers push new code, subject to the pipeline's configured triggers and approvals.

---

## 8. Important Shell Commands

| Command | Purpose |
|---|---|
| `echo` | Display output |
| `read` | Accept user input |
| `pwd` | Show current directory |
| `ls` | List files |
| `mkdir` | Create a directory |
| `touch` | Create a file |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `grep` | Search text |
| `awk` | Process structured text |
| `sed` | Transform text |
| `chmod` | Change permissions |
| `ps` | View processes |
| `df` | Check filesystem usage |
| `free` | Check memory |
| `systemctl` | Manage systemd services |
| `curl` | Make HTTP requests |
| `find` | Search for files |

---

## 9. Shell Scripting Learning Roadmap

| Level | Topics |
|---|---|
| Beginner | Variables, `echo`, `read` |
| Beginner | If/else conditions |
| Beginner | For and while loops |
| Intermediate | Functions and arguments |
| Intermediate | File handling |
| Intermediate | `grep`, `awk`, and `sed` |
| Intermediate | Process management |
| Advanced | Error handling and exit codes |
| Advanced | Log monitoring |
| Production | Deployment automation |
| Production | Backup and monitoring automation |

---

## 10. Hands-on Portfolio Projects

Use this checklist to track your progress:

- [ ] Create Linux users automatically.
- [ ] Monitor CPU and memory usage.
- [ ] Check disk utilization and generate alerts.
- [ ] Automatically back up important files.
- [ ] Find and archive old log files safely.
- [ ] Monitor application services.
- [ ] Install and configure Nginx.
- [ ] Deploy a Java application using Bash.
- [ ] Monitor application logs for errors.
- [ ] Build a complete server health monitoring system.

---

## 11. Recommended DevOps Learning Order

1. Linux commands
2. Bash scripting
3. Git and GitHub
4. Python automation
5. YAML
6. Jenkins and Groovy
7. Ansible
8. Terraform and HCL
9. Docker and Kubernetes
10. Production automation projects

---

## 12. Interview Questions

### Q1. What is Shell Scripting?

Shell scripting is a method of automating command-line tasks by writing commands inside a script file.

### Q2. Why do DevOps engineers use Shell Scripting?

To automate deployments, backups, monitoring, server configuration, and repetitive operational tasks.

### Q3. What is the difference between Bash and Python?

Bash is especially useful for Linux command execution and system administration. Python is often better suited to complex automation, APIs, and data processing.

### Q4. What is a shebang?

A shebang identifies the interpreter used to execute a script.

```bash
#!/bin/bash
```

### Q5. What is the difference between `sh` and Bash?

`sh` generally refers to a POSIX-compatible shell interface, while Bash provides additional features. A script using Bash-specific syntax should be run with Bash.

---

## 13. Final Takeaway

| Technology | Remember |
|---|---|
| Bash | Linux automation |
| Python | Complex automation |
| YAML | Configuration and workflows |
| HCL | Terraform infrastructure |
| Groovy | Jenkins pipelines |
| Go | Cloud-native tools |

**Recommendation:** Start with Linux commands, master Bash scripting, and then learn Python.

The goal is not just to write scripts. The goal is to solve real production problems through automation.

### 🚀 Become a better DevOps engineer by automating everything that can be automated!
