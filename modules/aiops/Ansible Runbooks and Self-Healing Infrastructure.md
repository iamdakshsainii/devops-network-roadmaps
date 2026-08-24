---
title: "Ansible Runbooks and Self-Healing Infrastructure"
slug: "ansible-runbooks-self-healing"
tags: "ANSIBLE,AUTO-REMEDIATION,SELF-HEALING,AIOPS,PLAYBOOKS"
description: "Learn to write Ansible playbooks, build automated ops runbooks, and connect Prometheus alerts to self-healing workflows that fix production issues without human intervention."
primaryKeyword: "ansible runbooks self healing"
---

## Understanding Why Manual Fixes Don't Scale

It is 3 AM. A Prometheus alert fires. The payment service on one of Razorpay's backend servers has crashed. The on-call engineer logs in, checks the logs, types `systemctl restart payment-service`, confirms it is running, and goes back to sleep. Forty minutes gone. Ticket closed. Same thing happens next Tuesday. And the Tuesday after that.

This is the runbook problem. Your team knows exactly how to fix it. The steps are written somewhere in a Confluence page. But every fix still requires a human to wake up, read the page, and type the same three commands.

**Ansible** is automation software that lets you encode those three commands into a playbook and run them automatically — across one server or a thousand — without logging in to any of them.

### What a runbook actually is

A **runbook** is a documented set of steps to resolve a known operational problem. The steps exist because someone figured out the fix the first time and wrote it down. Every time that problem recurs, someone follows those steps.

The gap between a runbook and automation is execution. A runbook lives in a wiki. Ansible turns it into code that executes itself.

### How Ansible changes the equation

Before Ansible, fixing infrastructure meant:
- SSH into each affected server manually
- Run commands one at a time
- Hope you did not forget a step on server 7 of 12
- Repeat next week

With Ansible:
- One playbook runs the same steps on all servers simultaneously
- Output tells you exactly what changed and what did not
- The same playbook runs identically every time
- A webhook from Prometheus can trigger it automatically with no human involved

### Where this fits in the AIOps stack

Ansible sits in the automation layer. Prometheus detects the problem. Alertmanager routes the alert. Ansible fixes it. The agents module covered how AI agents reason and take actions — Ansible is the execution engine those agents call when remediation needs to happen on real infrastructure.

    Prometheus detects anomaly
            |
            v
    Alertmanager fires alert
            |
            v
    Webhook triggers Ansible
            |
            v
    Playbook runs on affected servers
            |
            v
    Problem resolved, verified, logged

## Understanding Ansible — How It Actually Works

Ansible does not need software installed on the servers it manages. This is the first thing that surprises people coming from tools like Chef or Puppet, which require an agent running on every machine.

### Control node vs managed nodes

Ansible works with two types of machines:

A **control node** is the machine where Ansible is installed — your laptop, a CI server, or a dedicated automation server. Commands and playbooks run from here.

**Managed nodes** are the servers Ansible connects to and configures. They need nothing special installed. Just Python 3 and SSH access.

    Your laptop / CI server
    (Control Node — Ansible installed here)
            |
            | SSH connection
            v
    prod-web-01 (Managed Node — no Ansible needed)
    prod-web-02 (Managed Node — no Ansible needed)
    prod-db-01  (Managed Node — no Ansible needed)

### How Ansible connects and runs tasks

When you run a playbook, here is what happens under the hood for each task:

1. Ansible reads the module code from the control node
2. Copies it as a temporary Python script to the managed node via SSH/SFTP
3. Executes the script on the managed node
4. Reads the JSON output back to the control node
5. Deletes the temporary script
6. Reports success, failure, or no change

No persistent connection. No daemon running on the server. Each task is a brief SSH session.

### Idempotency — the most important property in automation

**Idempotency** means running the same operation multiple times produces the same result as running it once. The system ends up in the desired state whether it was already there or not.

This matters enormously in ops automation. Your self-healing playbook might run 10 times in an hour if alerts keep firing. Without idempotency, you could end up creating the same user 10 times, appending the same config line 10 times, or breaking something by running a fix twice.

Good Ansible modules are idempotent by design:

```yaml
## The service module checks if nginx is already running
## If it is running: changed=false, nothing happens
## If it is stopped: changed=true, Ansible starts it
- name: Ensure nginx is running
  service:
    name: nginx
    state: started
```

> **Note:** `state: started` means "make sure it is running" — not "start it right now regardless." Ansible only acts if the state does not match. This is the core of idempotency.

The shell module is NOT idempotent:

```yaml
## This runs every single time, no matter what
## If run 10 times, appends the line 10 times
- name: Add config line (BAD)
  shell: echo "max_connections=100" >> /etc/myapp.conf
```

Always prefer modules over shell commands. Modules know the current state. Shell commands do not.

## Building Your Ansible Inventory

The **inventory** is the list of servers Ansible manages. Before running any playbook, Ansible needs to know which machines to target and how to connect to them.

### Static inventory file format

The default inventory location is `/etc/ansible/hosts` but you can keep it anywhere and pass it with `-i`.

```text
## Simple inventory — two web servers and one database server
## Each line is a hostname or IP address

[webservers]
prod-web-01 ansible_host=10.0.1.10
prod-web-02 ansible_host=10.0.1.11

[databases]
prod-db-01 ansible_host=10.0.1.20

[monitoring]
prod-mon-01 ansible_host=10.0.1.30
```

> **Note:** `[webservers]` is a group name. Groups let you run playbooks against a specific set of servers without listing them individually each time.

### Host variables and group variables

You can set variables per host or per group:

```text
## Per-host variables — set on the same line
prod-web-01 ansible_host=10.0.1.10 ansible_user=ubuntu ansible_port=22

## Or in a separate group_vars directory
## group_vars/webservers.yml
```

```yaml
## group_vars/webservers.yml
## These variables apply to every host in [webservers]
ansible_user: ubuntu
ansible_ssh_private_key_file: ~/.ssh/prod_key
app_port: 8080
```

### Verify your inventory

Before running any playbook, confirm Ansible can see your inventory:

```bash
## List all hosts and their variables
ansible-inventory -i inventory.ini --list

## Ping all hosts to verify SSH connectivity
ansible all -i inventory.ini -m ping

## Ping only the webservers group
ansible webservers -i inventory.ini -m ping
```

Expected output when connectivity works:

```text
prod-web-01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
prod-web-02 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

> 📌 **Remember:** If ping fails, the problem is almost always SSH — wrong key, wrong user, or the host is not reachable. Fix SSH manually first before debugging Ansible.

### Dynamic inventory for cloud environments

For AWS, GCP, or Kubernetes environments where servers come and go, a static file becomes outdated immediately. You add a server on Monday, terminate it Friday — a static file never reflects this. **Dynamic inventory plugins** query the cloud API at runtime and return the current list of hosts automatically.

```bash
## Install the AWS collection — includes the ec2 dynamic inventory plugin
ansible-galaxy collection install amazon.aws

## Confirm it installed
ansible-galaxy collection list | grep amazon
```

Create an `aws_ec2.yml` file instead of a `hosts` file:

```yaml
## aws_ec2.yml — dynamic inventory plugin for AWS EC2
## Ansible reads this file and queries EC2 for live instances

plugin: amazon.aws.aws_ec2    ## which plugin to use

regions:
  - ap-south-1                ## Mumbai region — change to your region

## Group instances automatically by their tags
## An EC2 instance tagged Environment=production goes into group "tag_Environment_production"
keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Role
    prefix: role

## Only return running instances — skip terminated, stopped
filters:
  instance-state-name: running

## Use the private IP for SSH — change to public_ip_address for internet-facing
hostnames:
  - private-ip-address

## Variables to add to every host
compose:
  ansible_host: private_ip_address
```

> **Note:** `keyed_groups` is the powerful part. If your EC2 instances have a tag `Role=webserver`, Ansible automatically creates a group called `role_webserver` containing all those instances. You can then run `--limit role_webserver` without maintaining a list of hostnames manually.

See what the plugin returns:

```bash
## Query EC2 and list all discovered hosts and groups
ansible-inventory -i aws_ec2.yml --list

## Ping all instances in the production environment group
ansible env_production -i aws_ec2.yml -m ping

## Run a playbook against only web servers
ansible-playbook deploy.yml -i aws_ec2.yml --limit role_webserver
```

Example output showing auto-discovered groups:

```text
{
  "env_production": {
    "hosts": ["10.0.1.10", "10.0.1.11", "10.0.1.12"]
  },
  "role_webserver": {
    "hosts": ["10.0.1.10", "10.0.1.11"]
  },
  "role_database": {
    "hosts": ["10.0.1.12"]
  }
}
```

As instances are added or removed in AWS, the inventory updates automatically on the next playbook run — no file editing needed.

## Understanding Ansible Modules

**Modules** are the tools that do the actual work. Every task in a playbook calls one module. Ansible ships with thousands of built-in modules covering Linux, Windows, cloud providers, databases, network devices, and more.

### How modules work

When a task runs, Ansible:
1. Takes the module code from the control node
2. Passes your arguments to it
3. Runs it on the managed node
4. Gets a JSON response back — `{"changed": true}` or `{"changed": false}` or an error

You never write module code. You just call the module by name and give it arguments:

```yaml
## Module: ansible.builtin.service
## Arguments: name and state
- name: Start the payment service
  ansible.builtin.service:
    name: payment-service
    state: started
```

### Most used ops modules

These are the modules you will use in 80% of ops runbooks:

| Module | What it does | Common use |
|:-------|:-------------|:-----------|
| `service` / `systemd` | Start, stop, restart, enable services | Restart crashed services |
| `apt` / `yum` / `dnf` | Install, remove, update packages | Patch management |
| `copy` | Copy files from control node to managed node | Deploy config files |
| `file` | Create, delete, set permissions on files/dirs | Clean up disk space |
| `command` | Run a command (not through shell) | One-off system commands |
| `shell` | Run shell commands with pipes and redirects | Complex one-liners (use sparingly) |
| `lineinfile` | Ensure a line exists or does not exist in a file | Config updates |
| `template` | Copy a Jinja2 template, substituting variables | Dynamic config files |
| `uri` | Make HTTP requests | Health checks, API calls |
| `debug` | Print a variable or message during a run | Troubleshooting |

### Reading module output

Every task produces output with four possible states:

```text
ok: [prod-web-01]        -- task ran, nothing changed (already in desired state)
changed: [prod-web-01]   -- task ran and made a change
skipped: [prod-web-01]   -- task was skipped (when condition was false)
failed: [prod-web-01]    -- task failed, playbook stops here by default
```

The PLAY RECAP at the end summarises every host:

```text
PLAY RECAP
prod-web-01  : ok=4  changed=2  unreachable=0  failed=0  skipped=1
prod-web-02  : ok=4  changed=0  unreachable=0  failed=0  skipped=1
```

`failed=0` means everything succeeded. `changed=0` on the second run means the system was already in the desired state — idempotency working correctly.

## Writing Your First Playbook

A **playbook** is a YAML file that describes what you want done and on which servers. It contains one or more **plays**, and each play contains one or more **tasks**.

### YAML structure — the anatomy of a playbook

```yaml
## Every playbook starts with three dashes
---

## A play begins with a name and a hosts selector
- name: Ensure payment service is healthy
  hosts: webservers     ## which inventory group to target
  become: yes           ## run tasks as root (sudo)

  ## vars block — define variables for this play
  vars:
    service_name: payment-service
    max_retries: 3

  ## tasks — the list of things to do, in order
  tasks:

    - name: Check if service is running
      systemd:
        name: "{{ service_name }}"   ## {{ }} inserts variable value
        state: started

    - name: Verify service responds on port 8080
      uri:
        url: http://localhost:8080/health
        status_code: 200
```

> **Note:** YAML indentation is everything. Two spaces per level, no tabs. The most common Ansible error for beginners is wrong indentation — the task is at the wrong level and the playbook either fails or silently ignores it.

### Handlers — run only when something changes

A **handler** is a special task that only runs if another task notifies it. The classic use case is restarting a service only when its config file changed.

```yaml
---
- name: Configure nginx
  hosts: webservers
  become: yes

  tasks:
    - name: Copy nginx config
      copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx        ## sends a notification to the handler

    - name: Copy SSL certificate
      copy:
        src: files/cert.pem
        dest: /etc/nginx/cert.pem
      notify: Restart nginx        ## same handler, still only runs once

  handlers:
    - name: Restart nginx          ## name must match exactly what notify uses
      service:
        name: nginx
        state: restarted
```

Even if both tasks notify the handler, it only runs once at the end of the play. This prevents restarting nginx twice unnecessarily.

### Variables and extra-vars

Variables make playbooks reusable across environments:

```yaml
## vars/main.yml — default values
service_name: payment-service
restart_limit: 3
alert_webhook: http://10.0.1.30:9093/alert
```

```bash
## Override variables at runtime with --extra-vars
## This is how Prometheus alert data gets passed into a playbook
ansible-playbook remediate.yml \
  --extra-vars "target_host=prod-web-03 service_name=order-service"
```

### Running and reading output

```bash
## Syntax check before running — catches YAML errors without executing
ansible-playbook -i inventory.ini playbook.yml --syntax-check

## Dry run — shows what WOULD change without changing anything
ansible-playbook -i inventory.ini playbook.yml --check

## Run for real
ansible-playbook -i inventory.ini playbook.yml

## Run only on one host from the group
ansible-playbook -i inventory.ini playbook.yml --limit prod-web-01

## Run only tasks tagged with a specific label
ansible-playbook -i inventory.ini playbook.yml --tags restart
```


### Tags and limits — run exactly what you intend

Two flags you will use every day in production ops:

`--limit` restricts which hosts the playbook runs on, even if the `hosts:` selector matches more:

```bash
## Run on the whole webservers group
ansible-playbook -i inventory.ini deploy.yml

## Run only on one specific host — useful for testing before rolling out
ansible-playbook -i inventory.ini deploy.yml --limit prod-web-01

## Run on two specific hosts
ansible-playbook -i inventory.ini deploy.yml --limit "prod-web-01,prod-web-02"
```

`--tags` runs only tasks that have a matching tag — useful when you want to run just the restart step of a long playbook:

```yaml
## Tag tasks in your playbook
tasks:
  - name: Deploy new application version
    copy:
      src: app.tar.gz
      dest: /opt/app/
    tags: deploy           ## only runs when --tags deploy is used

  - name: Restart application service
    systemd:
      name: myapp
      state: restarted
    tags: restart          ## only runs when --tags restart is used

  - name: Run health check
    uri:
      url: http://localhost:8080/health
      status_code: 200
    tags: verify           ## only runs when --tags verify is used
```

```bash
## Run only the restart and verify steps — skip the deploy step
ansible-playbook -i inventory.ini playbook.yml --tags "restart,verify"

## Run everything EXCEPT the deploy step
ansible-playbook -i inventory.ini playbook.yml --skip-tags deploy
```

> 🔴 **Common Mistake:** Running a playbook directly in production without `--check` first. Always dry-run on production before applying changes. One wrong `state: absent` on a file task can delete something important.

## Organising Runbooks with Ansible Roles

As you write more playbooks, you will notice patterns repeating. The same nginx restart logic appears in your deployment playbook, your health check playbook, and your monitoring setup playbook. **Roles** solve this by bundling related tasks, variables, and templates into a reusable package.

### What a role is and why it exists

A role is a directory with a standard structure. Instead of pasting the same 20 tasks into every playbook, you write them once in a role and call the role by name.

Think of it like a Python module — you import it, you do not copy-paste it.

### Directory structure

```bash
## Create a role skeleton with ansible-galaxy
ansible-galaxy init roles/service_restarter
```

This creates:

```text
roles/
  service_restarter/
    tasks/
      main.yml        <- the actual task list
    handlers/
      main.yml        <- handlers (restart triggers)
    defaults/
      main.yml        <- default variable values (easily overridden)
    vars/
      main.yml        <- fixed variables (not meant to be overridden)
    templates/
      *.j2            <- Jinja2 config file templates
    files/
      *               <- static files to copy
    meta/
      main.yml        <- role metadata and dependencies
```

### A real ops role — service restarter

```yaml
## roles/service_restarter/tasks/main.yml
---
- name: Check current service status
  systemd:
    name: "{{ target_service }}"   ## variable — caller provides this
  register: service_status          ## save the output for the next task

- name: Restart service if not running
  systemd:
    name: "{{ target_service }}"
    state: restarted
  when: service_status.status.ActiveState != "active"   ## only if not running

- name: Wait for service to become healthy
  uri:
    url: "{{ health_check_url }}"
    status_code: 200
  retries: 5           ## try up to 5 times
  delay: 10            ## wait 10 seconds between retries
  register: health
  until: health.status == 200
```

```yaml
## roles/service_restarter/defaults/main.yml
---
## Default values — callers can override any of these
target_service: nginx
health_check_url: http://localhost:80/health
```

### Using the role in a playbook

```yaml
## playbook.yml
---
- name: Remediate payment service
  hosts: "{{ target_host }}"   ## passed from webhook alert
  become: yes
  roles:
    - role: service_restarter
      vars:
        target_service: payment-service
        health_check_url: http://localhost:8080/health
```

One line calls the entire role. Same role works for nginx, payment-service, order-service — just pass different variables.

> 💡 **Tip:** Use `defaults/main.yml` for variables you want callers to override. Use `vars/main.yml` for constants internal to the role. The difference matters because Ansible variable precedence treats them differently.

## Protecting Secrets with Ansible Vault

Every real ops automation eventually needs credentials — database passwords, API keys, webhook tokens, SSH passphrases. Hardcoding them in playbooks or inventory files is dangerous. Committing them to Git is worse.

**Ansible Vault** encrypts sensitive files and variables so you can store them safely in version control. The playbook reads encrypted values at runtime and Ansible decrypts them transparently.

### Why secrets management matters for auto-remediation

Your webhook receiver needs a PagerDuty API key. Your remediation playbook connects to a database. Your inventory has SSH credentials. Without Vault, these either live in plain text files or get passed as environment variables that disappear from your audit trail.

With Vault, secrets live encrypted in your Git repository alongside your playbooks. The decryption key is the only thing kept outside Git.

### Creating and encrypting a secrets file

```bash
## Create a new encrypted file for secrets
## Ansible prompts you to set a vault password
ansible-vault create secrets.yml
```

This opens your editor. Write your secrets in plain YAML, then save and close. The file on disk becomes unreadable ciphertext:

```text
$ANSIBLE_VAULT;1.1;AES256
66386439653236336462626566653337623463643661386166356533376366643862333...
```

> **Note:** The `$ANSIBLE_VAULT;1.1;AES256` header tells Ansible this file is encrypted with AES-256. The content is completely unreadable without the vault password. Safe to commit to Git.

### Common vault commands

```bash
## Encrypt an existing file
ansible-vault encrypt group_vars/production/secrets.yml

## View contents without decrypting the file on disk
ansible-vault view secrets.yml

## Edit an encrypted file in your editor
ansible-vault edit secrets.yml

## Change the vault password
ansible-vault rekey secrets.yml
```

### Using vault variables in a playbook

```yaml
---
- name: Deploy with secrets
  hosts: databases
  become: yes

  ## Reference the encrypted vars file by path
  vars_files:
    - secrets.yml        ## Ansible decrypts this at runtime automatically

  tasks:
    - name: Configure database connection
      template:
        src: templates/db.conf.j2
        dest: /etc/myapp/db.conf
      ## The template uses {{ db_password }} which comes from secrets.yml
```

### Running playbooks with vault

```bash
## Prompt for vault password interactively
ansible-playbook -i inventory.ini deploy.yml --ask-vault-pass

## Use a password file — better for CI/CD
echo "my_vault_password" > ~/.vault_pass
chmod 600 ~/.vault_pass    ## restrict to owner only

ansible-playbook -i inventory.ini deploy.yml \
  --vault-password-file ~/.vault_pass
```

### Encrypting a single variable

Sometimes you only want to encrypt one value in an otherwise readable file:

```bash
## Generate an encrypted value for a single variable
ansible-vault encrypt_string 'Sw1ggy@Pr0d2024' --name 'db_password'
```

Paste the output directly into any YAML vars file. The rest of the file stays readable.

> 📌 **Remember:** The vault password itself must never go into Git. Store it in your CI/CD platform secrets (GitHub Actions secrets, GitLab CI variables). The encrypted files in Git are safe. The vault password is the only truly sensitive item.

## Understanding Ansible Collections

Modern Ansible organises reusable content into **collections**. A collection bundles related modules, roles, plugins, and documentation under one namespace. When you need AWS automation, you install the AWS collection. When you need Kubernetes, you install the Kubernetes collection.

### What a collection contains

    amazon.aws (collection)
    ├── modules/  -- ec2_instance, s3_bucket, rds_instance, cloudwatch_metric_alarm
    ├── roles/    -- ready-made roles for common AWS tasks
    ├── plugins/  -- inventory plugins, connection plugins
    └── docs/     -- documentation bundled with the code

The naming convention is `namespace.collection_name` — `amazon.aws`, `kubernetes.core`, `community.general`.

### Installing collections

```bash
## Install a single collection
ansible-galaxy collection install amazon.aws

## Install from a requirements file — recommended for teams
ansible-galaxy collection install -r requirements.yml
```

```yaml
## requirements.yml — declare all collections your project needs
## Commit this to Git so any engineer can reproduce your environment
collections:
  - name: amazon.aws
    version: ">=6.0.0"
  - name: kubernetes.core
    version: ">=2.4.0"
  - name: community.general
```

### Common collections for ops automation

| Collection | What it provides | Use case |
|:-----------|:-----------------|:---------|
| `amazon.aws` | EC2, S3, RDS, CloudWatch, IAM modules | AWS infrastructure automation |
| `kubernetes.core` | kubectl, Helm, K8s resource management | Kubernetes ops |
| `community.general` | 1000+ extra modules | General Linux, databases, cloud |
| `community.postgresql` | PostgreSQL management | Database runbooks |
| `ansible.posix` | ACL, firewalld, sysctl, cron | POSIX system hardening |

### Using collection modules in playbooks

```yaml
## Always use the fully qualified collection name (FQCN)
## Prevents conflicts when two collections have the same module name
- name: Create an EC2 instance in Mumbai
  amazon.aws.ec2_instance:           ## namespace.collection.module_name
    name: prod-web-04
    instance_type: t3.medium
    region: ap-south-1
    image_id: ami-0c2af51e265bd5e0e  ## Ubuntu 22.04 in ap-south-1
    tags:
      Environment: production
      Role: webserver

- name: Restart a Kubernetes deployment
  kubernetes.core.k8s_rollout:       ## kubernetes.core collection
    name: payment-service
    namespace: production
    kind: Deployment
    state: restarted
```

> **Note:** `amazon.aws.ec2_instance` is the FQCN (Fully Qualified Collection Name). You can use the short name `ec2_instance` if there is no conflict, but FQCN is recommended in production because it is unambiguous and makes the source clear.

## Building Real Ops Runbooks

Now that you understand playbooks and roles, here are the runbooks ops teams use most often. Each one maps to a real incident scenario.

### Runbook 1 — Restart a failed service

```yaml
## runbooks/restart_service.yml
---
- name: Restart failed service and verify recovery
  hosts: "{{ target_host | default('all') }}"
  become: yes

  vars:
    service: "{{ service_name | default('nginx') }}"
    health_url: "{{ health_endpoint | default('http://localhost:80/') }}"

  tasks:
    - name: Gather current service facts
      systemd:
        name: "{{ service }}"
      register: svc_facts

    - name: Log current state before action
      debug:
        msg: "Service {{ service }} state is {{ svc_facts.status.ActiveState }} on {{ inventory_hostname }}"

    - name: Restart the service
      systemd:
        name: "{{ service }}"
        state: restarted
      register: restart_result

    - name: Wait for service to come up
      uri:
        url: "{{ health_url }}"
        status_code: 200
      retries: 6       ## 6 retries
      delay: 10        ## 10 seconds apart = up to 60 seconds total
      until: result.status == 200
      register: result

    - name: Confirm recovery
      debug:
        msg: "{{ service }} recovered successfully on {{ inventory_hostname }}"
```

### Runbook 2 — Clear disk space when usage is high

```yaml
## runbooks/clear_disk.yml
---
- name: Clear disk space on affected servers
  hosts: "{{ target_host | default('all') }}"
  become: yes

  vars:
    log_dir: /var/log
    max_log_age_days: 7       ## delete logs older than 7 days
    target_dir: /tmp

  tasks:
    - name: Check current disk usage
      command: df -h /
      register: disk_before

    - name: Show disk usage before cleanup
      debug:
        var: disk_before.stdout_lines

    - name: Remove old log files
      find:
        paths: "{{ log_dir }}"
        age: "{{ max_log_age_days }}d"   ## files older than N days
        recurse: yes
      register: old_logs

    - name: Delete found log files
      file:
        path: "{{ item.path }}"
        state: absent             ## absent means delete
      loop: "{{ old_logs.files }}"

    - name: Clean /tmp directory
      find:
        paths: "{{ target_dir }}"
        age: "1d"                 ## older than 1 day
        recurse: no
      register: tmp_files

    - name: Delete tmp files
      file:
        path: "{{ item.path }}"
        state: absent
      loop: "{{ tmp_files.files }}"

    - name: Check disk usage after cleanup
      command: df -h /
      register: disk_after

    - name: Show improvement
      debug:
        var: disk_after.stdout_lines
```

> ⚠️ **Security:** Be careful with `state: absent` — it deletes files. Always test with `--check` first. Never use wildcards with the file module on production systems without validating the path.

### Runbook 3 — Restart a crashed Kubernetes pod via kubectl

```yaml
## runbooks/restart_k8s_pod.yml
---
- name: Restart crashed deployment in Kubernetes
  hosts: k8s_control_node   ## the node with kubectl configured
  gather_facts: no

  vars:
    namespace: "{{ k8s_namespace | default('production') }}"
    deployment: "{{ deployment_name }}"   ## required — passed from alert

  tasks:
    - name: Check current pod status
      command: kubectl get pods -n {{ namespace }} -l app={{ deployment }}
      register: pod_status

    - name: Show pod status
      debug:
        var: pod_status.stdout_lines

    - name: Rollout restart the deployment
      command: kubectl rollout restart deployment/{{ deployment }} -n {{ namespace }}
      register: rollout_result

    - name: Wait for rollout to complete
      command: >
        kubectl rollout status deployment/{{ deployment }}
        -n {{ namespace }}
        --timeout=120s
      register: rollout_status

    - name: Verify pods are running
      command: kubectl get pods -n {{ namespace }} -l app={{ deployment }}
      register: pods_after

    - name: Show final pod state
      debug:
        var: pods_after.stdout_lines
```

> **Note:** `kubectl rollout restart` triggers a rolling restart — it replaces pods one at a time, keeping the service available. It is safer than deleting pods directly because it respects the deployment's `maxUnavailable` setting.

## Connecting Alerts to Ansible — Auto-Remediation

This is where individual runbooks become a self-healing system. The goal: Prometheus fires an alert, a webhook receiver gets the call, and Ansible runs the right playbook automatically — no human involved.

### The complete auto-remediation flow

    Swiggy payment-service crashes
            |
            v
    Prometheus detects: process_up == 0
            |
            v
    Alert fires after 2 minutes
            |
            v
    Alertmanager routes to webhook receiver
            |
            v
    Flask app receives POST request with alert data
            |
            v
    Flask extracts: hostname, service_name, alert_type
            |
            v
    Runs: ansible-playbook restart_service.yml
          --extra-vars "target_host=prod-web-03 service_name=payment-service"
            |
            v
    Ansible SSHs to prod-web-03 and restarts payment-service
            |
            v
    Health check confirms recovery
            |
            v
    Prometheus sees process_up == 1, alert resolves

### Step 1 — Alertmanager webhook configuration

```yaml
## alertmanager.yml — route payment service alerts to your webhook
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'instance']
  group_wait: 10s         ## wait 10s before firing to collect related alerts
  group_interval: 5m      ## minimum time between alert group fires
  repeat_interval: 30m    ## resend if not resolved after 30 minutes
  receiver: ansible_webhook

  routes:
    ## High-priority service down alerts go straight to auto-remediation
    - match:
        severity: critical
        category: auto_remediate
      receiver: ansible_webhook
      group_wait: 0s       ## fire immediately for critical alerts

receivers:
  - name: ansible_webhook
    webhook_configs:
      - url: http://10.0.1.50:5001/remediate    ## your Flask server
        send_resolved: true
```

### Step 2 — Prometheus alert rule

```yaml
## alert_rules.yml
groups:
  - name: service_health
    rules:
      - alert: ServiceDown
        ## fires when a service has been down for 2 minutes
        expr: up{job="node_exporter"} == 0
        for: 2m
        labels:
          severity: critical
          category: auto_remediate    ## tag that routes to ansible
        annotations:
          summary: "Service down on {{ $labels.instance }}"
          description: "{{ $labels.job }} on {{ $labels.instance }} has been down for 2 minutes"
```

### Step 3 — Flask webhook receiver

```python
## webhook_receiver.py
## Receives Alertmanager webhooks and triggers Ansible playbooks

from flask import Flask, request, jsonify
import subprocess
import json
import logging
from datetime import datetime

app = Flask(__name__)

## Configure logging — every automated action must be logged
logging.basicConfig(
    filename='/var/log/ansible-remediation.log',
    level=logging.INFO,
    format='%(asctime)s %(levelname)s %(message)s'
)

## Map alert names to their corresponding playbooks
## Add new runbooks here as you build them
ALERT_PLAYBOOK_MAP = {
    "ServiceDown":     "runbooks/restart_service.yml",
    "DiskSpaceHigh":   "runbooks/clear_disk.yml",
    "PodCrashLoop":    "runbooks/restart_k8s_pod.yml",
}

@app.route('/remediate', methods=['POST'])
def remediate():
    """
    Receives an Alertmanager webhook payload.
    Extracts alert details and triggers the matching Ansible playbook.
    Returns 200 on success, 400 on unknown alert, 500 on execution error.
    """
    data = request.get_json()
    if not data:
        return jsonify({"error": "No JSON payload"}), 400

    ## Alertmanager sends a list of alerts — process each one
    for alert in data.get('alerts', []):
        alert_name = alert['labels'].get('alertname', 'Unknown')
        instance   = alert['labels'].get('instance', 'unknown')
        status     = alert['status']    ## "firing" or "resolved"

        ## Only act on firing alerts — ignore resolved notifications
        if status != 'firing':
            logging.info(f"Alert {alert_name} resolved on {instance} — no action needed")
            continue

        ## Look up which playbook handles this alert
        playbook = ALERT_PLAYBOOK_MAP.get(alert_name)
        if not playbook:
            logging.warning(f"No playbook mapped for alert: {alert_name}")
            continue

        ## Extract the hostname from the instance label
        ## instance is usually "hostname:port" — split to get just the host
        target_host = instance.split(':')[0]

        ## Build the ansible-playbook command with alert context as variables
        cmd = [
            'ansible-playbook',
            '-i', '/etc/ansible/hosts',
            playbook,
            '--extra-vars', f'target_host={target_host} alert_name={alert_name}',
            '--limit', target_host    ## only run on the affected host
        ]

        logging.info(f"Running remediation: alert={alert_name} host={target_host} playbook={playbook}")

        try:
            ## Run the playbook and capture output
            result = subprocess.run(
                cmd,
                capture_output=True,
                text=True,
                timeout=300    ## 5 minute timeout — prevent runaway playbooks
            )

            if result.returncode == 0:
                logging.info(f"Remediation succeeded: {alert_name} on {target_host}")
            else:
                logging.error(f"Remediation failed: {alert_name} on {target_host}")
                logging.error(f"Ansible output: {result.stderr}")

        except subprocess.TimeoutExpired:
            logging.error(f"Playbook timed out for {alert_name} on {target_host}")
        except Exception as e:
            logging.error(f"Unexpected error: {e}")

    return jsonify({"status": "processed"}), 200


if __name__ == '__main__':
    ## Bind to all interfaces so Alertmanager can reach us
    app.run(host='0.0.0.0', port=5001)
```

> **Note:** `subprocess.run()` executes the `ansible-playbook` command as a child process. `capture_output=True` collects both stdout and stderr so you can log what Ansible did. `timeout=300` prevents a stuck playbook from blocking the webhook receiver forever.

## Self-Healing Patterns and Production Safety

Auto-remediation is powerful enough to fix things at 3 AM without waking anyone up. It is also powerful enough to make the same wrong fix a hundred times in a row, or delete something it should not, or loop indefinitely. These patterns prevent that.

### Retry and until — wait for recovery

Services do not start instantly. The `retries` and `until` keywords let Ansible wait and check repeatedly:

```yaml
## Wait up to 60 seconds for a service to become healthy
- name: Wait for payment service health check
  uri:
    url: http://localhost:8080/health
    status_code: 200
  register: health_check
  retries: 6       ## try 6 times
  delay: 10        ## wait 10 seconds between each attempt
  until: health_check.status == 200   ## stop retrying when this is true
```

> **Note:** `retries: 6` with `delay: 10` gives you 60 seconds of waiting. If the service does not recover in 60 seconds, the task fails and Ansible reports the failure — which you can alert on separately.

### Block and rescue — handle failures gracefully

```yaml
## block/rescue mirrors try/except in Python
tasks:
  - block:
      ## Try the primary remediation first
      - name: Restart payment service
        systemd:
          name: payment-service
          state: restarted

      - name: Verify health
        uri:
          url: http://localhost:8080/health
          status_code: 200
        retries: 6
        delay: 10
        until: result.status == 200
        register: result

    rescue:
      ## If restart + health check fails, escalate to on-call
      - name: Send escalation alert
        uri:
          url: "{{ pagerduty_webhook }}"
          method: POST
          body_format: json
          body:
            message: "Auto-remediation failed for payment-service on {{ inventory_hostname }}. Manual intervention required."
            severity: critical
```

### When NOT to auto-remediate — human approval gates

Not every alert should trigger automatic action. These situations require human review:

* Database schema changes or migrations
* Any action affecting more than one production service simultaneously
* Deleting or overwriting data
* Changes to security groups or firewall rules
* Alerts you have not seen before

For these, the webhook receiver should create a ticket or send a Slack message rather than running a playbook directly.

```python
## In webhook_receiver.py — check if this alert is approved for auto-remediation
APPROVED_FOR_AUTO_REMEDIATION = {
    "ServiceDown",
    "DiskSpaceHigh",
    "PodCrashLoop",
}

if alert_name not in APPROVED_FOR_AUTO_REMEDIATION:
    ## Send to Slack/PagerDuty for human decision
    send_slack_alert(alert_name, instance)
    logging.info(f"{alert_name} requires human approval — skipped auto-remediation")
    continue
```

### Audit logging — every automated action must be traceable

When something goes wrong with auto-remediation, you need to know exactly what ran, when, and what it changed.

```yaml
## Add this task at the start of every remediation playbook
- name: Log remediation start
  lineinfile:
    path: /var/log/ansible-remediation.log
    line: "{{ ansible_date_time.iso8601 }} | START | alert={{ alert_name }} | host={{ inventory_hostname }} | playbook={{ playbook_dir }}/{{ playbook }}"
    create: yes    ## create the file if it does not exist

## And this at the end
- name: Log remediation end
  lineinfile:
    path: /var/log/ansible-remediation.log
    line: "{{ ansible_date_time.iso8601 }} | END   | alert={{ alert_name }} | host={{ inventory_hostname }} | result=success"
    create: yes
```

> 📌 **Remember:** If auto-remediation runs silently with no trace, you will discover it caused a problem hours later and have no idea what happened. Log everything. MTTR (mean time to repair) drops with automation, but only if you can trust and audit what the automation did.

## Hands-On Project — Build a Self-Healing Service Monitor

You will build a complete self-healing system: a Python app that occasionally "crashes," a Prometheus rule that detects it, a Flask webhook receiver, and an Ansible playbook that restarts it automatically.

**What you need:** A Linux machine (Ubuntu 20.04 or later), Python 3, Ansible installed.

1. Install Ansible on your control machine:

```bash
## Update package list and install Ansible
sudo apt update
sudo apt install -y ansible python3 python3-pip

## Confirm version
ansible --version
```

2. Install Python dependencies for the webhook receiver:

```bash
## Install Flask for the webhook receiver
pip3 install flask requests
```

3. Create a target service to monitor — a simple Python HTTP server:

```bash
## Create the app directory
mkdir -p /opt/demoapp

## Create a simple server that randomly crashes
cat > /opt/demoapp/server.py << 'EOF'
import http.server
import random
import time

class Handler(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"OK")

print("Demo server started on port 9090")
httpd = http.server.HTTPServer(('', 9090), Handler)
httpd.serve_forever()
EOF
```

4. Create a systemd service for the demo app:

```bash
## Write the systemd unit file
sudo tee /etc/systemd/system/demoapp.service << 'EOF'
[Unit]
Description=Demo App for Self-Healing Test
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/demoapp/server.py
Restart=no
User=ubuntu

[Install]
WantedBy=multi-user.target
EOF

## Reload systemd and start the service
sudo systemctl daemon-reload
sudo systemctl enable demoapp
sudo systemctl start demoapp

## Verify it is running
sudo systemctl status demoapp
```

5. Create your Ansible inventory:

```bash
## Create inventory pointing to localhost
cat > ~/ansible-demo/inventory.ini << 'EOF'
[local]
localhost ansible_connection=local
EOF
```

6. Create the remediation playbook:

```bash
mkdir -p ~/ansible-demo/runbooks
cat > ~/ansible-demo/runbooks/restart_demoapp.yml << 'EOF'
---
- name: Restart crashed demoapp service
  hosts: local
  become: yes

  tasks:
    - name: Log remediation start
      debug:
        msg: "Restarting demoapp at {{ ansible_date_time.iso8601 }}"

    - name: Restart demoapp
      systemd:
        name: demoapp
        state: restarted

    - name: Wait for demoapp to respond
      uri:
        url: http://localhost:9090/
        status_code: 200
      retries: 6
      delay: 5
      until: result.status == 200
      register: result

    - name: Confirm recovery
      debug:
        msg: "demoapp is healthy again"
EOF
```

7. Test the playbook manually first:

```bash
## Stop the service to simulate a crash
sudo systemctl stop demoapp

## Verify it is stopped
curl http://localhost:9090/    ## should fail

## Run the playbook
ansible-playbook -i ~/ansible-demo/inventory.ini \
  ~/ansible-demo/runbooks/restart_demoapp.yml

## Verify recovery
curl http://localhost:9090/    ## should return OK
```

8. Create the Flask webhook receiver:

```bash
cat > ~/ansible-demo/webhook_receiver.py << 'EOF'
from flask import Flask, request, jsonify
import subprocess
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)

@app.route('/remediate', methods=['POST'])
def remediate():
    data = request.get_json()
    logging.info(f"Received alert: {data}")

    ## Run the demoapp restart playbook
    cmd = [
        'ansible-playbook',
        '-i', '/root/ansible-demo/inventory.ini',
        '/root/ansible-demo/runbooks/restart_demoapp.yml'
    ]
    result = subprocess.run(cmd, capture_output=True, text=True, timeout=120)
    logging.info(f"Playbook result: returncode={result.returncode}")
    return jsonify({"status": "triggered"}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5001)
EOF

## Start the webhook receiver in background
python3 ~/ansible-demo/webhook_receiver.py &
```

9. Test the full loop — simulate Alertmanager calling your webhook:

```bash
## Stop demoapp to simulate crash
sudo systemctl stop demoapp

## Send a fake alert webhook to your receiver
curl -X POST http://localhost:5001/remediate \
  -H 'Content-Type: application/json' \
  -d '{
    "alerts": [{
      "status": "firing",
      "labels": {
        "alertname": "ServiceDown",
        "instance": "localhost:9090"
      }
    }]
  }'

## Check if demoapp came back
sleep 15
curl http://localhost:9090/    ## should return OK

## Check the logs
sudo systemctl status demoapp
```

Expected output confirms the full self-healing loop worked:

```text
Active: active (running) since ...
```

## Quick Reference, Troubleshooting, and Common Mistakes

### Ansible command cheat sheet

| Command | What it does |
|:--------|:-------------|
| `ansible all -m ping` | Verify connectivity to all hosts |
| `ansible-inventory --list` | Show all hosts and variables |
| `ansible-playbook site.yml` | Run a playbook |
| `ansible-playbook site.yml --limit web01` | Run only on one host |
| `ansible-playbook site.yml --tags restart` | Run only tagged tasks |
| `ansible-playbook site.yml --check` | Dry run — no changes made |
| `ansible-playbook site.yml --syntax-check` | Validate YAML syntax only |
| `ansible-playbook site.yml -v` | Verbose output |
| `ansible-playbook site.yml -vvv` | Very verbose — shows SSH details |
| `ansible-galaxy init roles/myrole` | Create role skeleton |
| `ansible-vault encrypt secrets.yml` | Encrypt a secrets file |

### PLAY RECAP error reference

| Output | Meaning | How to fix |
|:-------|:--------|:-----------|
| `UNREACHABLE` | SSH cannot connect | Check hostname, SSH key, firewall |
| `FAILED` | Task execution error | Read the error message, check module args |
| `PERMISSION DENIED` | Missing sudo | Add `become: yes` to the play |
| `MODULE FAILURE` | Bad module arguments | Check YAML indentation and argument names |
| `HOST NOT FOUND` | Host not in inventory | Add it to the inventory file |

### Debugging failed playbooks

```bash
## Show variable values mid-run
- debug:
    var: ansible_hostname

## Show full output of a command
- debug:
    var: my_command_result.stdout_lines

## Increase verbosity at runtime
ansible-playbook playbook.yml -vvv
```

### Common mistakes

**Wrong YAML indentation.** The most frequent beginner error. Tasks must be indented under `tasks:`, and module arguments must be indented under the module name. Two spaces per level, no tabs, no mixing.

**Using shell when a module exists.** The `shell` module runs a command as a string through bash. It is not idempotent. Prefer `systemd`, `service`, `file`, `lineinfile`, `copy` — these modules check state before acting. Shell blindly executes every time.

**Not testing with `--check` before production.** The dry-run flag shows you exactly what would change without touching anything. This one habit prevents most accidental production changes.

**Forgetting `become: yes` for privileged tasks.** Managing services, installing packages, and editing system files all require root. Without `become: yes`, the task silently fails or produces a cryptic permission error.

**Idempotency violations with `shell` and `command`.** The `lineinfile` module ensures a line exists exactly once. `shell: echo "text" >> file` appends it every run. Always ask: if this runs 10 times, what happens?

**Hardcoding hostnames in playbooks.** Use variables passed as extra-vars from the webhook, not hardcoded values. A playbook that only works for one host is not a runbook — it is a script.

**No audit trail.** Every automated remediation action should log what ran, on which host, at what time, and whether it succeeded. Without logs, debugging auto-remediation failures becomes impossible.

## Scaling with AWX and Ansible Automation Platform

Running `ansible-playbook` from your laptop works well for a single engineer. When your team grows to 10 engineers, all running different playbooks against the same production environment, you need a control plane — a central place where playbooks are triggered, audited, and access-controlled.

**AWX** is the open-source version. **Red Hat Ansible Automation Platform (AAP)** is the enterprise product built on AWX. Both provide a web UI and REST API on top of Ansible.

### What AWX adds that the CLI cannot

    Without AWX                        With AWX
    ───────────────────────────────    ───────────────────────────────
    Anyone with SSH key can run        Role-based access control
    any playbook on any host           (who can run what on which hosts)

    No record of who ran what          Full job history with output logs

    Schedules require cron jobs        Built-in job scheduler

    Secrets passed as env vars         Credentials stored encrypted
    or stored in plain files           centrally, never shown in logs

    Webhook requires manual code       Built-in webhook triggers

### AWX core concepts

**Projects** — connect AWX to your Git repository. AWX pulls playbooks from Git automatically when the repo updates.

**Inventories** — managed in AWX instead of flat files. Supports both static groups and dynamic cloud inventory plugins.

**Credentials** — SSH keys, vault passwords, cloud API keys stored encrypted in AWX. Playbooks use them without engineers ever seeing the raw values.

**Job Templates** — a saved combination of: playbook + inventory + credentials + variables. Click Run or call the API to trigger it.

**Workflows** — chain multiple job templates together. Run "check disk" then "clear disk" then "verify" as a single automated pipeline.

### Triggering AWX from Prometheus

Instead of your Flask webhook calling `ansible-playbook` directly, it calls the AWX REST API to launch a job template:

```python
## webhook_receiver.py — AWX version
import requests

AWX_URL      = "http://awx.internal"
AWX_TOKEN    = "your_awx_api_token"
TEMPLATE_MAP = {
    "ServiceDown":   42,   ## job template ID in AWX
    "DiskSpaceHigh": 43,
}

def trigger_awx_job(template_id, extra_vars):
    """
    Launch an AWX job template via the REST API.
    AWX handles the ansible-playbook execution, logging, and retry.
    """
    response = requests.post(
        f"{AWX_URL}/api/v2/job_templates/{template_id}/launch/",
        headers={"Authorization": f"Bearer {AWX_TOKEN}"},
        json={"extra_vars": extra_vars}
    )
    return response.json()

## In the alert handler:
job = trigger_awx_job(
    template_id=TEMPLATE_MAP["ServiceDown"],
    extra_vars={"target_host": "prod-web-03", "service_name": "payment-service"}
)
## AWX returns a job ID — you can poll /api/v2/jobs/{id}/ for status
```

> 💡 **Tip:** AWX is free and open source. Install it on a single server with Docker Compose for a team of up to 20 engineers. For larger teams or compliance requirements, Red Hat AAP adds support contracts, LDAP integration, and certified content.

## Complete AIOps Architecture Summary

The self-healing system you have built connects every layer of the AIOps stack:

    Infrastructure (Linux servers, K8s, cloud VMs)
            |
            v
    Observability Layer
      Prometheus  -->  metrics collected every 15s
      Grafana     -->  dashboards and alert visualisation
      Loki        -->  log aggregation
            |
            v
    Event Layer
      Alertmanager  -->  groups, deduplicates, routes alerts
            |
            v
    Automation Layer
      Flask Webhook Receiver  -->  receives alert, decides action
      Ansible Playbook        -->  executes remediation on target host
            |
            v
    Infrastructure Layer
      Linux Servers   -->  service restarted
      Kubernetes      -->  pod rolled out
      Cloud Resources -->  instance recovered
            |
            v
    Verification
      Health checks confirm recovery
      Prometheus sees metric return to normal
      Alert resolves automatically

### The six principles of production self-healing

**Detect before you remediate.** Prometheus rules should fire only when the problem is confirmed — not on a single data point. Use `for: 2m` to require the condition to persist before alerting.

**One alert, one playbook.** Map each alert name to exactly one runbook. This keeps the ALERT_PLAYBOOK_MAP readable and ensures you know exactly what will run for each scenario.

**Idempotency everywhere.** Every playbook must be safe to run 10 times in a row. If it is not, a noisy alert will cause more damage than the original problem.

**Fail loudly, log everything.** When auto-remediation fails, the system must escalate to a human immediately. Silent failures are worse than no automation at all.

**Human gates for dangerous actions.** Deleting data, changing permissions, affecting multiple services simultaneously — these require human approval even if they could technically be automated.

**Verify before declaring success.** Every runbook must end with a health check that confirms the fix worked. A playbook that restarts a service and then confirms it is healthy is worth ten times more than one that only restarts.

The goal of AIOps is not to remove humans from operations. It is to remove humans from the boring, repetitive parts — so they are available for the genuinely complex, judgment-requiring incidents that automation cannot solve.

