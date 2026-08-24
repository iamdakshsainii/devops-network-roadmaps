---
title: "Linux for Cloud Engineers"
slug: "linux-cloud-engineering"
tags: "LINUX,CLOUD,SSH,BASH,EC2"
description: "Master Linux fundamentals for cloud infrastructure - filesystem, processes, SSH, permissions, systemd, and shell scripting on EC2 and cloud servers."
primaryKeyword: "linux for cloud engineers"
---

## Understanding the Linux Filesystem for Cloud Servers

You SSH into a new EC2 instance at 3 AM. The application is down. You need to find logs, check configs, kill a runaway process, and restart a service - all without a GUI, all in under five minutes. This is daily life for a cloud engineer, and it starts with knowing where everything lives on the Linux filesystem.

Every Linux server you will ever touch in cloud - whether it is an Ubuntu EC2 instance, a container base image, or a GCP VM - uses the same directory structure. Learning it once means you are never lost.

    /
    ├── etc/          configs for all installed services
    ├── var/log/      application and system logs live here
    ├── home/         user home directories
    ├── opt/          third-party software installs
    ├── tmp/          temporary files (cleared on reboot)
    ├── proc/         virtual filesystem - live process info
    ├── usr/          installed programs and libraries
    └── root/         root user's home directory

### The directories you will use every day

`/etc/` holds configuration for everything - nginx configs live at `/etc/nginx/nginx.conf`, SSH config at `/etc/ssh/sshd_config`, systemd unit files at `/etc/systemd/system/`. When something is misconfigured, check here first.

`/var/log/` is your troubleshooting home base. Application logs, auth logs, kernel messages - they all land somewhere under `/var/log/`. On Ubuntu, `/var/log/syslog` has general system events. On Amazon Linux, it is `/var/log/messages`.

`/proc/` is a virtual filesystem - the kernel writes live process and system information here in real time. No files are stored on disk. Running `cat /proc/meminfo` shows current RAM usage without any tools installed.

### Navigating with confidence

```bash
## Show where you are right now
pwd

## List files with sizes in human-readable format
ls -lh /etc/nginx/

## Show disk usage for all directories under /var
du -sh /var/*

## Find a file by name anywhere on the system
find /etc -name "*.conf" -type f

## Show the last 50 lines of a log file as new lines arrive
tail -f -n 50 /var/log/nginx/access.log
```

> 📌 **Remember:** Cloud instances boot without a GUI. Every action happens over SSH in a terminal. Invest in learning the filesystem layout - it pays back every incident you ever debug.

---

## Managing Processes and Services with systemd

A junior engineer on a Zerodha SRE team once restarted a failing service with `kill -9` and then manually ran the binary in a terminal. The process died the moment they logged out. The right tool is `systemctl` - it manages services that start on boot, restart on failure, and stay running independently of your SSH session.

**systemd** is the init system on every modern Linux distro. It starts services in parallel at boot, tracks their state, and manages restart policies. Every cloud service you run - your app, nginx, PostgreSQL, the AWS SSM agent - runs as a systemd unit.

### Checking and controlling services

```bash
## Check if nginx is running and see its recent logs
systemctl status nginx

## Start, stop, restart a service
systemctl start nginx
systemctl stop nginx
systemctl restart nginx

## Enable service to auto-start on boot
systemctl enable nginx

## Disable auto-start (useful for one-off tools)
systemctl disable nginx

## Reload config without restarting (nginx-specific)
systemctl reload nginx
```

> **Note:** `restart` kills the process and starts fresh - there is a brief downtime. `reload` sends a signal to re-read config without dropping connections. Use `reload` for nginx config changes in production.

### Writing a systemd unit file for your app

When you deploy a Node.js or Python app on an EC2 instance without Docker, systemd is what keeps it running. Create a unit file at `/etc/systemd/system/myapp.service`:

```text
[Unit]
Description=Razorpay Webhook Processor
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/node /opt/myapp/server.js
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
## Reload systemd to pick up the new unit file
systemctl daemon-reload

## Start and enable the new service
systemctl enable --now myapp

## Confirm it started correctly
systemctl status myapp
```

> **Note:** `Restart=on-failure` means systemd will restart the process automatically if it crashes. `RestartSec=5` waits 5 seconds before restarting - prevents a crash loop from hammering resources.

### Reading system logs with journald

```bash
## See all logs for a service (most recent first with -r)
journalctl -u nginx -r

## Follow live logs from a service
journalctl -u myapp -f

## See logs from the last boot only
journalctl -b

## Filter by time range
journalctl -u nginx --since "2026-08-13 00:00" --until "2026-08-13 12:00"

## See kernel messages (network issues, OOM kills)
journalctl -k
```

> 🔴 **Common Mistake:** Engineers look in `/var/log/` first for everything. But when a service is managed by systemd, its logs go to the journal by default - not to a file. Always check `journalctl -u servicename` first.

---

## Controlling File Permissions and Ownership

An EC2 instance was compromised because a junior engineer ran their application as `root` and the app's config file had `chmod 777` permissions. Anyone who got RCE into the app had full root access. Understanding permissions is not optional for cloud engineers - it is a security requirement.

Linux permissions have three components for each file: **owner**, **group**, and **others** (everyone else). Each can have **read (r=4)**, **write (w=2)**, and **execute (x=1)** permissions.

### Reading permission strings

```bash
ls -la /opt/myapp/config.json
## -rw-r----- 1 ubuntu www-data 1.2K Aug 13 09:15 config.json
```

Breaking down `-rw-r-----`:
* First `-` means it is a file (d = directory, l = symlink)
* `rw-` - owner (ubuntu) can read and write
* `r--` - group (www-data) can only read
* `---` - others have no access at all

### Setting permissions correctly

```bash
## Give owner full access, group read-only, others nothing
chmod 640 config.json

## Make a script executable by its owner
chmod 750 deploy.sh

## Change owner to ubuntu, group to www-data
chown ubuntu:www-data config.json

## Recursively change ownership of an entire directory
chown -R ubuntu:ubuntu /opt/myapp/

## Find world-writable files (security audit)
find /opt -perm -o+w -type f
```

> ⚠️ **Security:** Never use `chmod 777` on production files. It grants full read/write/execute to everyone on the system. If your app runs as `ubuntu`, the config only needs to be readable by `ubuntu`. Use `640` (owner read/write, group read, others nothing) for config files with secrets.

### Using sudo safely

Cloud instances use `sudo` for privileged operations - the `ubuntu` or `ec2-user` account is not root but can escalate temporarily.

```bash
## Run a command as root
sudo systemctl restart nginx

## Open a root shell (avoid this pattern)
sudo -i

## Check what the current user can sudo without a password
sudo -l

## Run as a specific user (e.g., the app user)
sudo -u appuser /opt/myapp/health-check.sh
```

> 📌 **Remember:** The AWS EC2 default users (`ubuntu` on Ubuntu AMIs, `ec2-user` on Amazon Linux) have passwordless sudo access. Lock down the sudoers file in production and create dedicated service accounts for your applications.

---

## Connecting and Working Over SSH

Every cloud engineer connects to servers via SSH. Understanding SSH deeply - not just copy-pasting the `ssh` command - is what separates engineers who get locked out from those who never do.

**SSH (Secure Shell)** uses asymmetric key cryptography. Your private key stays on your machine. The public key is stored on the server in `~/.ssh/authorized_keys`. The server challenges your client to prove it has the private key without ever sending it over the network.

### SSH key management

```bash
## Generate an Ed25519 key pair (stronger than RSA-2048 for new keys)
ssh-keygen -t ed25519 -C "daksh@razorpay.com" -f ~/.ssh/razorpay-prod

## Connect using a specific key file
ssh -i ~/.ssh/razorpay-prod ubuntu@13.235.100.50

## Add key to SSH agent so you don't type passphrase every time
eval $(ssh-agent)
ssh-add ~/.ssh/razorpay-prod

## Copy your public key to a server
ssh-copy-id -i ~/.ssh/razorpay-prod.pub ubuntu@13.235.100.50
```

### SSH config file - stop typing long commands

Create `~/.ssh/config` to give servers short aliases:

```text
Host prod-app
    HostName 13.235.100.50
    User ubuntu
    IdentityFile ~/.ssh/razorpay-prod
    Port 22
    ServerAliveInterval 60

Host bastion
    HostName 52.66.10.20
    User ec2-user
    IdentityFile ~/.ssh/bastion-key
```

```bash
## Now connect with just:
ssh prod-app

## Proxy through a bastion host to reach a private subnet server
ssh -J bastion ubuntu@10.0.1.50
```

> **Note:** The `-J` flag (ProxyJump) connects to the first host and tunnels through it to reach the second. This is how you reach EC2 instances in private subnets - you never expose them directly to the internet.

### Secure copy and port forwarding

```bash
## Copy a file from local to remote server
scp -i ~/.ssh/razorpay-prod ./config.json ubuntu@13.235.100.50:/opt/myapp/

## Copy a directory recursively from remote to local
scp -r -i ~/.ssh/razorpay-prod ubuntu@13.235.100.50:/opt/myapp/logs/ ./

## Forward local port 8080 to remote port 3000 (useful for testing)
ssh -L 8080:localhost:3000 prod-app

## Dynamic SOCKS proxy through remote (tunnel all traffic)
ssh -D 1080 bastion
```

> 🔴 **Common Mistake:** Storing private keys in `/tmp/` or checking them into git. Private keys must live in `~/.ssh/` with permissions `600`. A private key with world-readable permissions (644) will cause SSH to refuse to use it.

---

## Managing Packages and Installing Software

Cloud instances start with a minimal OS. You install everything you need. Knowing your package manager - and avoiding common pitfalls - determines whether your instance is reproducible or a snowflake.

### Ubuntu and Debian (apt)

```bash
## Update package index - always do this first
apt update

## Install a package
apt install -y nginx

## Install multiple packages at once
apt install -y git curl jq unzip python3-pip

## Remove a package and its config files
apt purge nginx

## Search for a package by keyword
apt search "load balancer"

## See installed version of a package
apt show nginx | grep Version

## Clean up downloaded package files
apt autoremove && apt clean
```

### Amazon Linux and RHEL (yum / dnf)

```bash
## Update all packages
yum update -y

## Install a package
yum install -y nginx

## Search for packages
yum search nginx

## List installed packages
yum list installed

## Install epel (extra packages for enterprise linux)
yum install -y epel-release
```

> 📌 **Remember:** In production, never run `apt upgrade -y` blindly on a running system - it can update the kernel or critical libraries and break your app. Pin versions in Dockerfiles and Ansible playbooks. Run upgrades in a staging environment first.

### Installing tools common in cloud work

```bash
## AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

## kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

## Verify installs
aws --version
kubectl version --client
```

---

## Writing Shell Scripts for Cloud Automation

Ad-hoc commands work for one-time tasks. Shell scripts make operations repeatable, reviewable, and automatable. Cloud engineers write shell scripts for health checks, deployment hooks, log rotation, and EC2 user data.

### Script structure and best practices

```bash
#!/bin/bash
## deploy.sh - Deploy myapp on EC2 with health check
## Usage: ./deploy.sh <version>
## Example: ./deploy.sh v1.4.2

set -euo pipefail
## set -e: exit on any error
## set -u: exit if any variable is unset
## set -o pipefail: exit if any pipe command fails

APP_DIR="/opt/myapp"
APP_USER="appuser"
VERSION="${1:-latest}"  ## use first argument or 'latest' as default

log() {
    ## Print timestamp and message to stdout
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

log "Starting deployment of version ${VERSION}"

## Pull new version from S3 bucket in ap-south-1
aws s3 cp "s3://razorpay-deployments/${VERSION}/app.tar.gz" /tmp/app.tar.gz

## Extract into app directory
tar -xzf /tmp/app.tar.gz -C "${APP_DIR}/"

## Fix permissions
chown -R "${APP_USER}:${APP_USER}" "${APP_DIR}/"

## Restart service
systemctl restart myapp

## Wait 5 seconds and verify the process is running
sleep 5
if systemctl is-active --quiet myapp; then
    log "Deployment successful - myapp is running"
else
    log "ERROR: myapp failed to start after deployment"
    journalctl -u myapp -n 50 --no-pager
    exit 1
fi
```

> **Note:** `set -euo pipefail` is the first line in every production shell script. Without `-e`, a failing command is silently ignored and the script continues - this hides critical errors. Without `-u`, referencing an unset variable gives an empty string instead of failing, which causes logic bugs.

### Conditional logic and loops in scripts

```bash
#!/bin/bash
## health-check.sh - Check service health and alert if down

SERVICES=("nginx" "postgresql" "myapp")
SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
FAILED_SERVICES=()

for service in "${SERVICES[@]}"; do
    if ! systemctl is-active --quiet "${service}"; then
        echo "FAIL: ${service} is not running"
        FAILED_SERVICES+=("${service}")
    else
        echo "OK:   ${service} is running"
    fi
done

if [ ${#FAILED_SERVICES[@]} -gt 0 ]; then
    ## Build alert message with all failed services
    ALERT_MSG="ALERT on $(hostname): services down - ${FAILED_SERVICES[*]}"
    curl -s -X POST -H 'Content-type: application/json' \
        --data "{\"text\":\"${ALERT_MSG}\"}" \
        "${SLACK_WEBHOOK}"
    exit 1
fi

echo "All services healthy"
```

---

## Hands-on Lab - Provision and Configure an EC2 Instance

Work through these steps on a fresh EC2 instance (Ubuntu 24.04 LTS in ap-south-1). The goal is to get a Node.js app running as a systemd service, accessible over SSH.

1. Launch an Ubuntu 24.04 LTS EC2 instance (t3.micro) in ap-south-1 with a new key pair named `cloud-lab-key`.

2. Connect over SSH:
```bash
chmod 400 ~/Downloads/cloud-lab-key.pem
ssh -i ~/Downloads/cloud-lab-key.pem ubuntu@<your-ec2-public-ip>
```

3. Update the system and install Node.js:
```bash
sudo apt update -y
sudo apt install -y nodejs npm curl
node --version
```

4. Create the application directory and a simple Node.js server:
```bash
sudo mkdir -p /opt/labapp
sudo chown ubuntu:ubuntu /opt/labapp
cat > /opt/labapp/server.js << 'EOF'
const http = require('http');
const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Hello from Devops Network Cloud Lab!\n');
});
server.listen(3000, () => console.log('Server running on port 3000'));
EOF
```

5. Create the systemd unit file:
```bash
sudo tee /etc/systemd/system/labapp.service << 'EOF'
[Unit]
Description=Cloud Lab Node.js App
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/labapp
ExecStart=/usr/bin/node /opt/labapp/server.js
Restart=on-failure
RestartSec=5
StandardOutput=journal

[Install]
WantedBy=multi-user.target
EOF
```

6. Enable and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now labapp
systemctl status labapp
```

7. Verify the app is running:
```bash
## Test locally on the server
curl http://localhost:3000

## Expected output:
## Hello from Devops Network Cloud Lab!
```

8. Check the logs:
```bash
journalctl -u labapp -f
```

9. Simulate a crash to verify auto-restart works:
```bash
## Get the process ID
PID=$(systemctl show labapp --property=MainPID --value)
echo "Killing PID: ${PID}"
sudo kill -9 ${PID}

## Wait 8 seconds, then check - systemd should have restarted it
sleep 8
systemctl status labapp
curl http://localhost:3000
```

**Expected result:** After the kill, systemd waits 5 seconds (RestartSec=5) and brings the service back automatically. `curl` should return the response again.

---

## Quick Reference and Common Mistakes

| Command | :--- | Purpose |
|:---|:---|:---|
| `systemctl status <svc>` | Check service state and recent logs | |
| `journalctl -u <svc> -f` | Follow live logs for a service | |
| `chmod 640 <file>` | Owner rw, group r, others nothing | |
| `chown user:group <file>` | Change file ownership | |
| `ssh -i key.pem user@ip` | Connect with a specific key | |
| `ssh -J bastion user@private-ip` | Tunnel through a bastion host | |
| `find /etc -name "*.conf"` | Find config files | |
| `du -sh /var/*` | Check disk usage by directory | |
| `tail -f /var/log/syslog` | Follow system log live | |

**Running apps directly in the SSH terminal.** The process dies the moment you disconnect. Always wrap long-running processes in systemd units. If you need a quick temporary session, use `screen` or `tmux`, but for production services, only systemd is correct.

**Using `chmod 777` to fix permission errors.** This is the single most dangerous quick-fix in Linux. If your app cannot read a file, investigate why - fix the owner and group with `chown`, then use the minimum permissions needed. A world-writable web application directory is an instant compromise waiting to happen.

**Forgetting `systemctl daemon-reload` after editing a unit file.** systemd reads unit files at startup and caches them. If you edit a `.service` file and restart without daemon-reload, systemd runs the old version silently.

**SSH as root directly.** Most cloud images disable root SSH by default. If you re-enable it, you have a single account protecting your entire server. Use the default user (`ubuntu`, `ec2-user`) and escalate with `sudo` for specific commands.

**No `set -e` in shell scripts.** A deployment script that ignores errors will happily deploy broken code, overwrite good files with empty ones, or skip critical setup steps without any indication. Always start scripts with `set -euo pipefail`.

**Losing SSH access by misconfiguring sshd.** Never test SSH config changes by running `systemctl restart sshd` - that kills your current connection. Use `sshd -t` to test the config for syntax errors first. Keep a second terminal session open until you have confirmed the new session works.

