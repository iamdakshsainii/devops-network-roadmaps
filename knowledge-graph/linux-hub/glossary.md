---
term: awk
slug: awk
cluster: linux
---
awk is a text processing tool that splits each input line into fields and applies pattern-action rules. It excels at extracting specific columns from structured text like logs, CSV files, and command output. awk is indispensable for log analysis and data transformation in shell scripts.

+++
## Understanding awk

### What Is awk in Simple Terms

While grep finds lines, awk processes fields within those lines. If grep is a filter, awk is a transformation engine. Every line of input is automatically split into fields ($1, $2, $3...) separated by whitespace (or a custom delimiter), and you write rules that process those fields.

`ps aux | awk '{print $2, $11}'` — prints just the PID and command name columns from ps output, discarding everything else.

### How It Works

```text
Input line: "rahul    1234  45.3  2.1  node index.js"

awk splits by whitespace:
  $1 = rahul       (user)
  $2 = 1234        (PID)
  $3 = 45.3        (CPU%)
  $4 = 2.1         (MEM%)
  $5 = node        (command)
  $6 = index.js    (argument)
  $NF = index.js   (last field)
  NR = line number
  NF = 6 (number of fields)
```

```text
+------------------------------------------+
| Input line:                              |
| rahul  1234  45.3  node index.js         |
+------------------------------------------+
                    |
     awk splits by whitespace (default)
                    |
                    v
+------------------------------------------+
| $1=rahul  $2=1234  $3=45.3  $NF=index.js|
| NR=line number    NF=field count         |
+------------------------------------------+
                    |
   awk '{print $1, $2}' (print fields 1,2)
                    |
                    v
+------------------------------------------+
| Output: rahul 1234                       |
+------------------------------------------+
```


### Practical Commands

```bash
## Print specific fields
ps aux | awk '{print $1, $2, $11}'     ## user, PID, command
df -h | awk '{print $5, $6}'           ## usage%, mount point

## Custom field separator
awk -F: '{print $1, $3}' /etc/passwd   ## username and UID
awk -F, '{print $1, $3}' data.csv      ## first and third CSV columns

## Conditional processing
ps aux | awk '$3 > 10 {print $2, $11}'  ## PIDs using >10% CPU
df -h | awk '$5+0 > 80 {print $6, $5}' ## filesystems >80% full

## BEGIN and END blocks
awk 'BEGIN {print "=== Report ==="} {sum += $3} END {print "Total CPU:", sum}' <(ps aux)

## Pattern matching
awk '/ERROR/ {print NR, $0}' /var/log/app.log     ## numbered error lines
awk '!/DEBUG/ {print}' /var/log/app.log            ## skip debug lines

## Formatted output
df -h | awk '{printf "%-20s %5s\n", $6, $5}'
## /                    62%
## /var                 45%

## Multi-field operations
## Count errors by service from structured logs:
## 2024-01-15 10:23:45 payment-api ERROR Connection failed
awk '/ERROR/ {errors[$3]++} END {for (svc in errors) print svc, errors[svc]}' /var/log/app.log

## Sum a column
awk '{sum += $2} END {print "Total:", sum}' numbers.txt

## Process only specific line range
awk 'NR==10,NR==20 {print}' /var/log/app.log
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Wrong field selected | `echo 'a b c' | awk '{print $2}'` | Test field splitting on simple input |
| Numeric comparison fails | `awk '$3+0 > 80'` | Force numeric with +0 |
| Multi-character separator | `awk -F '::' '{print $1}'` | -F accepts regex |

> 💡 **Tip:** `awk 'NR==1{print; next} !seen[$0]++{print}'` is the classic awk one-liner for removing duplicate lines while preserving the first occurrence and keeping the header row. Useful for deduplicating log entries.

> 📌 **Remember:** awk field numbering starts at $1. $0 is the entire line. $NF is always the last field regardless of how many fields there are. This makes `awk '{print $NF}'` reliable for extracting the last word/column even when the number of fields varies.
===
---
term: Bash
slug: bash
cluster: linux
---
Bash (Bourne Again Shell) is the default command-line shell on Linux servers. It is both an interactive shell for daily commands and a scripting language for automation. Bash scripts power CI/CD pipelines, deployment scripts, health checks, and server automation across the industry.

+++
## Understanding Bash

### What Is Bash in Simple Terms

Bash is the shell most Linux engineers spend their careers in. It is the prompt you see when you SSH into a server, the interpreter that runs your deployment scripts, and the language you use in CI/CD pipeline steps. Learning bash well is one of the highest-return investments in DevOps engineering.

### How It Works

```text
+------------------------------------------+
| Bash script: deploy.sh                   |
|                                          |
| #!/usr/bin/env bash                      |
| set -euo pipefail                        |
| IMAGE=$(build_image)                     |
| deploy $IMAGE                            |
+------------------------------------------+
                    |
          bash parses and executes
                    |
                    v
+------------------------------------------+
| Each command: fork + exec                |
| Variables: expanded before execution     |
| Errors: caught by set -e, script exits   |
+------------------------------------------+
```

**Bash strict mode -- the three lines every script needs:**

```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

## set -e   Exit immediately on any command failure
## set -u   Treat unset variables as errors
## set -o pipefail   Pipeline fails if any command fails
## IFS       Safer word splitting in for loops
```

### Practical Commands

```bash
## Check bash version
bash --version
## GNU bash, version 5.1.16

## Key bash features for DevOps:

## Command substitution
DATE=$(date +%Y%m%d)
HOSTNAME=$(hostname -f)

## Arithmetic
FILES=$((TOTAL - DELETED))

## String operations
FILENAME="deploy-2024-01-15.tar.gz"
BASENAME="${FILENAME%.tar.gz}"   ## remove suffix: deploy-2024-01-15
EXT="${FILENAME##*.}"             ## extension: gz
UPPER="${FILENAME^^}"             ## uppercase

## Arrays
SERVERS=("10.0.1.50" "10.0.1.51" "10.0.1.52")
for server in "${SERVERS[@]}"; do
  ssh "rahul@$server" 'sudo systemctl restart nginx'
done

## Functions
log() {
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

log "Deployment started"

## Error handling with trap
cleanup() {
  log "Cleaning up temporary files"
  rm -f /tmp/deploy.lock
}
trap cleanup EXIT

## Conditional with exit code
if systemctl is-active --quiet payment-api; then
  log "Service is running"
else
  log "Service is down, starting..."
  systemctl start payment-api
fi
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Script continues after error | Add `set -e` | Error handling not enabled |
| Unbound variable crash | Add `set -u` | Variable used before being set |
| Syntax error | `bash -n script.sh` | Check syntax without running |
| Logic error | `bash -x script.sh` | Trace execution line by line |

> 💡 **Tip:** Use `bash -x script.sh` to trace script execution. Every line is printed with a `+` prefix before it runs. This is the fastest way to find where a script is going wrong and what values variables actually contain at runtime.

> ⚠️ **Security:** Never use `eval` with user input or external data in bash scripts. `eval` executes arbitrary code and is the most common source of shell injection vulnerabilities. If you find yourself reaching for `eval`, there is almost always a safer approach using arrays, parameter expansion, or explicit parsing.
===
---
term: cron
slug: cron
cluster: linux
---
cron is a time-based job scheduler daemon that executes commands at specified intervals. Jobs are defined in crontab files using a five-field time syntax (minute, hour, day, month, weekday). It is the standard mechanism for backups, log rotation, and scheduled maintenance.

+++
## Understanding cron

### What Is cron in Simple Terms

cron is the Linux alarm clock for automated tasks. You tell it what to run and when, and it runs that command at exactly that time, every time, whether you are logged in or not. Backup at 1 AM every night: cron. Certificate renewal every 90 days: cron. Log cleanup every Sunday: cron.

### How It Works

```text
+------------------------------------------+
| crond daemon (runs continuously)         |
| Wakes up every minute                    |
| Checks all crontab files                 |
+------------------------------------------+
                    |
              match found
                    |
                    v
+------------------------------------------+
| Fork a child process                     |
| Set minimal environment                  |
| PATH=/usr/bin:/bin only                  |
| Execute the command as specified user    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Command output: emailed to user          |
| (unless redirected with >> logfile 2>&1) |
+------------------------------------------+
```

**Crontab time field syntax:**

```text
+---------- minute (0-59)
| +-------- hour (0-23)
| | +------ day of month (1-31)
| | | +---- month (1-12)
| | | | +-- day of week (0=Sun, 6=Sat)
| | | | |
* * * * *  command to execute

Special values:
*    every value
*/15 every 15 units (*/15 in minute = every 15 min)
1-5  range (1-5 in weekday = Mon through Fri)
1,15 specific values (1st and 15th of month)
```

### Practical Commands

```bash
## Edit personal crontab
crontab -e

## List current crontab
crontab -l

## Common crontab examples:
## Run backup daily at 1 AM
0 1 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1

## Health check every 5 minutes
*/5 * * * * /opt/scripts/health-check.sh

## Log cleanup every Sunday at 3 AM
0 3 * * 0 find /var/log/app -name '*.log' -mtime +30 -delete

## First day of month at midnight
0 0 1 * * /opt/scripts/monthly-report.sh

## Weekdays at 9 AM
0 9 * * 1-5 /opt/scripts/morning-check.sh

## System-wide cron jobs
ls /etc/cron.d/        ## arbitrary schedules
ls /etc/cron.daily/    ## runs daily
ls /etc/cron.hourly/   ## runs hourly

## Special shortcuts
@reboot /opt/scripts/startup.sh   ## run once at boot
@daily  /opt/scripts/daily.sh     ## equivalent to 0 0 * * *
@hourly /opt/scripts/hourly.sh    ## equivalent to 0 * * * *

## Debug PATH issues
## Add temporarily to see cron environment:
* * * * * env > /tmp/cron-env.txt
## Then: cat /tmp/cron-env.txt | grep PATH
## PATH=/usr/bin:/bin  <- much less than your interactive PATH

## Verify cron is running
systemctl status cron    ## Debian/Ubuntu
systemctl status crond   ## RHEL
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Job not running | `systemctl status cron` | cron daemon running? |
| Job runs manually but not in cron | Check PATH in script | Use absolute paths |
| No output or errors | Add `>> /tmp/job.log 2>&1` | Redirect output to file |
| Job runs twice | Check /etc/cron.d/ too | Duplicate entries in different files |

> 🔴 **Common Mistake:** Using relative paths or commands not in cron's PATH. cron runs with a minimal PATH (`/usr/bin:/bin`). Commands in `/usr/local/bin`, `/snap/bin`, or other directories will not be found. Always use absolute paths like `/usr/local/bin/node` instead of just `node`.

> 📌 **Remember:** `crontab -r` removes ALL cron jobs with no confirmation and no undo. It is one typo away from `crontab -e`. If you accidentally run it, immediately check if you have a backup and restore with `crontab backup-file`. Consider aliasing `crontab` to `crontab -i` in your shell config to always prompt before removing.
===
---
term: Daemon
slug: linux-daemon
cluster: linux
---
A daemon is a background process that runs continuously without a controlling terminal, typically started at boot and providing a service to other processes or the system. Common daemons include sshd (SSH server), nginx (web server), and cron (job scheduler).

+++
## What Is a Daemon in Simple Terms

A daemon is a background worker. It starts when the system boots, runs quietly in the background, and waits to do its job. It has no terminal — it is not connected to any user session. It does not stop when you log out.

The name comes from Greek mythology (daemons were helpful spirits that worked invisibly). In Unix, the naming convention is to append 'd' to the service name: `sshd` (SSH daemon), `nginx` (the 'd' is implied by convention), `cron` becomes `crond` on RedHat systems, `postgresql` runs as the `postgres` daemon.

### How It Works

Traditional daemons used a "double fork" technique to detach from the terminal. With systemd, this is no longer necessary — systemd manages the process lifecycle directly.

```text
Traditional daemon startup (pre-systemd):
    1. Fork a child process
    2. Parent exits (terminal returns to user)
    3. Child calls setsid() -- new session, no controlling terminal
    4. Child forks again (optional, prevents reacquiring terminal)
    5. Grandchild is the actual daemon
    6. Close stdin, redirect stdout/stderr to /dev/null or log file
    7. Write PID to /var/run/service.pid
    8. Start doing work

Modern systemd daemon startup:
    1. Write a [Service] unit file with Type=simple
    2. systemd runs ExecStart directly
    3. systemd handles PID tracking, logging, restart
    4. No double fork needed
    5. Logs go to journald automatically
```

**Common production daemons:**

```text
sshd          SSH server -- accepts incoming connections
nginx         Web server / reverse proxy
apostgres     PostgreSQL database server
redis-server  Redis cache/database
docker        Docker daemon -- manages containers
kubelet       Kubernetes node agent
prometheus    Metrics collection
journald      Log collection (part of systemd)
cron/crond    Job scheduler
fail2ban      Brute-force protection
auditd        Security audit logging
```

**How systemd manages daemon lifecycle:**

```text
State machine for a daemon:

    +----------+
    | inactive |  Unit is not running
    +----------+
         |
         | systemctl start
         v
    +----------+
    |activating|  Starting up
    +----------+
         |
         | started successfully
         v
    +----------+
    |  active  |  Running normally
    +----------+
         |
         | crash or systemctl stop
         v
    +----+-----+
    |deactivate|  Stopping
    +----------+
         |
         | Restart=on-failure if crashed
         v
    +----------+
    | inactive |  or back to activating
    +----------+
```

### Practical Commands

```bash
## List all running daemons (services)
systemctl list-units --type=service --state=running

## See which daemons start at boot
systemctl list-unit-files --type=service --state=enabled

## Check if a daemon is running
systemctl is-active nginx
## active

## Check if a daemon starts at boot
systemctl is-enabled nginx
## enabled

## See daemon resource usage
systemctl status nginx
## shows memory, CPU, PID, and recent logs

## Prevent a daemon from running (mask it)
sudo systemctl mask nginx
## nginx.service is now masked -- cannot be started at all
## even by other services

sudo systemctl unmask nginx
## removes the mask

## See all failed daemons
systemctl list-units --type=service --state=failed

## View daemon logs
journalctl -u nginx -f  ## follow live
journalctl -u nginx --since today  ## today's logs
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Daemon not starting | `journalctl -u name -n 30` | Error in startup sequence |
| Daemon uses excessive memory | `systemctl status name` | Memory field in status |
| Multiple instances running | `pgrep -c processname` | Count > expected |
| Daemon cannot bind to port | `journalctl -u name | grep bind` | Port already in use or permission denied |

> 💡 **Tip:** `systemctl mask servicename` is stronger than `systemctl disable`. Disabled means "don't start at boot" but another service can still start it. Masked creates a symlink to `/dev/null`, making it impossible to start by any means until unmasked. Use masking for services you never want to run — like telnet or ftp daemons that should not exist on production servers.

> 📌 **Remember:** A daemon has no terminal. Its stdout and stderr go nowhere by default unless configured. With systemd, they are captured by journald automatically. With traditional daemons, they redirect to log files or `/dev/null`. If a daemon is silent when it should be logging, check where its output is going — it may be writing to a file you have not checked.
===
---
term: Environment Variable
slug: environment-variable
cluster: linux
---
An environment variable is a named value stored in a process's environment that child processes inherit. Environment variables configure application behaviour without hardcoding values. They are the standard method for passing configuration, secrets, and runtime settings to processes.

+++
## Understanding Environment Variables

### What Is an Environment Variable in Simple Terms

Every running process on Linux has a set of key-value pairs called its environment. These are not part of the code — they are external configuration that the process can read at runtime. `DATABASE_URL`, `NODE_ENV`, `PORT`, `AWS_REGION` — all of these are typically environment variables.

This is why the same Docker container can run in development (NODE_ENV=development) and production (NODE_ENV=production) without any code changes — only the environment changes.

### How It Works

```text
+------------------------------------------+
| Parent process environment               |
| NODE_ENV=production                      |
| PORT=4000                                |
| DB_HOST=10.0.2.100                       |
+------------------------------------------+
                    |
              fork() + exec()
                    |
                    v
+------------------------------------------+
| Child process inherits all variables     |
| NODE_ENV=production  <- inherited        |
| PORT=4000            <- inherited        |
| DB_HOST=10.0.2.100   <- inherited        |
+------------------------------------------+
```

### Practical Commands

```bash
## View all environment variables
env
printenv

## View a specific variable
echo $NODE_ENV
printenv NODE_ENV

## Set a shell variable (local to current shell, NOT inherited)
MY_VAR=hello
echo $MY_VAR  ## works
bash -c 'echo $MY_VAR'  ## empty -- not exported

## Export a variable (becomes environment variable, inherited by children)
export MY_VAR=hello
bash -c 'echo $MY_VAR'  ## hello -- now inherited

## Set and export in one line
export NODE_ENV=production
export PORT=4000
export DB_HOST=10.0.2.100

## Unset a variable
unset MY_VAR

## Set variable for ONE command only (does not persist)
NODE_ENV=staging node server.js
## NODE_ENV is staging only for this command
echo $NODE_ENV  ## whatever it was before

## Load from a .env file
export $(cat .env | grep -v '^#' | xargs)

## Check in a running process
cat /proc/1234/environ | tr '\0' '\n' | grep NODE_ENV

## Variable expansion modifiers
echo ${MY_VAR:-default}   ## use default if MY_VAR unset or empty
echo ${MY_VAR:=default}   ## assign default if MY_VAR unset
echo ${MY_VAR:?"error"}   ## exit with error if MY_VAR unset
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| App ignores env var | `printenv VAR_NAME` | Variable not exported |
| Var set but child does not see | `export VARNAME` | Must export, not just assign |
| Secret in env visible to others | `cat /proc/PID/environ` | Anyone with access can read it |

> ⚠️ **Security:** Environment variables are visible to any user who can read `/proc/PID/environ` for that process. Never store long-lived secrets like private keys in environment variables for long-running production processes. Use a secrets manager (Vault, AWS Secrets Manager) and inject secrets as files instead.

> 📌 **Remember:** `export` is what makes a shell variable into an environment variable. Without `export`, the variable exists only in the current shell and is not passed to any child processes, scripts, or commands you run.
===
---
term: File Descriptor
slug: file-descriptor
cluster: linux
---
A file descriptor is a non-negative integer that the Linux kernel assigns to an open file, socket, pipe, or device. Every process has a table of file descriptors. 0 is stdin, 1 is stdout, 2 is stderr. All I/O in Linux happens through file descriptors.

+++
## What Is a File Descriptor in Simple Terms

When you open a file, the kernel does not give you the file directly. It gives you a numbered ticket — a file descriptor. To read or write, you present your ticket. When you are done, you close the ticket (close the file descriptor) and it becomes available for reuse.

This abstraction is what makes Unix so elegant: files, network sockets, pipes, and devices are all represented the same way. The same `read()` and `write()` system calls work on all of them.

### How It Works

Every process has its own file descriptor table. The kernel maintains a system-wide open file table that the process tables reference.

    Process file descriptor table:
    +----+----------------------------------------+
    | FD | Points to                              |
    +----+----------------------------------------+
    |  0 | stdin (keyboard or pipe input)         |
    |  1 | stdout (terminal or pipe output)       |
    |  2 | stderr (terminal error output)         |
    |  3 | /var/log/app.log (opened by the app)   |
    |  4 | socket (TCP connection to database)    |
    |  5 | /etc/config.yaml (config file)         |
    +----+----------------------------------------+

**The three standard file descriptors:**

```text
0  stdin   Standard Input
          Default: keyboard in interactive shell
          In scripts: first positional input

1  stdout  Standard Output
          Default: terminal screen
          Redirect: command > file.txt

2  stderr  Standard Error
          Default: terminal screen (separate from stdout)
          Redirect: command 2> errors.txt
```

**I/O redirection uses file descriptors:**

```bash
## Redirect stdout (fd 1) to file
command > output.txt
command 1> output.txt  ## same thing

## Redirect stderr (fd 2) to file
command 2> errors.txt

## Redirect both stdout and stderr to same file
command > all.txt 2>&1
## 2>&1 means: redirect fd 2 to wherever fd 1 is currently pointing

## Append
command >> output.txt

## Discard output
command > /dev/null         ## discard stdout
command 2> /dev/null        ## discard stderr
command > /dev/null 2>&1    ## discard both

## Redirect stdin from file
command < input.txt

## Here-document: inline stdin
cat << 'EOF'
This is line 1
This is line 2
EOF
```

### Practical Commands

```bash
## List open file descriptors for a process
ls -la /proc/$$/fd/
## Shows stdin, stdout, stderr and any open files

## List open files for all processes (verbose)
lsof

## List open files for a specific process
lsof -p 1234

## List open files by a specific user
lsof -u www-data

## Find which process has a file open
lsof /var/log/nginx/access.log

## Find processes with deleted files still open
lsof | grep deleted
## These files consume disk space but show as deleted in ls

## Check file descriptor limit
ulimit -n
## Typical: 1024 (too low for high-traffic servers)

## Increase limit for current session
ulimit -n 65536

## Set system-wide limit in /etc/security/limits.conf
cat /etc/security/limits.conf
## www-data soft nofile 65536
## www-data hard nofile 65536

## Check current usage for a process
cat /proc/1234/limits | grep 'open files'
ls /proc/1234/fd | wc -l  ## count open FDs
```

**Too many open files error:**

```text
Error: EMFILE: too many open files
Error: accept4: Too many open files

This means the process has hit its file descriptor limit.
Each network connection uses one file descriptor.
A busy web server handling 10000 connections needs
at least 10000 file descriptors plus more for log files,
configuration files, and other resources.
```

```bash
## Increase for nginx in /etc/nginx/nginx.conf
worker_rlimit_nofile 65536;

## Increase for systemd services in unit file
[Service]
LimitNOFILE=65536

## Verify the service picked up the new limit
cat /proc/$(pidof nginx)/limits | grep 'open files'
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| "Too many open files" error | `lsof -p PID | wc -l` | Current FD count vs limit |
| Disk space not freed after delete | `lsof | grep deleted` | Process holding file open |
| Cannot delete file in use | `lsof filename` | Process with file open |
| High FD usage | `ls /proc/PID/fd | wc -l` | Leaking file descriptors |

> 💡 **Tip:** When a file is deleted but disk space is not freed, a process still has the file descriptor open. The data blocks are not released until all file descriptors referencing the file are closed. `lsof | grep deleted` finds these. Restarting the process closes its file descriptors and frees the space.

> 📌 **Remember:** File descriptor exhaustion is a common cause of production failures in high-traffic services. The default limit of 1024 is appropriate for a developer laptop but completely inadequate for a production web server handling thousands of concurrent connections. Always increase the limit as part of production configuration.
===
---
term: File Permissions
slug: linux-file-permissions-term
cluster: linux
---
Linux file permissions control which users can read, write, or execute a file using a three-level model: owner, group, and other. Each level has three bits that can be independently set, represented as rwxr-xr-- or in octal as 754.

+++
## What Are File Permissions in Simple Terms

Every file on a Linux system has a lock with three sets of keys. The first set belongs to the owner — the user who created the file or was assigned ownership. The second set belongs to the group — a collection of users who share access. The third set is for everyone else on the system.

For each set of keys, there are three doors: read (look inside), write (change contents), and execute (run as a program). A permission is simply which doors which key set can open.

### How It Works

The permission model is stored in the inode as a 12-bit value. The first 9 bits are the basic permissions (3 per level). The final 3 are the special bits (setuid, setgid, sticky).

**Reading the full permission string:**

    -  r  w  x  r  -  x  r  -  -
    |  |        |  |        |  |
    |  +--own---+  +--grp---+  +--other--+
    |
    +-- type: - file, d dir, l link

    r (read)    = 4
    w (write)   = 2
    x (execute) = 1
    - (none)    = 0

    Owner: rwx = 7
    Group: r-x = 5
    Other: r-- = 4
    Octal: 754

**What each permission does by context:**

```text
For regular files:
  r = open and read the file contents
  w = modify or truncate the file contents
  x = execute as a program or script

For directories:
  r = list the directory contents (ls)
  w = create, rename, or delete files inside
  x = enter the directory (cd) and access files inside

Note: directory x (traverse) is required to access
anything inside, even if you have r on the files.
```

**chmod — changing permissions:**

```bash
## Symbolic mode
chmod u+x script.sh          ## add execute to owner
chmod go-w file.txt          ## remove write from group and other
chmod a=r readme.txt         ## set everyone to read only
chmod u+x,g=r,o= private.sh  ## owner executes, group reads, other nothing

## Octal mode (faster once learned)
chmod 644 config.txt    ## -rw-r--r--
chmod 755 script.sh     ## -rwxr-xr-x
chmod 600 private.key   ## -rw-------
chmod 700 ~/.ssh/       ## drwx------

## Recursive (all files in directory)
chmod -R 644 /var/www/html/
chmod -R 755 /var/www/html/
## Better: set files 644 and dirs 755 separately
find /var/www/html/ -type f -exec chmod 644 {} \;
find /var/www/html/ -type d -exec chmod 755 {} \;
```

**Special permission bits:**

```bash
## Setuid: file runs as its owner, not the caller
ls -la /usr/bin/passwd
## -rwsr-xr-x 1 root root -- the 's' in owner execute position = setuid
## passwd needs root to modify /etc/shadow, but any user runs it
chmod u+s filename   # or chmod 4755 filename

## Setgid on directory: new files inherit directory group
chmod g+s /shared/team-dir/
## All files created here get the directory's group automatically

## Sticky bit on directory: only file owner can delete their files
ls -la /tmp
## drwxrwxrwt -- the 't' in other execute position = sticky
## You can write to /tmp but cannot delete others' files
chmod +t /shared/public/
```

### Practical Commands

```bash
## View permissions
ls -la filename
stat filename

## Change permissions
chmod 644 file
chmod u+x script.sh
chmod -R 755 directory/

## Change owner
chown user file
chown user:group file
chown -R user:group directory/

## Check umask (default permission mask)
umask

## Find files with specific permissions
find / -perm 777 -type f 2>/dev/null      ## world-writable files
find / -perm -4000 -type f 2>/dev/null    ## setuid binaries
find / -perm -2000 -type f 2>/dev/null    ## setgid binaries
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Permission denied reading file | `ls -la filename` | Does user have r bit? |
| Cannot execute script | `ls -la script.sh` | Does user have x bit? |
| SSH key rejected | `ls -la ~/.ssh/` | Key file should be 600, dir 700 |
| Web server 403 Forbidden | `ls -la /var/www/html/` | www-data needs r and x on path |

> 💡 **Tip:** When you get a permission denied error, check every directory in the path, not just the file. If any directory in `/var/www/html/app/index.html` is missing the execute bit for the web server user, the request fails even if the file itself has correct permissions.

> ⚠️ **Security:** Audit setuid and setgid files regularly on production servers. They run with elevated privileges regardless of who calls them. An unexpected setuid binary is a major security red flag: `find / -perm -4000 -type f 2>/dev/null`.
===
---
term: Filesystem
slug: linux-filesystem
cluster: linux
---
A filesystem is the method an operating system uses to organise, store, and retrieve files on a storage device. Linux uses ext4 and XFS most commonly in production, plus virtual filesystems like /proc and /sys that exist only in memory.

+++
## What Is a Filesystem in Simple Terms

Imagine a massive library. The books are your data. The filesystem is the cataloguing system — the rules for how books are labelled, where they go on shelves, and how you find them again. Without it, every piece of data would be indistinguishable from every other.

A filesystem answers three fundamental questions: where is the data stored on disk, what is it called, and who is allowed to access it.

### How It Works

Linux sits a **Virtual File System (VFS)** layer between the kernel and actual storage. VFS provides a single consistent interface for all filesystem types. Applications call `open()`, `read()`, `write()` — they never need to know whether the data is on ext4, XFS, NFS, or a kernel virtual filesystem.

    Application (nginx, postgres, node)
    |
    v
    VFS (Virtual File System) -- unified interface
    |
    +----+----+----+----+
    |    |    |    |    |
    v    v    v    v    v
    ext4 xfs  nfs  proc sys
    (disk filesystem)  (virtual)

**Common Linux filesystems:**

```text
ext4    Most common for system partitions
        Journaling, good performance, backward compatible

XFS     High-performance, large file handling
        Default on RHEL/CentOS, Amazon Linux
        Better for large files and parallel I/O

tmpfs   RAM-backed filesystem
        /tmp and /run are usually tmpfs
        Fast but cleared on reboot

/proc   Virtual — kernel process and system info
/sys    Virtual — kernel hardware interface
/dev    Virtual — device file representation

NFS     Network filesystem — remote storage over network
extended (ZFS, Btrfs)  Advanced features but less common
```

**Mounting — attaching a filesystem:**

Linux has one directory tree starting at `/`. Every filesystem must be **mounted** at a mount point — a directory in that tree — before its files are accessible.

```bash
## Show all mounted filesystems
df -h
## Filesystem      Size  Used Avail Use% Mounted on
## /dev/xvda1       20G   12G  7.5G  62% /
## tmpfs           1.9G  1.2M  1.9G   1% /tmp
## /dev/xvdb1      100G   45G   55G  45% /data

## Show filesystem type
df -Th
## Filesystem     Type   Size  Used Avail Use% Mounted on
## /dev/xvda1     ext4    20G   12G  7.5G  62% /
## tmpfs          tmpfs  1.9G  1.2M  1.9G   1% /tmp

## Mount a device manually
sudo mount /dev/sdb1 /mnt/data

## Unmount
sudo umount /mnt/data
```

**Persistent mounts in /etc/fstab:**

```text
## /etc/fstab format:
## device    mountpoint  fstype  options         dump  pass
/dev/xvda1   /           ext4    defaults         0     1
/dev/xvdb1   /data       xfs     defaults,noatime 0     2
tmpfs        /tmp        tmpfs   defaults,size=2G 0     0
```

**Checking and repairing filesystems:**

```bash
## Check filesystem health (must be unmounted or read-only)
sudo fsck -n /dev/sdb1   ## -n = dry run, check only

## Force check on next reboot
sudo touch /forcefsck

## Show inode usage (can fill up before disk space runs out)
df -i
## Filesystem      Inodes  IUsed   IFree IUse% Mounted on
## /dev/xvda1     1310720  45231 1265489    4% /
```

### Practical Commands

```bash
## Check disk space across all filesystems
df -h

## Check inode usage (separate from disk space)
df -i

## Show filesystem type
df -Th

## Find filesystem type of a specific path
stat -f /var/log/

## Check what filesystem type a device uses
file -sL /dev/xvda1

## List block devices and their filesystems
lsblk -f
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Disk full errors | `df -h` | Filesystem at 100% Use% |
| Cannot create files despite disk space | `df -i` | Inode count at 100% IUse% |
| Filesystem read-only unexpectedly | `dmesg | grep error` | Kernel detected corruption, remounted read-only |
| Mount point missing after reboot | `cat /etc/fstab` | Mount entry missing or wrong device name |

> 💡 **Tip:** A filesystem can be completely full of inodes even when disk space is available. This happens with directories containing millions of small files (like email spools or build caches). Always check `df -i` alongside `df -h`.

> 📌 **Remember:** `/proc`, `/sys`, and `/dev` are not real filesystems. They have no files on disk. The kernel generates their contents in memory. You cannot run out of disk space from files in these directories.
===
---
term: grep
slug: grep
cluster: linux
---
grep (Global Regular Expression Print) searches files or stdin for lines matching a pattern and prints matching lines. It is the standard tool for filtering log files, searching code, and extracting information from command output in Linux environments.

+++
## Understanding grep

### What Is grep in Simple Terms

grep reads input line by line and prints only the lines that match a pattern. The pattern can be a simple string or a regular expression. It is the first tool to reach for when you need to find something in a log file, config file, or command output.

`grep 'ERROR' /var/log/app.log` — prints every line containing ERROR. Simple, fast, and handles files of any size.

```text
+------------------------------------------+
| Input: /var/log/app.log (1000 lines)     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| grep -E 'ERROR|FATAL' -n -A 2            |
| Reads line by line                       |
| Evaluates regex against each line        |
+------------------------------------------+
                    |
              match found
                    |
                    v
+------------------------------------------+
| Output: matching lines + line numbers    |
| 42:2024-01-15 ERROR Connection failed    |
| 43:  at payment.js:123                   |
+------------------------------------------+
```


### Practical Commands

```bash
## Basic pattern search
grep 'ERROR' /var/log/app.log

## Case-insensitive search
grep -i 'error' /var/log/app.log

## Invert match (lines NOT containing pattern)
grep -v 'DEBUG' /var/log/app.log

## Show line numbers
grep -n 'ERROR' /var/log/app.log

## Count matching lines
grep -c 'ERROR' /var/log/app.log

## Show filenames only (useful with multiple files)
grep -l 'ERROR' /var/log/*.log

## Recursive search through directories
grep -r 'database_url' /etc/
grep -r 'API_KEY' /opt/apps/ --include='*.py'

## Show context: 3 lines before and after match
grep -B 3 -A 3 'CRITICAL' /var/log/app.log

## Extended regex (alternation, +, ?)
grep -E 'ERROR|FATAL|CRITICAL' /var/log/app.log
grep -E 'error[0-9]+' /var/log/app.log

## Perl regex (lookahead, lookbehind)
grep -P '(?<=user_id=)\d+' /var/log/app.log

## Quiet mode (exit code only, no output)
if grep -q 'FATAL' /var/log/app.log; then
  echo "Fatal errors found!"
fi

## Search compressed files
zgrep 'ERROR' /var/log/app.log.gz

## Common production log analysis patterns:

## Count errors by hour
grep 'ERROR' /var/log/app.log | awk '{print $1, $2}' | cut -c1-13 | sort | uniq -c

## Find IPs with most failed logins
grep 'Failed password' /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn | head -10

## Extract all unique error messages
grep 'ERROR' /var/log/app.log | sed 's/.*ERROR: //' | sort | uniq -c | sort -rn
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Pattern not matching | `echo 'test' | grep 'pattern'` | Test pattern on simple input first |
| Too many results | Add `-v` or more specific pattern | Filter out unwanted lines |
| Binary file skipped | `grep -a` or `strings file | grep` | Binary files need -a flag |

> 💡 **Tip:** `grep -E` (extended regex) is almost always better than basic `grep` for production log analysis. It supports `|` for alternation, `+` for one-or-more, and `?` for optional — without needing to escape them. Use `grep -E 'ERROR|WARN|FATAL'` instead of `grep 'ERROR\|WARN\|FATAL'`.

> 📌 **Remember:** `grep` exit code 0 means matches found, exit code 1 means no matches, exit code 2 means an error occurred. This makes `grep -q pattern file` perfect for conditionals in scripts — it exits immediately on first match without printing anything.
===
---
term: Inode
slug: inode
cluster: linux
---
An inode is a data structure in a Linux filesystem that stores metadata about a file — its permissions, owner, size, and data block locations — but not its filename. The filename lives in a directory entry that points to the inode number.

+++
## What Is an Inode in Simple Terms

Think of a library again. The inode is the library card — it contains all the information about a book (author, size, location on shelves, who can borrow it) but not the title. The title is written on a separate index card (the directory entry) that says "the book called X is at library card number 12345."

This separation is what makes hard links possible: two different titles (filenames) can point to the same library card (inode) — the same actual file content.

### How It Works

Every file and directory has exactly one inode. Every inode has a unique number within its filesystem. Directory entries map filenames to inode numbers.

    Directory /etc/
    +-------------------------+
    | hostname  -> inode 1234 |
    | hosts     -> inode 1235 |
    | passwd    -> inode 1236 |
    | shadow    -> inode 1237 |
    +-------------------------+

    Inode 1235 (hosts file)
    +-----------------------------+
    | Permissions: 644            |
    | Owner UID: 0 (root)         |
    | Group GID: 0 (root)         |
    | Size: 221 bytes             |
    | Last modified: Jan 15 09:00 |
    | Links: 1 (number of names)  |
    | Data blocks: [block 48291]  |
    +-----------------------------+

**What an inode stores:**

```text
Permissions (the 10-character rwxr-xr-x string)
Owner (UID number)
Group (GID number)
File size in bytes
Timestamps: access (atime), modify (mtime), change (ctime)
Link count (how many directory entries point to this inode)
Pointers to data blocks on disk

What it does NOT store:
  - The filename (that is in the directory entry)
  - The file content (that is in data blocks)
```

**Hard links — two names, one inode:**

```bash
## Create a hard link
ln /etc/hosts /tmp/hosts-hardlink

## Both names point to the same inode
ls -lai /etc/hosts /tmp/hosts-hardlink
## 1235 -rw-r--r-- 2 root root 221 Jan 15 /etc/hosts
## 1235 -rw-r--r-- 2 root root 221 Jan 15 /tmp/hosts-hardlink
## Note: same inode number (1235), link count is 2

## Modifying one modifies both (same file)
echo "127.0.0.2 test" >> /tmp/hosts-hardlink
cat /etc/hosts  ## shows the change

## Deleting one does not delete the data
rm /tmp/hosts-hardlink  ## link count drops to 1
cat /etc/hosts  ## still works
```

**Symbolic links — a file that points to a name:**

```bash
## Create a symbolic link
ln -s /etc/hosts /tmp/hosts-symlink

## The symlink has its own inode
ls -lai /etc/hosts /tmp/hosts-symlink
## 1235 -rw-r--r-- 1 root root 221 Jan 15 /etc/hosts
## 9876 lrwxrwxrwx 1 root root  10 Jan 15 /tmp/hosts-symlink -> /etc/hosts
## Different inode numbers

## Symlink stores the target path, not the content
readlink /tmp/hosts-symlink
## /etc/hosts

## If target is deleted, symlink breaks
rm /etc/hosts
cat /tmp/hosts-symlink  ## Error: No such file or directory
```

### Practical Commands

```bash
## Show inode number with ls
ls -lai /etc/hosts
## First column is inode number

## Show inode info with stat
stat /etc/hosts
## File: /etc/hosts
## Size: 221          Blocks: 8      IO Block: 4096  regular file
## Device: 202ah/522d  Inode: 1235    Links: 1
## Access: (0644/-rw-r--r--)  Uid: (0/root)  Gid: (0/root)

## Check inode usage across filesystem
df -i
## Shows IUsed and IFree per filesystem

## Find files by inode number (useful for finding hard links)
find / -inum 1235 2>/dev/null

## Find files with multiple hard links (inode link count > 1)
find /etc -links +1 -type f
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Cannot create files, disk not full | `df -i` | IUse% at 100% — inode exhaustion |
| Two files always identical | `ls -lai both-files` | Same inode number = hard links |
| File deleted but disk space not freed | `lsof | grep deleted` | Process still has file open |
| Symlink not working | `readlink -f symlinkname` | Target path does not exist |

> 💡 **Tip:** Inode exhaustion is more common than you might expect on servers running many small files — email servers, log servers, build systems. A mailbox directory with 2 million tiny email files can exhaust inodes even when gigabytes of disk space remain. Monitor `df -i` alongside `df -h`.

> 📌 **Remember:** When a process deletes a file, it decrements the inode link count. The disk space is only freed when the link count reaches zero AND no process has the file open. That is why `lsof | grep deleted` finds files that are deleted but still consuming disk space.

> ⚠️ **Security:** Hard links cannot cross filesystem boundaries. A hard link to `/etc/shadow` from `/tmp` is impossible if they are on different filesystems. This is an intentional security constraint — it prevents users from creating hard links to files they do not own.
===
---
term: iptables
slug: iptables
cluster: linux
---
iptables is the user-space command-line tool for configuring the Linux kernel's netfilter packet filtering framework. It organises rules into tables (filter, nat, mangle) and chains (INPUT, OUTPUT, FORWARD) that evaluate every network packet passing through the system.

+++
## Understanding iptables

### What Is iptables in Simple Terms

iptables is the traditional way to write firewall rules on Linux. It talks directly to the kernel's netfilter system and gives you precise control over exactly what happens to every network packet. Modern tools like ufw and firewalld are frontends that write iptables rules for you — but understanding iptables directly is essential for debugging, for working with Docker, and for production systems where the automatic tools create unexpected rules.

### How It Works

```text
+------------------------------------------+
| Tables and Chains                        |
|                                          |
| filter table (default -- allow/block)    |
|   INPUT   -- packets destined for host   |
|   OUTPUT  -- packets from host           |
|   FORWARD -- packets routed through host |
|                                          |
| nat table (address translation)          |
|   PREROUTING  -- before routing decision |
|   POSTROUTING -- after routing decision  |
|                                          |
| mangle table (packet modification)       |
+------------------------------------------+
```

**Rule anatomy:**

```text
iptables  -A INPUT  -p tcp  --dport 22  -s 10.0.0.0/8  -j ACCEPT
|          |         |       |            |               |
tool      chain    protocol  dest port   source IP      action

Actions:
  ACCEPT   -- allow the packet
  DROP     -- silently discard
  REJECT   -- discard and send ICMP error back
  LOG      -- log to syslog and continue
```

### Practical Commands

```bash
## View current rules
sudo iptables -L -n -v
## -L list  -n numeric (no DNS lookup)  -v verbose (packet counts)

## View with line numbers (needed for deletion)
sudo iptables -L INPUT -n -v --line-numbers

## Basic production ruleset -- apply in order
## 1. Allow established connections (stateful -- critical for performance)
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

## 2. Allow loopback
sudo iptables -A INPUT -i lo -j ACCEPT

## 3. Allow SSH from internal network only
sudo iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/8 -j ACCEPT

## 4. Allow HTTPS from anywhere
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

## 5. Set default policy to DROP
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

## Delete a rule by line number
sudo iptables -D INPUT 3

## Flush all rules (CAREFUL -- removes all rules)
sudo iptables -F

## Save rules so they survive reboot
sudo apt install iptables-persistent
sudo iptables-save > /etc/iptables/rules.v4

## Restore rules
sudo iptables-restore < /etc/iptables/rules.v4

## See what Docker added
sudo iptables -L DOCKER -n -v
sudo iptables -L DOCKER-USER -n -v  ## add your rules here to affect Docker
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| All traffic blocked | `sudo iptables -L -n` | Default policy is DROP with no allow rules |
| Rules lost on reboot | `sudo iptables-save > /etc/iptables/rules.v4` | Rules not persisted |
| Docker bypassing rules | `sudo iptables -L DOCKER-USER` | Add rules to DOCKER-USER chain |
| Connection tracking full | `sudo conntrack -L | wc -l` | nf_conntrack table overflow |

> 💡 **Tip:** Add custom rules that affect Docker-exposed ports to the `DOCKER-USER` chain, not the `INPUT` chain. Docker inserts its rules before `INPUT`, so `INPUT` rules do not affect Docker-managed ports. The `DOCKER-USER` chain is evaluated before Docker's own rules.

> 📌 **Remember:** iptables rules are ephemeral by default — they are lost on reboot. Always save rules with `iptables-save` after confirming they work correctly. Use `iptables-persistent` on Debian/Ubuntu to automate restoration at boot.
===
---
term: Linux Firewall
slug: linux-firewall
cluster: linux
---
A Linux firewall controls which network packets are allowed into, out of, or through a server using rules evaluated by the kernel's netfilter framework. Tools like iptables, nftables, and ufw write rules into netfilter. The default-deny model blocks all traffic not explicitly permitted.

+++
## Understanding Linux Firewalls

### What Is a Linux Firewall in Simple Terms

A firewall is a gatekeeper for network traffic. Every packet arriving at or leaving a server passes through the firewall's ruleset. The firewall checks each packet against its rules in order and takes an action: ACCEPT (let it through), DROP (silently discard), or REJECT (discard and notify sender).

Without a firewall, every port on every service on the server is reachable by anyone on the internet. With a firewall configured with default-deny, only explicitly permitted traffic gets through.

### How It Works

```text
+------------------------------------------+
| Packet arrives at server                 |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| INPUT chain rules (top to bottom)        |
| Rule 1: Allow SSH from 10.0.0.0/8 -> OK |
| Rule 2: Allow HTTPS from any -> OK       |
| Rule 3: Allow established connections    |
| Default: DROP (no match = blocked)       |
+------------------------------------------+
                    |
              match found
                    |
          ACCEPT or DROP/REJECT
```

**Three layers in production:**

```text
+------------------------------------------+
| Cloud Security Group (AWS/GCP/Azure)     |
| First layer -- blocks before reaching VM |
+------------------------------------------+
| Host Firewall (iptables/ufw/nftables)    |
| Second layer -- on the server itself     |
+------------------------------------------+
| Application firewall (nginx, AppArmor)   |
| Third layer -- at the application level  |
+------------------------------------------+
```

### Practical Commands

```bash
## UFW (Uncomplicated Firewall) -- Ubuntu/Debian standard

## Check status
sudo ufw status verbose

## Enable with default-deny incoming
sudo ufw default deny incoming
sudo ufw default allow outgoing

## Allow specific services
sudo ufw allow 22/tcp          ## SSH
sudo ufw allow 80/tcp          ## HTTP
sudo ufw allow 443/tcp         ## HTTPS
sudo ufw allow 5432/tcp        ## PostgreSQL

## Allow from specific IP only
sudo ufw allow from 10.0.0.0/8 to any port 22
sudo ufw allow from 52.66.1.100 to any port 5432

## Enable the firewall
sudo ufw enable

## View rules with numbers (for deletion)
sudo ufw status numbered

## Delete a rule by number
sudo ufw delete 3

## iptables -- lower level, more powerful
sudo iptables -L -n -v        ## list all rules
sudo iptables -L INPUT -n -v  ## list INPUT chain

## Save rules permanently
sudo iptables-save > /etc/iptables/rules.v4
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Service unreachable | `sudo ufw status` | Port not allowed in firewall |
| SSH locked out | Boot into recovery mode | Allow port 22 from your IP |
| Docker ports bypassing ufw | `sudo iptables -L DOCKER` | Docker modifies iptables directly |
| Rule not taking effect | `sudo ufw reload` | Reload after changes |

> 🔴 **Common Mistake:** Docker bypasses ufw. When you run `docker run -p 80:80`, Docker adds its own iptables rules that allow port 80 from anywhere, ignoring your ufw rules. To prevent this, set `DOCKER_OPTS="--iptables=false"` or use Docker's internal network controls.

> ⚠️ **Security:** Always test firewall rules in a second terminal before closing your current SSH session. If you lock yourself out, you need console access to recover. Enable port 22 from your IP before enabling default-deny.
===
---
term: Linux Kernel
slug: linux-kernel
cluster: linux
---
The Linux kernel is the core of the operating system — the software that manages hardware, memory, processes, and system calls. It runs in privileged kernel space while applications run in user space. The kernel is the layer that makes all higher-level Linux functionality possible.

+++
## Understanding the Linux Kernel

### What Is the Linux Kernel in Simple Terms

The kernel is the operating system's core. Everything else — bash, nginx, Python, Docker, even the desktop — runs on top of the kernel. The kernel manages physical hardware (CPU, memory, disk, network), schedules which processes run when, and provides controlled access to hardware through system calls.

As a DevOps engineer, you interact with the kernel constantly — through sysctl parameters, kernel modules, system calls, and the /proc and /sys virtual filesystems — even if you never touch the kernel source code.

### How It Works

```text
+------------------------------------------+
| User Space                               |
| nginx, postgres, node, bash, docker      |
+------------------------------------------+
         | system calls (read, write, open)
         v
+------------------------------------------+
| Kernel Space                             |
| Process scheduler, memory manager        |
| VFS (virtual filesystem layer)           |
| Network stack (TCP/IP)                   |
| Device drivers                           |
+------------------------------------------+
         | hardware access
         v
+------------------------------------------+
| Hardware                                 |
| CPU, RAM, Disk, Network interface card   |
+------------------------------------------+
```

### Practical Commands

```bash
## Check kernel version
uname -r
## 5.15.0-1031-aws  <- kernel version, build, and platform

uname -a
## Linux mumbai-prod-node-1 5.15.0-1031-aws #35-Ubuntu SMP ...

## View kernel messages (hardware events, OOM kills, driver messages)
dmesg | tail -20
dmesg | grep -i 'error\|fail\|oom'

## View kernel messages with timestamps
dmesg -T | tail -20

## Kernel parameters at runtime
sysctl -a | grep net.ipv4
sysctl net.ipv4.tcp_syncookies   ## view one parameter
sudo sysctl -w net.ipv4.tcp_syncookies=1  ## set immediately

## Persist sysctl settings
sudo tee /etc/sysctl.d/99-custom.conf << 'EOF'
net.ipv4.tcp_syncookies = 1
vm.swappiness = 10
EOF
sudo sysctl -p /etc/sysctl.d/99-custom.conf

## List loaded kernel modules
lsmod

## Load a kernel module
sudo modprobe br_netfilter   ## needed for Kubernetes networking

## Check if module is loaded
lsmod | grep br_netfilter

## Make module load at boot
echo 'br_netfilter' | sudo tee /etc/modules-load.d/k8s.conf

## View kernel boot parameters
cat /proc/cmdline

## Available memory and swap
cat /proc/meminfo | grep -E 'MemTotal|MemAvailable|SwapTotal'
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| OOM kills happening | `dmesg | grep -i oom` | Which process was killed |
| Kernel module missing | `lsmod | grep modulename` | Load with modprobe |
| High system CPU (sy) | `perf top` | Kernel code consuming CPU |
| Network issues | `sysctl net.ipv4` | Kernel network parameters |

> 💡 **Tip:** `dmesg -T | grep -i oom` is your first command when applications are dying unexpectedly. The OOM (Out of Memory) killer logs every process it kills, including why — the process name, PID, and memory usage. This immediately tells you if memory pressure is causing your application crashes.

> 📌 **Remember:** sysctl changes made with `sysctl -w` are immediate but temporary — lost on reboot. Always write them to `/etc/sysctl.d/99-custom.conf` and run `sysctl -p` to make them persistent. Kubernetes setup guides often require specific sysctl values (like `net.bridge.bridge-nf-call-iptables=1`) that must persist across reboots.
===
---
term: Mount
slug: linux-mount
cluster: linux
---
Mounting in Linux attaches a filesystem (on a disk partition, network share, or virtual source) to a directory in the filesystem tree. After mounting, files on the device appear at that directory path and are accessible through normal file operations.

+++
## What Is a Mount in Simple Terms

Linux has one directory tree starting at `/`. Everything is in that tree. But storage devices (hard disks, USB drives, network shares) are physically separate. Mounting is the act of attaching a storage device to a point in the tree so its files become accessible.

Think of it like plugging a filing cabinet into a specific drawer slot in a large cabinet system. Once plugged in, you can reach the files inside by opening that drawer — the files are still physically in the plugged-in cabinet, but accessible through the drawer slot.

### How It Works

Before mounting, a storage device exists but its files are not accessible through the directory tree. After mounting at a mount point (any directory), the device's filesystem root appears at that directory.

    Before mounting /dev/sdb1:
    /
    +-- etc/
    +-- var/
    +-- mnt/
        +-- data/    <- empty directory

    After: mount /dev/sdb1 /mnt/data
    /
    +-- etc/
    +-- var/
    +-- mnt/
        +-- data/    <- now shows contents of /dev/sdb1
            +-- backups/
            +-- archives/
            +-- database.dump

**Common mount points:**

```text
/          Root filesystem -- always mounted
/boot      Boot partition (kernel, initrd)
/home      User home directories (often separate disk)
/var       Variable data -- often separate to prevent root fill
/tmp       Temporary storage (often tmpfs)
/mnt       Manual temporary mount point
/media     Auto-mounted removable media
/data      Common convention for additional data disks
```

### Practical Commands

```bash
## Show all currently mounted filesystems
mount
## Or more readable:
df -h

## Show type of each filesystem
df -Th
## Filesystem     Type   Size  Used Avail Use%  Mounted on
## /dev/xvda1     ext4    20G   12G  7.5G  62%  /
## tmpfs          tmpfs  1.9G     0  1.9G   0%  /dev/shm

## Mount a device manually
sudo mount /dev/sdb1 /mnt/data

## Mount with specific options
sudo mount -o ro /dev/sdb1 /mnt/data          ## read-only
sudo mount -o noexec,nosuid /dev/sdb1 /mnt    ## security options
sudo mount -t xfs /dev/sdc1 /mnt/data         ## specify filesystem type

## Unmount
sudo umount /mnt/data
## or by device:
sudo umount /dev/sdb1

## Force unmount when busy
sudo umount -l /mnt/data  ## lazy unmount -- waits for processes to finish

## Find what is using a busy mount point
lsof /mnt/data   ## list open files on that mount
fuser -v /mnt/data  ## list processes using it

## Persistent mounts -- edit /etc/fstab
cat /etc/fstab
## UUID=abc123 /data  xfs  defaults,noatime  0  2

## Test fstab without rebooting
sudo mount -a   ## mounts everything in fstab not already mounted

## Mount a network filesystem (NFS)
sudo mount -t nfs 10.0.1.5:/exports/data /mnt/nfs

## Mount a tmpfs (RAM filesystem)
sudo mount -t tmpfs -o size=2G tmpfs /tmp
```

**Security mount options:**

```text
ro          Read-only -- cannot write to this filesystem
noexec      Cannot execute binaries from this filesystem
nosuid      Setuid binaries have no effect
nodev       No device files on this filesystem

Production pattern for /tmp:
mount -o defaults,noexec,nosuid,nodev tmpfs /tmp
This prevents attackers from uploading and running binaries via /tmp.
```

**Common /etc/fstab example:**

```text
## device/UUID    mountpoint  fstype  options            dump  pass
UUID=abc123-...  /           ext4    defaults            0     1
UUID=def456-...  /boot       ext4    defaults            0     2
UUID=ghi789-...  /data       xfs     defaults,noatime    0     2
tmpfs            /tmp        tmpfs   nosuid,nodev,noexec 0     0
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Mount fails | `dmesg | tail -20` | Filesystem errors or device not found |
| Cannot unmount, device busy | `lsof /mountpoint` | Processes with open files |
| Mount does not persist after reboot | `cat /etc/fstab` | Entry missing or wrong UUID |
| Disk full but df shows space | `df -i /mountpoint` | Inode exhaustion |

> 💡 **Tip:** Use UUIDs instead of device names (`/dev/sdb1`) in `/etc/fstab`. Device names can change when disks are added or removed. UUIDs are stable. Get the UUID with: `blkid /dev/sdb1`.

> ⚠️ **Security:** Mount `/tmp` with `noexec,nosuid,nodev` on production servers. Many attacks work by uploading a binary to `/tmp` and executing it. The `noexec` option prevents binaries from running from `/tmp`, blocking this common attack vector.
===
---
term: Network Port
slug: network-port
cluster: linux
---
A network port is a 16-bit number (0-65535) that identifies a specific service or process on a host within a TCP/IP connection. Ports allow a single IP address to host multiple services simultaneously. Ports below 1024 are privileged and require root to bind.

+++
## Understanding Network Ports

### What Is a Network Port in Simple Terms

If an IP address is like a building's street address, a port is the apartment number inside. Two services on the same server can both be reached at `10.0.1.50` — but nginx on port 80 and PostgreSQL on port 5432 are completely separate services on separate ports.

When you type `https://razorpay.com`, your browser connects to Razorpay's server IP on port 443 (HTTPS). The server knows which service to route the connection to because the port number tells it.

### How It Works

```text
+------------------------------------------+
| Server at 10.0.1.50                      |
|                                          |
| Port 22   <- sshd (SSH connections)      |
| Port 80   <- nginx (HTTP traffic)        |
| Port 443  <- nginx (HTTPS traffic)       |
| Port 4000 <- payment-api (Node.js app)   |
| Port 5432 <- postgresql (database)       |
| Port 6379 <- redis (cache)               |
+------------------------------------------+

Incoming connection:
  Source: 203.0.113.45:52341 (client IP:ephemeral port)
  Dest:   10.0.1.50:443      (server IP:HTTPS port)
  Kernel routes to nginx based on destination port
```

**Port ranges:**

```text
0-1023     Well-known ports -- require root to bind
           22=SSH, 80=HTTP, 443=HTTPS, 25=SMTP, 53=DNS

1024-49151 Registered ports -- standard for many apps
           3306=MySQL, 5432=PostgreSQL, 6379=Redis
           8080=HTTP alt, 9090=Prometheus

49152-65535 Ephemeral ports -- auto-assigned to clients
            When your browser makes a connection, the OS
            picks one of these as the source port
```

### Practical Commands

```bash
## Show all listening ports and which process owns them
ss -tulpn
## -t TCP  -u UDP  -l listening  -p process  -n numeric

## Output:
## Netid  State   Recv-Q  Send-Q  Local Address:Port  Process
## tcp    LISTEN  0       128     0.0.0.0:22          users:(("sshd",pid=892))
## tcp    LISTEN  0       511     0.0.0.0:443         users:(("nginx",pid=1100))
## tcp    LISTEN  0       128     127.0.0.1:5432      users:(("postgres",pid=1350))

## Find what is using a specific port
ss -tulpn | grep :8080
sudo lsof -i :8080

## Check if a remote port is open
nc -zv 10.0.1.50 5432
## Connection to 10.0.1.50 5432 port [tcp/postgresql] succeeded!

## Test connection with timeout
nc -zv -w3 10.0.1.50 5432

## Check multiple ports
for port in 22 80 443 5432 6379; do
  nc -zv -w1 10.0.1.50 $port 2>&1 | grep -E 'succeeded|failed'
done

## Port forwarding: access remote DB locally
ssh -L 5433:localhost:5432 rahul@10.0.1.50
## Now connect to localhost:5433 to reach 10.0.1.50:5432

## Which process is using a port (requires root for other users' processes)
sudo ss -tlpn | grep :443
sudo fuser 443/tcp
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Port already in use error | `ss -tulpn | grep :PORT` | Another process on same port |
| Service unreachable | `nc -zv host port` | Firewall blocking or service not running |
| Cannot bind port < 1024 | Run as root or use authbind | Privileged port restriction |
| Connection refused | `ss -tulpn | grep :PORT` | Service not listening on that port |

> 💡 **Tip:** `ss -tulpn` is faster and more accurate than `netstat -tulpn`. Both show the same information but `ss` queries the kernel directly without reading `/proc`. On a busy server with thousands of connections, `ss` is noticeably faster.

> 📌 **Remember:** A service bound to `127.0.0.1:5432` is only accessible from the local machine. A service bound to `0.0.0.0:5432` is accessible from any network interface. PostgreSQL defaults to `127.0.0.1` for security — changing it to `0.0.0.0` exposes the database to the network and requires firewall rules to be safe.
===
---
term: Package Manager
slug: linux-package-manager
cluster: linux
---
A Linux package manager installs, updates, and removes software packages along with their dependencies. apt manages .deb packages on Debian/Ubuntu. yum and dnf manage .rpm packages on RHEL/CentOS/Amazon Linux. Both verify package integrity with GPG signatures before installation.

+++
## Understanding Linux Package Managers

### What Is a Package Manager in Simple Terms

A package manager is an automated software librarian. Instead of downloading source code, compiling it, placing files in the right directories, and tracking what you installed, a package manager does all of this automatically. It also knows about dependencies — if nginx needs OpenSSL, it installs OpenSSL first.

### How It Works

```text
+------------------------------------------+
| apt install nginx                        |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Check local package index                |
| /var/lib/apt/lists/ -- run apt update    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Resolve dependencies                     |
| nginx needs: libssl, libpcre, zlib       |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Download packages from repository        |
| Verify GPG signature                     |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Install to correct locations             |
| /usr/sbin/nginx, /etc/nginx/, /lib/...   |
| Register systemd unit                    |
+------------------------------------------+
```

### Practical Commands

```bash
## ── Debian/Ubuntu (apt) ──────────────────────────────────

## Update package index (must run before installing)
sudo apt update

## Install package
sudo apt install nginx

## Install specific version
sudo apt install nginx=1.24.0-1ubuntu1

## Remove package (keep config)
sudo apt remove nginx

## Remove package and config files
sudo apt purge nginx

## Upgrade all packages
sudo apt upgrade

## Search for a package
apt search nginx
apt-cache show nginx     ## show package details

## List installed packages
dpkg -l
dpkg -l | grep nginx

## Find which package owns a file
dpkg -S /usr/sbin/nginx
## nginx: /usr/sbin/nginx

## List files installed by a package
dpkg -L nginx

## Pin a package version (prevent auto-upgrade)
sudo apt-mark hold nginx
sudo apt-mark showhold    ## list held packages

## ── RHEL/Amazon Linux (yum/dnf) ──────────────────────────

sudo yum install nginx     ## or dnf install nginx
sudo yum remove nginx
sudo yum update
yum search nginx
yum info nginx
rpm -qa | grep nginx       ## list installed RPM packages
rpm -ql nginx              ## list files in package
rpm -qf /usr/sbin/nginx    ## which package owns this file
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Package not found | `sudo apt update` then retry | Index is stale |
| Wrong version installed | `apt-cache policy pkgname` | Which repo provides it |
| Dependency conflict | `sudo apt install -f` | Fix broken dependencies |
| GPG error adding repo | Import the signing key | `curl key | sudo gpg --dearmor > /usr/share/keyrings/key.gpg` |

> 📌 **Remember:** `apt update` updates the local index of available packages — it does NOT install or upgrade anything. It must be run before `apt install` to ensure you get current package versions. Forgetting this is why servers end up with outdated versions installed.

> ⚠️ **Security:** Only add repositories from trusted sources with verified GPG keys. A malicious repository can serve packages that replace system binaries with compromised versions. Always verify the GPG key fingerprint against the vendor's official website before adding any third-party repository.
===
---
term: PATH
slug: linux-path
cluster: linux
---
PATH is an environment variable containing a colon-separated list of directories the shell searches when you type a command. The shell checks each directory in order and runs the first matching binary found. Commands not in any PATH directory require an absolute path.

+++
## Understanding Linux PATH

### What Is PATH in Simple Terms

When you type `node`, the shell does not magically know where node is installed. It searches through a list of directories — the PATH — and runs the first `node` binary it finds. If node is in `/usr/local/bin/node` and `/usr/local/bin` is in your PATH, typing `node` works. If it is not in PATH, you get `command not found`.

This is the most common cause of scripts that work interactively but fail in cron, CI/CD, or as systemd services — different execution contexts have different PATH values.

### How It Works

```text
You type: node server.js

Shell searches PATH in order:
+------------------------------------------+
| /usr/local/sbin   <- check here first    |
| /usr/local/bin    <- node found here!    | <- STOP, use this one
| /usr/sbin         <- would check next    |
| /usr/bin          <- would check next    |
| /sbin             <- would check next    |
| /bin              <- would check next    |
+------------------------------------------+

Runs: /usr/local/bin/node server.js
```

### Practical Commands

```bash
## View current PATH
echo $PATH
## /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

## Find which binary a command resolves to
which node
## /usr/local/bin/node

which python3
## /usr/bin/python3

## type is more thorough than which
type -a python
## python is /usr/bin/python
## python is /usr/local/bin/python  <- multiple versions found

## Add a directory to PATH (current session only)
export PATH="/opt/mytools/bin:$PATH"
## Prepend to PATH -- your tools take priority over system tools

## Add permanently (for all sessions)
echo 'export PATH="/opt/mytools/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

## Add system-wide (for all users)
sudo tee /etc/profile.d/mytools.sh << 'EOF'
export PATH="/opt/mytools/bin:$PATH"
EOF

## Debug which PATH a cron job or service sees
## Add to crontab temporarily:
## * * * * * env > /tmp/cron-env.txt
cat /tmp/cron-env.txt | grep PATH
## PATH=/usr/bin:/bin  <- minimal!

## Fix cron PATH by setting it in the script
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| command not found | `which commandname` | Not in PATH |
| Wrong version runs | `type -a commandname` | Earlier PATH entry wins |
| Works in terminal, fails in cron | `env > /tmp/cron.txt` | Cron has minimal PATH |
| Script works manually, fails in CI | Check CI environment PATH | CI has different PATH |

> 🔴 **Common Mistake:** Modifying PATH in `~/.bashrc` and expecting it to work in cron or systemd services. `~/.bashrc` is only sourced for interactive bash sessions. Cron and systemd have their own minimal environments. Always set PATH explicitly in automation scripts.

> 📌 **Remember:** PATH order matters. If `/usr/local/bin` comes before `/usr/bin`, and both have a `python3`, the one in `/usr/local/bin` runs. Prepending (`/new/dir:$PATH`) gives priority. Appending (`$PATH:/new/dir`) gives fallback.
===
---
term: PID
slug: pid
cluster: linux
---
PID (Process ID) is a unique integer assigned by the Linux kernel to every running process. PID 1 is always systemd (or init), the first process after the kernel boots. Every other process gets the next available PID number up to the system maximum.

+++
## What Is a PID in Simple Terms

Every process needs an address — a way to refer to it. When you want to stop nginx, you need to tell the kernel "stop that specific nginx process, not all nginx processes." PID is that address: a number that uniquely identifies a running process.

PID 1 is special. It is the first process the kernel starts after booting. On all modern Linux systems, PID 1 is systemd. Every other process on the system is a direct or indirect child of PID 1.

**PID assignment and the process tree:**

    Kernel boots
         |
         v
    PID 1 (systemd) -- always the root
         |
         +-- PID 892 (sshd)
         |       |
         |       +-- PID 1203 (bash) -- your SSH session
         |
         +-- PID 1100 (nginx master)
         |       +-- PID 1101 (nginx worker)
         |       +-- PID 1102 (nginx worker)
         |
         +-- PID 1350 (node payment-service)

    PIDs are sequential but recycled after processes end.
    PID 1 is always systemd. Everything else is its descendant.


### How It Works

When a new process is created with `fork()`, the kernel assigns the next available PID from a counter. PIDs wrap around when they reach the maximum (typically 32768 on 32-bit systems, 4194304 on modern 64-bit systems). This means PID numbers do reuse — a PID you saw yesterday may belong to a completely different process today.

```text
Kernel boots
     |
     v
PID 1 created (systemd)
     |
     v
systemd starts services
     |
     v
PID 2, 3, 4... assigned as processes are created
     |
     v
Old PIDs recycled when processes end
     |
     v
Kernel maintains: PID -> process_descriptor mapping
```

**Why PID 1 is special:**

```text
PID 1 (systemd) responsibilities:

1. Starts all other services at boot
2. Is the parent of orphaned processes
   When a parent dies, orphaned children are reparented to PID 1
   systemd then reaps (waits for) them to prevent zombies
3. Cannot be killed with SIGKILL
   Kill PID 1 = kernel panic or reboot
4. Manages all system services via unit files
```

**PIDs in containers:**

This is where PIDs get interesting for DevOps engineers. Inside a Docker container, the main process is PID 1 of the container's PID namespace — even though from the host it might be PID 8234.

```bash
## Inside a container
docker exec -it mycontainer ps aux
## PID  USER  COMMAND
##   1  app   node server.js   <- PID 1 inside container
##  12  app   node worker.js

## From the host
ps aux | grep 'node server.js'
## app  8234  node server.js   <- actual host PID is 8234
```

This is PID namespace isolation — one of the core mechanisms that makes containers feel like isolated systems.

### Practical Commands

```bash
## Find PID of a running process
pidof nginx
## 1100 1101 1102  (master + workers)

pgrep nginx
## 1100

pgrep -a nginx
## 1100 nginx: master process
## 1101 nginx: worker process

## Show PID tree
pstree -p

## Get PID of current shell
echo $$

## Get PID of last background command
command &
echo $!

## Find PID and kill in one step
pkill nginx           ## kill all nginx processes by name
killall nginx         ## same effect

## Read PID from a pid file (common for daemons)
cat /var/run/nginx.pid
## 1100
kill -HUP $(cat /var/run/nginx.pid)  ## reload nginx config

## Check max PID on this system
cat /proc/sys/kernel/pid_max
## 4194304

## Check process info for a specific PID
ls /proc/1100/        ## all process info files
cat /proc/1100/status ## detailed status including PID and PPID
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Need to find PID quickly | `pgrep -a processname` | PID with command confirmation |
| PID file stale after crash | `cat /var/run/app.pid` | PID in file no longer running |
| Child process outliving parent | `pstree -p` | Orphaned process reparented to PID 1 |
| PID namespace confusion | `ps aux` inside container vs host | Same process has different PID in each namespace |

> 💡 **Tip:** PID files (`/var/run/service.pid`) are how init systems and monitoring tools track daemon processes across restarts. When a service crashes and leaves a stale PID file, the next start may fail because the init system thinks the service is still running. If a service will not start with "already running" errors, check if the PID file points to a real process: `kill -0 $(cat /var/run/service.pid) 2>&1`.

> 📌 **Remember:** PID 1 inside a Docker container has a special responsibility: it must handle SIGTERM and properly shut down child processes. Many Docker containers use `CMD ["node", "server.js"]` which makes Node.js PID 1. If Node.js does not handle SIGTERM, `docker stop` waits 10 seconds then sends SIGKILL, which can corrupt data. Use a proper init like `tini` as PID 1 in containers.
===
---
term: Pipe
slug: linux-pipe
cluster: linux
---
A pipe (|) connects the standard output of one command to the standard input of the next, creating a data processing chain. Pipes let you compose simple commands into powerful one-liners without temporary files. The kernel implements pipes as in-memory buffers between processes.

+++
## Understanding Linux Pipes

### What Is a Pipe in Simple Terms

A pipe is a conveyor belt between commands. Instead of saving a command's output to a file and feeding that file to the next command, a pipe connects them directly — output from the left flows immediately into the input on the right.

`ps aux | grep nginx | awk '{print $2}'` — three commands chained together. ps produces output, grep filters it, awk extracts just the PID column. No temporary files, no intermediate steps.

### How It Works

```text
+------------------+     +------------------+     +------------------+
| ps aux           |     | grep nginx       |     | awk '{print $2}' |
|                  |     |                  |     |                  |
| stdout ------->  | --> | stdin  stdout -> | --> | stdin  stdout -> | --> terminal
|                  |     |                  |     |                  |
+------------------+     +------------------+     +------------------+

All three run simultaneously in parallel.
The kernel buffer (65536 bytes) between each pair
backs up the producer if the consumer is slow.
```

### Practical Commands

```bash
## Basic pipe
ps aux | grep nginx

## Chain multiple pipes
cat /var/log/nginx/access.log | grep '200' | awk '{print $1}' | sort | uniq -c | sort -rn | head -10
## Finds top 10 IPs making successful requests

## Count lines matching a pattern
grep 'ERROR' /var/log/app.log | wc -l

## Find most common errors
grep 'ERROR' /var/log/app.log | sort | uniq -c | sort -rn | head -5

## Process JSON output
curl -s https://api.internal/health | jq '.services[] | select(.status == "down")'

## Named pipes (FIFOs) -- persist on filesystem
mkfifo /tmp/mypipe
echo "data" > /tmp/mypipe &   ## write in background
cat /tmp/mypipe               ## read from it
rm /tmp/mypipe

## Check exit code of specific command in pipeline
## $PIPESTATUS array holds each command's exit code
cat file.txt | grep pattern | wc -l
echo ${PIPESTATUS[@]}
## 0 0 0 -- all succeeded
## 0 1 0 -- grep found no matches (exit 1)

## With set -o pipefail, pipeline fails if any command fails
set -o pipefail
cat missing-file.txt | grep pattern
## Error: cat returns 1, whole pipeline returns 1
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Pipeline always succeeds | `echo ${PIPESTATUS[@]}` | Last command exit code hides earlier failures |
| Data lost in pipeline | Check buffer size | Producer much faster than consumer |
| Cannot pipe to sudo | `echo cmd | sudo bash` | sudo does not read stdin by default |

> 💡 **Tip:** Use `tee` to send output to both a file and the next pipe simultaneously: `command | tee output.log | grep ERROR`. The file gets everything, grep gets everything, and you lose nothing.

> 📌 **Remember:** In bash, `set -o pipefail` makes the entire pipeline return the exit code of the rightmost failed command. Without it, `false | true` returns 0 (success) because only the last command's exit code counts. Always use `set -o pipefail` in production scripts.
===
---
term: Process
slug: linux-process
cluster: linux
---
A process is a running instance of a program. Linux gives each process a unique PID, its own memory space, and a set of open file descriptors. Every process has a parent — except PID 1 (systemd) — forming a tree of all running processes.

+++
## What Is a Process in Simple Terms

A program is a file on disk — instructions waiting to be run. A process is what that program becomes when it is actually running: the instructions loaded into memory, executing one by one, with its own private memory, open files, and state.

The difference matters for DevOps work. When nginx is installed, it is a program. When `systemctl start nginx` runs, nginx becomes a process (actually several: a master and workers). When you troubleshoot a hung service, you are working with processes — inspecting their state, reading their memory usage, and sending them signals.

### How It Works

When Linux creates a new process, it uses `fork()` to copy the parent process, then `exec()` to replace the copy with the new program. The new process inherits the parent's environment, open file descriptors, and user context — then replaces the program image with the new executable.

    PID 1 (systemd) -- the root of all processes
    |
    +-- sshd (PID 892)       -- SSH daemon
    |   |
    |   +-- bash (PID 1203)  -- your login shell
    |       |
    |       +-- vim (PID 1247)  -- editor you opened
    |
    +-- nginx (PID 1100)     -- master process
    |   +-- nginx worker (PID 1101)
    |   +-- nginx worker (PID 1102)
    |
    +-- postgres (PID 1350)  -- database master
        +-- postgres (PID 1351)  -- worker
        +-- postgres (PID 1352)  -- worker

**Process memory layout:**

```text
High memory addresses
+---------------------------+
| Stack (grows down)        |  Local variables, function calls
+---------------------------+
| ...gap...                 |
+---------------------------+
| Heap (grows up)           |  Dynamic memory allocation (malloc)
+---------------------------+
| BSS segment               |  Uninitialised global variables
+---------------------------+
| Data segment              |  Initialised global variables
+---------------------------+
| Text segment              |  Program code (read-only)
Low memory addresses
```

**Process states:**

```text
R  Running or runnable -- on CPU or waiting for CPU
S  Sleeping (interruptible) -- waiting for event, can be woken
D  Sleeping (uninterruptible) -- waiting for I/O, cannot be killed
T  Stopped -- received SIGSTOP or SIGTSTP
Z  Zombie -- finished but parent has not read exit status yet

D state (uninterruptible sleep) is important:
- Process is waiting for disk I/O or network I/O
- Cannot be killed with SIGKILL while in D state
- High D-state process count = I/O bottleneck
- Contributes to load average even though CPU is idle
```

### Practical Commands

```bash
## Show all running processes
ps aux
## USER  PID  %CPU %MEM  VSZ   RSS   STAT  START  TIME  COMMAND
## root    1   0.0  0.1  168MB  13MB  Ss    Jan01  0:05  /sbin/init

## Show as tree
ps --forest aux
pstree -p  ## more visual tree

## Show specific process
ps aux | grep nginx

## Show process with all threads
ps -eLf | grep nginx

## Live view sorted by CPU
top
htop  ## more user-friendly

## Sort top by memory: press M
## Sort top by CPU: press P
## Kill a process from top: press k, enter PID

## Read process info from /proc
cat /proc/1234/status  ## detailed process status
cat /proc/1234/cmdline | tr '\0' ' '  ## command line
ls -la /proc/1234/fd  ## open file descriptors
cat /proc/1234/environ | tr '\0' '\n'  ## environment variables
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Server is slow, unknown cause | `top` or `htop` | Process consuming most CPU or memory |
| Cannot kill a process | `ps aux | grep proc` | D state = uninterruptible, must wait |
| Zombie processes accumulating | `ps aux | grep Z` | Parent process not reaping children |
| Process using wrong user | `ps aux | grep process` | USER column shows running user |

> 💡 **Tip:** The `D` (uninterruptible sleep) state cannot be killed. It means the process is stuck waiting for kernel I/O — usually disk or NFS. If you have many D-state processes, the problem is at the I/O layer, not the process layer. Check `iostat -x` and `dmesg` for disk errors.

> 📌 **Remember:** `ps aux` shows a snapshot in time. `top` and `htop` show live updates every 3 seconds. For troubleshooting a process that is intermittently high CPU, `top` is more useful because you can watch the values change in real time.

> ⚠️ **Security:** A process running as root that was started by a non-root user is a privilege escalation indicator. Always check the USER column in `ps aux` for any unexpected root processes. Service processes should run as their dedicated service accounts, never as root.
===
---
term: Redirect
slug: linux-redirect
cluster: linux
---
Shell redirection operators control where a command's input comes from and where its output goes. The > operator writes stdout to a file, >> appends, < reads stdin from a file, and 2> captures stderr. Combining them allows precise control over all three standard streams.

+++
## Understanding Linux Redirection

### What Is Redirection in Simple Terms

Every process has three standard streams: stdin (input), stdout (output), and stderr (errors). By default, stdin reads from the keyboard and stdout/stderr print to the terminal. Redirection changes these defaults — pointing streams at files, devices, or other commands instead.

### How It Works

```text
+------------------------------------------+
| File descriptor table for any process    |
|                                          |
| 0 = stdin   <- keyboard (default)        |
| 1 = stdout  -> terminal (default)        |
| 2 = stderr  -> terminal (default)        |
+------------------------------------------+

Redirection changes where each FD points:
  command > file.txt
  FD 1 now points to file.txt instead of terminal

  command 2>&1
  FD 2 now points wherever FD 1 currently points
```

**Complete redirection reference:**

```bash
## Redirect stdout to file (overwrites)
command > output.txt
command 1> output.txt      ## same (1 is stdout FD)

## Append stdout to file
command >> output.txt

## Redirect stderr to file
command 2> errors.txt

## Redirect stderr to stdout (combine both streams)
command 2>&1               ## order matters
command > all.txt 2>&1     ## both go to file
command &> all.txt         ## shorthand for above (bash only)

## Discard stdout
command > /dev/null

## Discard all output
command > /dev/null 2>&1
command &> /dev/null       ## bash shorthand

## Read stdin from file
command < input.txt

## Here-document (inline stdin)
cat << 'EOF'
line 1
line 2
EOF

## Here-string (single string as stdin)
grep pattern <<< "search in this string"

## Tee: write to file AND pass to next command
command | tee output.txt | next-command

## Tee append
command | tee -a output.txt
```

### Practical Commands

```bash
## Log script output to file while also showing on terminal
./deploy.sh 2>&1 | tee /var/log/deploy-$(date +%Y%m%d).log

## Separate stdout and stderr logs
./build.sh > /var/log/build.log 2> /var/log/build-errors.log

## Suppress error output from a command
find / -name 'config.yaml' 2>/dev/null

## Read file line by line
while IFS= read -r line; do
  echo "Processing: $line"
done < /etc/hosts

## Write to a file requiring root from a non-root script
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
## tee runs as sudo, so it can write the file
## Without tee: sudo echo ... >> /etc/sysctl.conf FAILS
## (>> is processed by the shell BEFORE sudo runs)
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Error output not captured | Add `2>&1` | Only stdout redirected, not stderr |
| sudo echo fails to write | Use `sudo tee` | Shell handles >> before sudo |
| Order of 2>&1 matters | `cmd 2>&1 > file` vs `cmd > file 2>&1` | Wrong order sends stderr to terminal |

> 🔴 **Common Mistake:** Writing `command 2>&1 > file.txt` expecting both stdout and stderr to go to the file. This is wrong. `2>&1` redirects stderr to wherever stdout currently points (the terminal), THEN `> file.txt` redirects stdout to the file. The correct order is `command > file.txt 2>&1`.

> 💡 **Tip:** Use `sudo tee` when you need to write to a root-owned file from a script. `echo 'content' | sudo tee /etc/protected-file` works because `tee` runs as sudo. The alternative `sudo echo 'content' >> /etc/protected-file` fails — the shell processes `>>` before elevating to sudo.
===
---
term: sed
slug: sed
cluster: linux
---
sed (Stream Editor) processes text line by line, applying editing commands like substitution, deletion, and insertion. It is the standard tool for find-and-replace operations on files and streams, used in scripts to modify config files, transform log output, and perform batch text transformations.

+++
## Understanding sed

### What Is sed in Simple Terms

sed reads input line by line, applies transformation commands, and writes the result. The most common use is substitution: replace this text with that text. Unlike a text editor, sed works non-interactively — perfect for scripted config file modifications.

`sed 's/localhost/prod-db.internal/g' config.template > config.prod` — replaces every occurrence of localhost with prod-db.internal and saves to a new file. One command, zero manual editing.

```text
+------------------------------------------+
| Input stream (file or stdin)             |
+------------------------------------------+
                    |
              line by line
                    |
                    v
+------------------------------------------+
| sed 's/localhost/10.0.2.100/g'           |
| Pattern space: current line              |
| Apply substitution command               |
| s/old/new/g -- replace all occurrences  |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Output stream (modified lines)           |
| localhost -> 10.0.2.100                  |
+------------------------------------------+
```


### Practical Commands

```bash
## Basic substitution: s/old/new/
sed 's/localhost/10.0.2.100/' config.yaml
## Only replaces FIRST occurrence per line

## Global substitution (all occurrences per line)
sed 's/localhost/10.0.2.100/g' config.yaml

## Case-insensitive substitution
sed 's/error/ERROR/gI' /var/log/app.log

## In-place edit (modifies the file directly)
sed -i 's/debug: true/debug: false/' app.yaml

## In-place with backup
sed -i.bak 's/debug: true/debug: false/' app.yaml
## Creates app.yaml.bak with original content

## Delete lines matching pattern
sed '/^#/d' config.yaml        ## remove comment lines
sed '/^$/d' config.yaml        ## remove blank lines
sed '/DEBUG/d' app.log         ## remove debug log lines

## Print specific lines
sed -n '10,20p' /var/log/app.log      ## lines 10-20
sed -n '/ERROR/p' /var/log/app.log    ## only error lines

## Insert line before pattern
sed '/^\[Service\]/i User=payment-svc' service.unit

## Append line after pattern
sed '/^\[Service\]/a Restart=on-failure' service.unit

## Multiple expressions with -e
sed -e 's/localhost/10.0.2.100/g' -e 's/5432/5433/g' config.yaml

## Replace using delimiter other than / (useful when pattern contains /)
sed 's|/old/path|/new/path|g' config.yaml

## Production patterns:

## Remove trailing whitespace
sed -i 's/[[:space:]]*$//' file.txt

## Extract lines between two patterns
sed -n '/START/,/END/p' file.txt

## Comment out a line matching pattern
sed -i '/PasswordAuthentication yes/s/^/#/' /etc/ssh/sshd_config
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Substitution not working | Test without -i first | Preview before in-place edit |
| Special chars not matching | Escape: `\.` `\*` `\/` | Regex metacharacters |
| sed -i differs on macOS | Use `sed -i ''` on macOS | macOS sed requires explicit backup suffix |

> 🔴 **Common Mistake:** Using `sed -i` without testing the expression first. Always run `sed 's/old/new/g' file` (without -i) to preview the output before modifying the file in place. One wrong regex can corrupt a config file.

> 💡 **Tip:** When the pattern contains forward slashes (like file paths), use a different delimiter: `sed 's|/etc/nginx|/etc/nginx-new|g'`. sed accepts any character after `s` as the delimiter — `|`, `,`, `@`, or `#` all work.
===
---
term: Shell
slug: linux-shell
cluster: linux
---
A shell is a command-line interpreter that reads user input, executes commands, and returns output. Bash is the standard shell on Linux servers. The shell is both an interactive interface and a scripting language for automation.

+++
## Understanding the Linux Shell

### What Is a Shell in Simple Terms

The shell is the layer between you and the Linux kernel. When you type `ls`, you are not talking directly to the kernel — you are talking to the shell, which interprets your command, calls the right kernel functions, and displays the result.

Every terminal session on a Linux server runs a shell. When you SSH into a production server at Swiggy, the first thing you see is a bash prompt — that is the shell, ready for commands.

### How It Works

```text
+------------------------------------------+
| You type: ls -la /var/log/               |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Shell (bash) parses the command          |
| Expands wildcards, variables, aliases    |
| Finds ls binary: /usr/bin/ls            |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Kernel executes /usr/bin/ls              |
| Reads directory entries from filesystem  |
| Returns output to shell                  |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Shell displays output to terminal        |
+------------------------------------------+
```

**Shell types and when to use each:**

```bash
## Check which shell you are using
echo $SHELL
## /bin/bash

## Check current shell (may differ from login shell)
echo $0
## bash

## bash -- default on most Linux servers
## Best for: scripting, automation, DevOps work
bash --version

## sh -- POSIX-compatible minimal shell
## Best for: portable scripts that run on any Unix
sh --version

## zsh -- extended bash with better tab completion
## Best for: developer workstations
zsh --version

## fish -- user-friendly but not POSIX-compatible
## Best for: interactive use, not scripting
```

**Login shell vs interactive shell vs non-interactive:**

```text
Login shell (SSH session, su -):
  Sources: /etc/profile -> ~/.bash_profile -> ~/.bashrc
  Use: full environment setup

Interactive non-login shell (new terminal in existing session):
  Sources: ~/.bashrc only
  Use: daily terminal work

Non-interactive shell (scripts, cron jobs):
  Sources: nothing by default
  Use: automation -- PATH is minimal, be explicit
```

### Practical Commands

```bash
## List available shells
cat /etc/shells

## Change login shell
chsh -s /bin/zsh

## Run a command in a specific shell
bash -c 'echo $BASH_VERSION'
sh -c 'echo hello from sh'

## Check if running interactively in a script
if [ -t 0 ]; then
  echo "Running interactively"
else
  echo "Running non-interactively (script or pipe)"
fi
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Command not found | `which commandname` | Not in PATH for this shell |
| Script works manually not in cron | `echo $SHELL` in cron | Cron uses /bin/sh not bash |
| Alias not in script | `type aliasname` | Aliases not exported to sub-shells |

> 💡 **Tip:** Always use `#!/usr/bin/env bash` as the shebang line in scripts instead of `#!/bin/bash`. The `env` version finds bash wherever it is installed, making scripts portable across systems where bash may be at a different path.

> 📌 **Remember:** Scripts run by cron use a non-interactive, non-login shell. None of your `.bashrc` aliases, functions, or PATH additions are available. Always use absolute paths in cron scripts.
===
---
term: Signal
slug: linux-signal
cluster: linux
---
A signal is an asynchronous notification sent to a Linux process by the kernel, another process, or the user. Each signal has a number and name. A process can handle signals with custom code, ignore them, or let the default action (often termination) occur.

+++
## What Is a Signal in Simple Terms

Signals are the way processes communicate without passing data. They are simple notifications: "you should shut down", "reload your config", "you have been paused."

When you press Ctrl+C in a terminal, you are sending SIGINT to the running process. When you run `kill 1234`, you are sending SIGTERM. When you run `systemctl reload nginx`, systemd sends SIGHUP to nginx, which reloads its configuration without restarting.

Understanding signals is essential for production work: graceful shutdowns, zero-downtime config reloads, and debugging hung processes all involve signals.

**Signal delivery flow:**

    Process A                    Kernel                   Process B (PID 1234)
    kill -TERM 1234              |                         |
         |                       |                         |
         +-- sys_kill() -------> |                         |
                                 |                         |
                                 +-- mark SIGTERM -------> |
                                     pending for 1234      |
                                                           |
                                 Next scheduler tick:      |
                                 check pending signals     |
                                           |               |
                                           +-- has SIGTERM handler?
                                                     |
                                     yes: run handler + clean up
                                     no:  default action (terminate)


### How It Works

The kernel delivers signals to a process by setting a flag in the process descriptor. The next time the process is scheduled to run, the kernel checks this flag and calls the signal handler (or default action) before resuming normal execution.

    Process A (your shell)
    kill -TERM 1234
         |
         v
    Kernel: mark signal SIGTERM pending for PID 1234
         |
         v
    Next time PID 1234 runs, kernel checks pending signals
         |
         v
    PID 1234 has a SIGTERM handler -> handler runs
    Handler does: close connections, flush buffers, exit cleanly

**The most important signals:**

```text
SIGHUP    (1)   Hang up / reload
                Traditional meaning: terminal disconnected
                Modern use: reload configuration without restart
                Example: nginx reloads nginx.conf on SIGHUP

SIGINT    (2)   Interrupt (Ctrl+C)
                Polite request to stop
                Default: terminate the process
                Can be caught and handled

SIGKILL   (9)   Kill immediately
                Cannot be caught, blocked, or ignored
                Kernel terminates the process immediately
                No cleanup, no graceful shutdown
                Use as last resort only

SIGTERM   (15)  Terminate
                Polite request to terminate
                Default: terminate the process
                Can be caught -- process can clean up first
                This is what `kill PID` sends by default

SIGSTOP   (19)  Pause execution
                Cannot be caught or ignored
                Process is frozen until SIGCONT

SIGCONT   (18)  Continue after stop
                Resume a SIGSTOP'd process

SIGUSR1   (10)  User-defined signal 1
SIGUSR2   (12)  User-defined signal 2
                Application-specific meaning
                Many apps use USR1 for log rotation

SIGCHLD   (17)  Child process changed state
                Sent to parent when child exits
                Parent must wait() to reap the child
```

**Why SIGKILL should be a last resort:**

```text
SIGTERM allows the process to:
  - Finish processing the current request
  - Close database connections properly
  - Flush write buffers to disk
  - Remove lock files and PID files
  - Log the shutdown event

SIGKILL gives none of these opportunities:
  - In-flight requests are dropped
  - Database connections abruptly closed (may leave locks)
  - Write buffers lost (potential data corruption)
  - Lock files remain (next start may fail)

Production shutdown sequence:
  1. Send SIGTERM
  2. Wait 30 seconds for graceful shutdown
  3. If still running, send SIGKILL
```

### Practical Commands

```bash
## Send SIGTERM (default) to a process
kill 1234
kill -15 1234   ## same
kill -TERM 1234  ## same

## Send SIGKILL
kill -9 1234
kill -KILL 1234  ## same

## Reload config (SIGHUP)
kill -HUP 1234
kill -1 1234    ## same

## Kill by name (all processes with that name)
killall nginx
pkill nginx

## Kill by pattern
pkill -f 'python3 worker.py'

## Check if a process is alive (signal 0 = test only, no signal sent)
kill -0 1234
## exit code 0 = process exists
## exit code 1 = process does not exist or no permission

## List all signal names and numbers
kill -l

## Send SIGUSR1 to trigger log rotation in many daemons
kill -USR1 $(cat /var/run/nginx.pid)

## Trap signals in bash scripts
trap 'echo "Caught SIGTERM, cleaning up..."; rm -f /tmp/mylock; exit 0' TERM
trap 'echo "Caught SIGINT, cleaning up..."; rm -f /tmp/mylock; exit 1' INT

## Or trap EXIT to run cleanup no matter how the script ends
tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| kill not working | `kill -0 PID` | Process in D state -- cannot kill |
| Service not reloading on SIGHUP | Check app docs | App may not implement SIGHUP handler |
| Process ignoring SIGTERM | Send SIGKILL after timeout | Process catching and ignoring SIGTERM |
| Zombie processes | `ps aux | grep Z` | Parent not reaping with wait() |

> 💡 **Tip:** `kill -0 PID` is the safest way to check if a process is running. It sends no actual signal — it just checks if the process exists and you have permission to signal it. Exit code 0 means the process is alive. This is useful in scripts that need to check process health without affecting it.

> 📌 **Remember:** SIGKILL (9) cannot be caught, blocked, or ignored — it is implemented entirely in the kernel, not in the process. This is both its power and its danger. It always works, but it gives the process no opportunity to clean up. Always try SIGTERM first and wait a reasonable time before escalating to SIGKILL.

> ⚠️ **Security:** Any process running as the same user can send signals to any other process of that user. Root can signal any process. This is why running services as dedicated service accounts with minimal permissions matters — a compromised service cannot send SIGKILL to other services running as different users.
===
---
term: SSH
slug: ssh
cluster: linux
---
SSH (Secure Shell) is a cryptographic network protocol that provides encrypted remote access to Linux servers. It authenticates using key pairs or passwords and creates an encrypted tunnel for all data, replacing insecure protocols like Telnet and rsh.

+++
## Understanding SSH — Secure Shell Protocol

### What Is SSH in Simple Terms

SSH is the secure front door to every Linux server. Before SSH, engineers used Telnet to access remote servers — and every keystroke, every password, every command was transmitted as plain text across the network. Anyone on the same network could read it with a packet sniffer.

SSH encrypts everything. Your password, your commands, the output — all of it is encrypted before it leaves your laptop. An attacker capturing the packets sees random bytes, not your credentials.

At Zerodha, every engineer SSHs into production servers dozens of times a day. Without SSH, that access would either be impossible to do securely or would require physical access to the data centre.

### How SSH Works

SSH uses asymmetric cryptography for authentication and symmetric encryption for the session:

```text
+---------------------------+          +---------------------------+
| Your Laptop               |          | Production Server         |
|                           |          |                           |
| 1. TCP connect port 22    | -------> | sshd listening on :22     |
|                           |          |                           |
| 2. Key exchange (DH)      | <------> | Agree on session key      |
|    Encrypted tunnel starts|          |                           |
|                           |          |                           |
| 3. Authenticate           | -------> | Check authorized_keys     |
|    (key or password)      |          |                           |
|                           |          |                           |
| 4. Encrypted shell session| <------> | bash running as your user |
+---------------------------+          +---------------------------+
```

### Practical Commands

```bash
## Basic connection
ssh user@10.0.1.50
ssh rahul@mumbai-prod-node-1.razorpay.internal

## Connect on non-standard port
ssh -p 2222 rahul@10.0.1.50

## Connect with specific key file
ssh -i ~/.ssh/id_ed25519 rahul@10.0.1.50

## Verbose output for debugging
ssh -v rahul@10.0.1.50    ## one level
ssh -vvv rahul@10.0.1.50  ## maximum debug

## Execute a single command without interactive shell
ssh rahul@10.0.1.50 'df -h'
ssh rahul@10.0.1.50 'systemctl status payment-api'

## Copy files securely
scp localfile.txt rahul@10.0.1.50:/tmp/
scp rahul@10.0.1.50:/var/log/app.log ./

## Sync directories
rsync -avz ./deploy/ rahul@10.0.1.50:/opt/app/

## Local port forward: access remote DB on localhost:5433
ssh -L 5433:localhost:5432 rahul@10.0.1.50

## Jump through bastion host
ssh -J bastion@52.66.1.100 rahul@10.0.1.50
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Connection refused | `ssh -v user@host` | sshd running? Port open? Firewall? |
| Permission denied | `ssh -v user@host` | Key in authorized_keys? Key permissions? |
| Host key changed warning | `ssh-keygen -R hostname` | Remove stale known_hosts entry |
| Slow connection | `ssh -o ConnectTimeout=5 user@host` | DNS resolution delay |

> 💡 **Tip:** Add frequently accessed servers to `~/.ssh/config` with aliases. Then `ssh prod-db` connects with the right user, port, and key automatically without typing the full command.

> ⚠️ **Security:** Disable password authentication on all production servers. Set `PasswordAuthentication no` in `/etc/ssh/sshd_config`. Key-based authentication is exponentially more secure — a brute-force attack against a key pair is computationally infeasible.
===
---
term: SSH Private Key
slug: ssh-private-key
cluster: linux
---
An SSH private key is the secret half of an asymmetric key pair stored locally at ~/.ssh/id_ed25519. It proves identity during SSH authentication by signing a server challenge. It must never be shared, transmitted, or committed to version control under any circumstances.

+++
## Understanding SSH Private Keys

### What Is an SSH Private Key in Simple Terms

The private key is the master key to every server where your public key is installed. If someone gets your private key, they can impersonate you on every server you have access to. There is no revocation notification — the access is silent and immediate.

This is why the rule is absolute: the private key never leaves your device, never gets emailed, never gets committed to Git, never gets shared with a colleague.

### How It Works

```text
SSH authentication using private key:

+------------------------------------------+
| Server: generates random challenge       |
| Encrypts it with your public key         |
| Sends encrypted challenge to client      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Client: decrypts challenge               |
| Uses private key (stays on your machine) |
| Sends proof of decryption to server      |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
| Server: verifies the proof               |
| Only possible if client has private key  |
| Access granted                           |
+------------------------------------------+
```

**Private key file format and security:**

```text
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAA...  <- base64 encoded key
...many lines...
-----END OPENSSH PRIVATE KEY-----

Critical permissions:
  ~/.ssh/          chmod 700  (owner read/write/exec only)
  ~/.ssh/id_ed25519 chmod 600  (owner read/write only)

SSH will refuse to use a key with wrong permissions:
  "Permissions 0644 for id_ed25519 are too open."
```

### Practical Commands

```bash
## Generate key with passphrase protection
ssh-keygen -t ed25519 -C "rahul@devops.in"
## Enter passphrase: (strong passphrase -- encrypts the key file)
## A passphrase-protected key is encrypted on disk
## Even if stolen, useless without the passphrase

## Check key permissions (must be 600)
ls -la ~/.ssh/id_ed25519
## -rw------- 1 rahul rahul 411 Jan 15 id_ed25519

## Fix permissions if wrong
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh/

## Use ssh-agent to avoid typing passphrase repeatedly
eval $(ssh-agent -s)  ## start the agent
ssh-add ~/.ssh/id_ed25519  ## load key (prompts for passphrase once)
ssh-add -l  ## list loaded keys

## Use a specific key for a connection
ssh -i ~/.ssh/id_ed25519 rahul@10.0.1.50

## Configure in ~/.ssh/config (avoids specifying -i every time)
cat ~/.ssh/config
## Host mumbai-prod
##   HostName 10.0.1.50
##   User rahul
##   IdentityFile ~/.ssh/id_ed25519_prod
##   Port 22
## Then just: ssh mumbai-prod

## What to do if private key is compromised
## 1. Immediately remove the public key from all servers:
grep -r 'compromised-key-fingerprint' ~/.ssh/authorized_keys
## 2. Generate a new key pair
## 3. Deploy new public key to all servers
## 4. Verify old key is fully removed
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Permission denied | `chmod 600 ~/.ssh/id_ed25519` | Key permissions too open |
| Agent not running | `eval $(ssh-agent -s)` | Start the agent first |
| Wrong key used | `ssh-add -l` | See which keys are loaded |
| Key format error | `ssh-keygen -y -f id_ed25519` | Validates key file integrity |

> ⚠️ **Security:** If a private key is ever accidentally committed to Git, treat it as compromised immediately — even if you delete it from Git history. Git history is distributed and the key may have been cloned. Generate a new key pair and remove the old public key from all servers before the exposure is exploited.

> 📌 **Remember:** Always protect private keys with a passphrase. A key without a passphrase is a plaintext credential on disk. If your laptop is stolen and your keys have no passphrase, every server they grant access to is immediately compromised.
===
---
term: SSH Public Key
slug: ssh-public-key
cluster: linux
---
An SSH public key is the shareable half of an asymmetric key pair used for SSH authentication. It is placed in ~/.ssh/authorized_keys on the server. The server uses it to verify that the connecting client holds the matching private key, without the private key ever being transmitted.

+++
## Understanding SSH Public Keys

### What Is an SSH Public Key in Simple Terms

A key pair works like a padlock and key. The public key is the padlock — you can give it to anyone, put it anywhere, and it does not matter if someone sees it. The private key is the actual key — it must never leave your possession.

When you place your public key on a server, you are installing a padlock that only your private key can open. When you SSH in, the server challenges you to prove you have the matching private key — without you ever sending the private key itself.

### How It Works

```text
+--------------------+          +--------------------+
| authorized_keys    |          | Your laptop        |
| on server          |          |                    |
|                    |          | Private key:       |
| ssh-ed25519 AAAA...|          | ~/.ssh/id_ed25519  |
| rahul@devops.in    |          | (never shared)     |
+--------------------+          +--------------------+
         |                               |
         | Server sends challenge        |
         | (random data encrypted        |
         |  with your public key)        |
         +-------------------------------+
                       |
         Client decrypts with private key
         Sends proof back to server
         Server verifies: access granted
```

**Public key format:**

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... rahul@devops.in
|           |                             |
|           base64-encoded key material   comment (optional)
key type
```

### Practical Commands

```bash
## Generate an Ed25519 key pair (preferred over RSA in 2024)
ssh-keygen -t ed25519 -C "rahul@devops.in"
## Creates:
## ~/.ssh/id_ed25519      <- private key (chmod 600)
## ~/.ssh/id_ed25519.pub  <- public key (safe to share)

## View your public key
cat ~/.ssh/id_ed25519.pub

## Copy public key to server (automated)
ssh-copy-id -i ~/.ssh/id_ed25519.pub rahul@10.0.1.50
## This appends to ~/.ssh/authorized_keys on the server

## Or manually append to authorized_keys
cat ~/.ssh/id_ed25519.pub | ssh rahul@10.0.1.50 'cat >> ~/.ssh/authorized_keys'

## View authorized keys on server
cat ~/.ssh/authorized_keys

## Multiple public keys are allowed -- one per line
## Each line = one authorized client

## Restrict what a key can do (in authorized_keys)
## from= restricts which IPs can use this key
## command= forces a specific command regardless of what client requests
cat ~/.ssh/authorized_keys
## from="10.0.0.0/8" ssh-ed25519 AAAA... deploy-automation
## command="/opt/scripts/backup.sh" ssh-ed25519 AAAA... backup-runner

## Check key fingerprint
ssh-keygen -l -f ~/.ssh/id_ed25519.pub
## 256 SHA256:abc123... rahul@devops.in (ED25519)
```

### Troubleshooting

| Symptom | Command | What to Check |
|:--- |:--- |:--- |
| Key not accepted | `ls -la ~/.ssh/authorized_keys` | File must be 600, dir must be 700 |
| Wrong key used | `ssh -i ~/.ssh/specific_key user@host` | Specify key explicitly |
| Key not found | `ssh-add -l` | Key not loaded in ssh-agent |

> 📌 **Remember:** The `~/.ssh/` directory must have `chmod 700` and `authorized_keys` must have `chmod 600`. SSH will silently refuse to use keys with permissions that are too open — this is a deliberate security check.

> ⚠️ **Security:** Rotate SSH keys when team members leave, when a laptop is lost, or at least annually. Remove old public keys from `authorized_keys` immediately when access should be revoked. A key in `authorized_keys` grants access as long as it is there, regardless of whether the user still works at the company.
===
---
term: Symbolic Link
slug: symlink
cluster: linux
---
A symbolic link (symlink) is a special file that contains a path pointing to another file or directory. Accessing the symlink transparently accesses the target. Unlike hard links, symlinks can cross filesystems and point to directories.

+++
## What Is a Symbolic Link in Simple Terms

A symbolic link is a shortcut — like a Windows shortcut or a macOS alias. It is a file that says "the thing you are looking for is actually over there." When you open the shortcut, the system transparently redirects you to the real thing.

The classic real-world use: a deployment system keeps the current version of an application at `/opt/app/current`. Instead of updating every config file when a new version is deployed, `current` is a symlink that gets updated to point to the new version directory.

### How It Works

A symlink has its own inode. The data stored in its data block is just the target path as text — not the actual file content.

    Symlink inode 9876
    +---------------------------+
    | Type: symlink (l)         |
    | Contents: /opt/app/v2.0/  |
    +---------------------------+
             |
             | kernel follows path
             v
    /opt/app/v2.0/
    +---------------------------+
    | index.html                |
    | config.yaml               |
    | bin/                      |
    +---------------------------+

**Hard link vs symbolic link comparison:**

    Hard Link                     Symbolic Link
    +-----------------------------++-----------------------------+
    | Same inode as target        || Own inode                   |
    | Link count increments       || Link count unchanged        |
    | Cannot cross filesystems    || Can cross filesystems       |
    | Cannot point to directory   || Can point to directory      |
    | Works if target deleted     || Breaks if target deleted    |
    | ls shows as regular file    || ls shows as l, shows target |
    +-----------------------------++-----------------------------+

### Practical Commands

```bash
## Create a symbolic link
ln -s /opt/app/v2.0 /opt/app/current
## Now /opt/app/current -> /opt/app/v2.0

## Create symlink to a file
ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/mysite

## View symlinks
ls -la /opt/app/current
## lrwxrwxrwx 1 root root 14 Jan 15 /opt/app/current -> /opt/app/v2.0

## Read target path
readlink /opt/app/current
## /opt/app/v2.0

## Resolve full absolute path (follows all symlinks)
readlink -f /opt/app/current
## /opt/app/v2.0

## Update symlink to new version (atomic)
ln -sf /opt/app/v3.0 /opt/app/current
## -f forces overwrite. This is atomic -- no window where link is broken

## Find all symlinks in a directory
find /etc -type l

## Find broken symlinks (target does not exist)
find /etc -xtype l

## Remove a symlink (NOT the target)
rm /opt/app/current
## or
unlink /opt/app/current

## Check if a path is a symlink in a script
if [ -L /opt/app/current ]; then
  echo "It is a symlink"
fi
```

**Production deployment pattern:**

```bash
## Deploy new version without downtime
SEMVER="v3.0.1"

## Step 1: Extract new version
tar xzf app-${SEMVER}.tar.gz -C /opt/app/

## Step 2: Run database migrations, build steps, etc.
/opt/app/${SEMVER}/scripts/migrate.sh

## Step 3: Atomically update the symlink
ln -sf /opt/app/${SEMVER} /opt/app/current

## systemd service points to /opt/app/current/bin/server
## Reloading the service now uses the new version
systemctl reload myapp

## Rollback: just point current back to previous version
ln -sf /opt/app/v2.9.0 /opt/app/current
systemctl reload myapp
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Symlink not working | `readlink -f symlinkname` | Target path does not exist |
| Circular symlink | `readlink -f symlinkname` | Output: Too many levels of symbolic links |
| Broken symlinks in /etc | `find /etc -xtype l` | Lists all broken symlinks |
| ls shows wrong size for symlink | `stat symlinkname` | Size shown is length of path string, not target |

> 💡 **Tip:** `ln -sf` (symbolic, force) is the safest way to update a symlink. It atomically replaces the existing symlink in a single syscall. There is no window where the symlink does not exist, which means services reading through the symlink are never interrupted.

> 📌 **Remember:** Deleting a symlink with `rm` removes only the symlink, not the target. This is almost always what you want. To remove the target, you must `rm` the actual file or directory, not the symlink pointing to it.
===
---
term: systemd
slug: systemd
cluster: linux
---
systemd is the init system and service manager used by virtually all modern Linux distributions. As PID 1, it is the first process after the kernel boots and the parent of all other processes. It manages service lifecycle, logging, timers, and system state.

+++
## What Is systemd in Simple Terms

When a Linux server boots, the kernel starts exactly one process: PID 1. That process is responsible for starting everything else — all system services, all application daemons, all background jobs. On all modern Linux distributions (Ubuntu, Debian, RHEL, CentOS, Amazon Linux, Arch), PID 1 is systemd.

systemd replaced the older SysV init system and fundamentally changed how Linux service management works. Instead of shell scripts in `/etc/init.d/`, services are described in declarative unit files. Instead of sequential startup, services start in parallel where dependencies allow. Instead of syslog only, logs go to the journal (journald) with structured metadata.

**systemd boot sequence:**

    Kernel
         |
         v
    PID 1: systemd starts
         |
         v
    Read unit files
    /usr/lib/systemd/system/
    /etc/systemd/system/
         |
         v
    Resolve dependencies
    (After=, Requires=, Wants=)
         |
         v
    Start units in parallel
    (where dependencies allow)
         |
         +-- sshd.service
         +-- postgresql.service
         +-- nginx.service (after network.target)
         +-- myapp.service (after postgresql.service)
         |
         v
    multi-user.target reached -- server is ready


### How It Works

systemd reads unit files that describe each service, then manages their lifecycle. It handles dependencies, restarts failures, and collects logs.

    Kernel boots
         |
         v
    systemd (PID 1) starts
         |
         v
    Reads unit files from:
    /etc/systemd/system/       (admin-created, highest priority)
    /usr/lib/systemd/system/   (package-installed)
         |
         v
    Resolves dependencies (After=, Requires=, Wants=)
         |
         v
    Starts services in parallel where possible
    nginx start does NOT wait for postgresql start
    unless nginx unit has: After=postgresql.service
         |
         v
    Target reached: multi-user.target
    Server is ready

**Unit types:**

```text
.service    A daemon or one-shot process
.socket     Network socket (activates a service on connection)
.timer      Scheduled execution (replacement for cron)
.mount      Filesystem mount point
.target     Group of units (like a runlevel)
.path       Filesystem path monitoring

Most common for DevOps: .service and .timer
```

**Essential systemctl commands:**

```bash
## Start, stop, restart a service
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx

## Reload config without restarting (sends SIGHUP)
sudo systemctl reload nginx

## Enable at boot (creates symlink in target's wants directory)
sudo systemctl enable nginx
sudo systemctl enable --now nginx  ## enable AND start immediately

## Disable from boot
sudo systemctl disable nginx

## Check status
systemctl status nginx
## nginx.service - A high performance web server
##    Loaded: loaded (/lib/systemd/system/nginx.service; enabled)
##    Active: active (running) since Mon 2024-01-15 10:00:00 UTC; 2h ago
##   Process: 1100 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
##  Main PID: 1101 (nginx)

## Show all services and their state
systemctl list-units --type=service
systemctl list-units --type=service --state=failed

## Reload systemd after editing unit files
sudo systemctl daemon-reload
```

**Reading journald logs:**

```bash
## Logs for a specific service
journalctl -u nginx

## Follow logs live
journalctl -u nginx -f

## Last 50 lines
journalctl -u nginx -n 50

## Logs since a time
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx --since "2024-01-15 10:00" --until "2024-01-15 11:00"

## Only error and above
journalctl -u nginx -p err

## All logs without pager
journalctl -u nginx --no-pager | grep ERROR
```

### Practical Commands

```bash
## The complete service management workflow
sudo systemctl daemon-reload     ## after editing unit files
sudo systemctl enable myapp      ## start at boot
sudo systemctl start myapp       ## start now
systemctl status myapp           ## verify running
journalctl -u myapp -f           ## follow logs
sudo systemctl restart myapp     ## restart
sudo systemctl stop myapp        ## stop
sudo systemctl disable myapp     ## do not start at boot
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Service not starting | `journalctl -u servicename -n 50` | Error messages from last start attempt |
| Service keeps restarting | `systemctl status servicename` | Restart count and exit code |
| Unit file change not picked up | `sudo systemctl daemon-reload` | Must reload after editing unit files |
| Boot slow | `systemd-analyze blame` | Services taking longest to start |

> 💡 **Tip:** `systemctl status servicename` is always the first command when a service is not working. It shows the active state, recent log lines, the PID, and the exit code if the service failed. The last few log lines alone resolve 80% of simple service failures.

> 📌 **Remember:** After editing a systemd unit file, you must run `sudo systemctl daemon-reload` for systemd to pick up the changes. Editing the file without reloading means the changes are invisible to systemd — it still runs the old configuration.
===
---
term: Unit File
slug: systemd-unit-file
cluster: linux
---
A systemd unit file is a configuration file that describes a service, socket, timer, or other system resource managed by systemd. Unit files have three sections: [Unit] for metadata and dependencies, [Service] for execution details, and [Install] for boot-time configuration.

+++
## What Is a Unit File in Simple Terms

A unit file is a recipe card for systemd. It tells systemd everything it needs to know about a service: what to run, who to run it as, what it depends on, what to do if it crashes, and whether to start it at boot.

Before systemd, starting a service required writing a shell script with dozens of lines handling process management, PID files, logging, and restart logic. A systemd unit file does all of that in 15-20 lines of declarative configuration.

**Unit file structure:**

    /etc/systemd/system/payment-service.service
    +----------------------------------------+
    | [Unit]                                  |
    |   Description=Payment Processing API    |
    |   After=postgresql.service              |
    +----------------------------------------+
    | [Service]                               |
    |   User=payment-svc                      |
    |   ExecStart=/usr/bin/node index.js      |
    |   EnvironmentFile=/etc/payment/env      |
    |   Restart=on-failure                    |
    |   RestartSec=5                          |
    +----------------------------------------+
    | [Install]                               |
    |   WantedBy=multi-user.target            |
    +----------------------------------------+


### How It Works

Unit files are INI-style configuration with three sections. systemd reads them from specific directories, with later directories overriding earlier ones.

```text
Unit file search order (later wins):
/usr/lib/systemd/system/   Installed by packages -- do not edit
/etc/systemd/system/       Admin overrides -- edit these
```

**Complete unit file anatomy:**

```ini
[Unit]
## Description shown in systemctl status
Description=My Payment Service

## Start after these units are active
After=network.target postgresql.service redis.service

## If these fail, this unit fails too
Requires=postgresql.service

## If these fail, try to start anyway
Wants=redis.service

[Service]
## Run as this user and group (never root)
User=payment-svc
Group=payment-svc

## Working directory
WorkingDirectory=/opt/payment-service

## The command to run
ExecStart=/usr/bin/node /opt/payment-service/index.js

## Command to gracefully stop (optional -- default is SIGTERM)
ExecStop=/bin/kill -TERM $MAINPID

## Command to reload config without restarting
ExecReload=/bin/kill -HUP $MAINPID

## Load environment variables from a file
## This is how secrets stay out of unit files
EnvironmentFile=/etc/payment-service/env

## Or set individual environment variables
Environment=NODE_ENV=production
Environment=PORT=4000

## Restart policy
## on-failure: restart if exits with non-zero or killed by signal
Restart=on-failure
RestartSec=5            ## wait 5 seconds before restarting
StartLimitInterval=60   ## within 60 seconds
StartLimitBurst=3       ## allow max 3 restarts before giving up

## Service type
## simple: ExecStart process IS the service (most common)
## forking: service forks and the parent exits (old-style daemons)
## oneshot: runs once and exits (good for setup scripts)
Type=simple

## File descriptor limits
LimitNOFILE=65536       ## override ulimit for this service

[Install]
## Which target to start this service in
## multi-user.target = standard server mode (no GUI)
WantedBy=multi-user.target
```

**Overriding package unit files without editing them:**

```bash
## Create an override directory
sudo mkdir -p /etc/systemd/system/nginx.service.d/

## Create an override file -- only the sections you change
sudo tee /etc/systemd/system/nginx.service.d/override.conf << 'EOF'
[Service]
LimitNOFILE=65536
Restart=always
RestartSec=3
EOF

## Reload and restart
sudo systemctl daemon-reload
sudo systemctl restart nginx

## The easier way -- systemctl edit opens editor and creates override
sudo systemctl edit nginx
```

### Practical Commands

```bash
## Show full unit file content
systemctl cat nginx

## Show all overrides applied
systemctl cat nginx | head -5  ## first line shows which file

## Validate unit file syntax before applying
systemd-analyze verify /etc/systemd/system/myapp.service

## Show unit file location
systemctl show -p FragmentPath nginx

## List all unit files and their state
systemctl list-unit-files --type=service
```

### Troubleshooting

| Symptom | Command | What to Look For |
|:--- |:--- |:--- |
| Unit file change ignored | `sudo systemctl daemon-reload` | Must reload after any file edit |
| Service exits immediately | `journalctl -u service -n 20` | Exit code and error message |
| Wrong user running service | `systemctl show service -p User` | User directive in unit file |
| Environment not loading | `systemctl show service -p EnvironmentFiles` | Path and whether file exists |

> 💡 **Tip:** Use `systemd-analyze verify /etc/systemd/system/myapp.service` before reloading. It catches syntax errors in unit files before you try to start the service. A syntax error can make the service silently do nothing or fail to load.

> ⚠️ **Security:** Never put secrets (passwords, API keys) directly in unit files. Unit files are readable by any user with `systemctl cat`. Use `EnvironmentFile=/etc/service/env` to load secrets from a file with restricted permissions (chmod 640, chown root:service-group). The environment file is not readable by ordinary users but is loaded by systemd before starting the service.
===
