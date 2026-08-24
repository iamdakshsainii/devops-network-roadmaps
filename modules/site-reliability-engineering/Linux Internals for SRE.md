---
title: "Linux Internals for SRE"
slug: "linux-internals-sre"
tags: "LINUX,KERNEL,SRE,CGROUPS,OBSERVABILITY"
description: "Master Linux kernel internals for SRE work - process lifecycle, memory management, cgroups, namespaces, CPU scheduler, and production diagnosis using /proc, strace, and eBPF."
primaryKeyword: "linux internals sre"
---

## The Production Incident That Changes How You Think About Linux

It is 3 AM. Hotstar's streaming service is throwing 503s for 2 million concurrent users during an IPL match. Your on-call rotation fires. You SSH in and run `systemctl status streaming-api` - it says `active (running)`. You run `top` - CPU looks fine. You run `free -h` - memory looks fine. Everything looks fine. But users cannot stream.

The actual problem: a single upstream payment microservice had leaked 60,000 open file descriptors. The kernel's per-process FD limit was hit. New incoming TCP connections from the CDN were silently failing because the process could not call `accept()` - no file descriptor left to represent the new socket. The service was running perfectly. It just could not accept new work.

`systemctl` could not tell you this. `top` could not tell you this. Only reading `/proc/<pid>/fd/` and knowing what you were looking at could tell you this - in under 30 seconds, during a live P0.

This module teaches you what is happening inside the kernel that every surface-level tool hides from you. You already know how to use `systemctl`, `ps`, `top`, and `kill` from the Linux Fundamentals module. This module goes underneath those tools - to the syscall level, the memory page level, the cgroup boundary level - so that when the tools lie to you at 3 AM, you still know exactly where to look.

## Understanding the Linux Boot Process and Failure Points

Before a single process runs, the kernel has to get off the ground. Understanding boot is not academic - it is how you diagnose a server that will not come back after a reboot, a kernel panic with no logs, or a service that does not start even though its binary exists.

### What actually happens between power-on and your first prompt

Think of boot as a relay race. Each stage has one job, and if it drops the baton, the next stage never runs. The failure mode at each stage is completely different.

    Stage 1: BIOS / UEFI
    Power on -> firmware runs from ROM chip on motherboard
    Checks: CPU, RAM slots, storage detected
    Finds: the first bootable disk (MBR or GPT partition table)
    Hands off to: the bootloader stored in the first 512 bytes of disk

    Stage 2: GRUB (Grand Unified Bootloader)
    Reads its config from /boot/grub/grub.cfg
    Shows the boot menu (or skips it after timeout)
    Loads: the kernel image (vmlinuz) into RAM
    Loads: initramfs - a tiny temporary filesystem in RAM
    Hands off to: the kernel

    Stage 3: Kernel Init
    Decompresses itself (vmlinuz is a compressed archive)
    Detects all hardware: CPU cores, RAM, storage controllers
    Mounts the initramfs as temporary root (/)
    Runs scripts from initramfs to find and mount the REAL root disk
    Pivots root to the real disk
    Runs: /sbin/init as PID 1

    Stage 4: systemd (PID 1)
    The very first real process - parent of everything
    Reads /etc/systemd/system/ unit files
    Starts services in dependency order
    Gives you the login prompt when the default.target is reached

**What breaks at each stage and how to diagnose it:**

| Stage | Failure Symptom | Diagnosis Tool |
| :--- | :--- | :--- |
| BIOS/UEFI | No POST, black screen, beep codes | Physical access, BIOS console |
| GRUB | Grub rescue prompt, file not found | Boot from rescue media, `grub-install` |
| Kernel init | Kernel panic: unable to mount root | Boot older kernel from GRUB menu |
| initramfs | Drops to initramfs shell | `lsinitramfs /boot/initrd.img` |
| systemd | Services fail, no network | `journalctl -b` for boot logs |

```bash
## Read all logs from the most recent boot
journalctl -b

## Read logs from the PREVIOUS boot - critical when server crashed and rebooted
journalctl -b -1

## See why a specific service failed to start during boot
journalctl -b -u nginx --no-pager

## Check what systemd target the system booted into
systemctl get-default
## Output: multi-user.target (server) or graphical.target (desktop)

## See the boot time breakdown - which services took longest
systemd-analyze blame | head -20

## Full critical chain - the bottleneck in your boot time
systemd-analyze critical-chain
```

### Why systemd as PID 1 matters for SRE work

**PID 1** is not just the first process - it has a special role in the Unix process model. Every process has a parent. When a parent process dies, its children become orphans. The kernel reassigns orphaned processes to PID 1. If PID 1 dies, the kernel panics - there is no recovery path.

This means systemd is responsible for reaping zombie processes from the entire system, not just its own children. It is also responsible for the signal behaviour of every service it manages - if you send SIGTERM to a service, systemd is the one that sends it to the process and waits for it to exit cleanly before declaring it stopped.

```bash
## PID 1 is always systemd on modern Linux
ps -p 1 -o pid,ppid,cmd
## Output:
##   PID  PPID CMD
##     1     0 /sbin/init

## Everything else has PID 1 somewhere in its ancestor chain
pstree -p | head -30
```

> 📌 **Remember:** If a container has PID 1 = your application (not an init system), and your app crashes, the container exits immediately. There is no one to reap zombie child processes either. This is why production containers should use `tini` or `dumb-init` as PID 1, not your app directly.

## Process Lifecycle at the Syscall Level

You already know processes exist. This section explains how they are born, how they communicate, and how they die at the kernel level - because most production process problems (zombie processes, defunct entries in `ps`, signal delivery failures) are invisible unless you understand this layer.

### How fork and exec actually create a process

Every process in Linux is created by another process using two syscalls working together: `fork()` and `exec()`. There is no other way.

Think of it like this: imagine a photocopier that can copy itself. `fork()` is the copy operation - it produces an identical duplicate. `exec()` is what happens next - the copy tears itself apart and rebuilds as something completely different.

    fork() - Create a near-identical copy of the current process
    |
    +-> Parent process continues running with original code
    |   Parent gets: return value = child's PID
    |
    +-> Child process starts running the same code
        Child gets: return value = 0 (this is how it knows it is the child)
        Child has: copy of parent's memory, same open files, same env vars
        Child does: calls exec() to replace itself with the new program

    exec() - Replace the current process image with a new program
    |
    +-> Kernel loads the new binary from disk into memory
    +-> Old code and data are completely replaced
    +-> New program starts executing from its entry point
    +-> Open file descriptors are preserved (unless marked close-on-exec)

```bash
## Watch these syscalls happen in real time with strace
## Run strace on bash itself - see it fork and exec when you run a command
strace -f -e trace=clone,execve bash 2>&1 | head -50

## The -f flag follows child processes (fork)
## clone() is the modern Linux equivalent of fork()
## execve() is the exec syscall

## Simpler: trace just the fork+exec of a single command
strace -e trace=clone,execve ls /tmp 2>&1
## You will see: execve("/bin/ls", ["ls", "/tmp"], ...) = 0
```

> **Note:** `strace` attaches to a process and intercepts every syscall it makes, showing you the arguments and return values. It is the X-ray of Linux process debugging - it shows you exactly what a process is asking the kernel to do.

### Zombie processes - the undead that haunt production

A **zombie process** is a process that has finished executing but has not been cleaned up by its parent yet. It is dead - it uses no CPU, no memory, no resources - but it still occupies a slot in the process table and has a PID reserved.

How does this happen? When a process exits, it leaves behind an exit status code - a number saying how it finished (success = 0, various failures = non-zero). The parent process is supposed to call `wait()` to collect this exit code. Until the parent calls `wait()`, the dead process stays in the process table as a zombie.

    Child process exits
          |
    Kernel marks it ZOMBIE (Z state in ps output)
    Kernel holds: exit code, PID, resource usage stats
    Kernel waits for parent to call wait()
          |
    Parent calls wait()  <-- this MUST happen
          |
    Kernel releases the process table entry
    PID is freed, zombie is gone

The problem is when a parent **never calls `wait()`** - either because it is poorly written, or because it is so overloaded it cannot keep up with dying children.

```bash
## Spot zombies - look for Z in the STAT column
ps aux | grep 'Z'
## Or look for [defunct] in the command column
ps aux | awk '$8 == "Z" {print $0}'

## Example zombie output:
## USER    PID  %CPU %MEM STAT COMMAND
## nobody  4821  0.0  0.0 Z    [java] <defunct>

## Find the parent of a zombie (the one that needs to call wait())
## Get the PPID of the zombie process
ps -o ppid= -p 4821
## Output: 4800  <- this is the parent PID

## Check what the parent is doing
ps -p 4800 -o pid,ppid,stat,cmd

## How many zombies exist right now?
ps aux | awk '$8 == "Z"' | wc -l
```

**Why zombies matter in production:** Each zombie holds one slot in the process table. The process table has a finite limit (usually 32768 PIDs by default). A poorly written Java application spawning threads that become zombies can exhaust the PID space. New processes - including health check scripts, log rotation jobs, monitoring agents - will fail to spawn. The system appears to lock up even though CPU and memory are fine.

> 🔴 **Common Mistake:** People try to kill zombie processes with `kill -9`. This does nothing - the zombie is already dead. The fix is to kill or fix the parent process so it calls `wait()`. Once the parent calls `wait()` or the parent dies (after which PID 1 reaps the zombies), the zombies disappear.

### Orphan processes - when parents die first

An **orphan process** is the opposite situation: the parent dies while the child is still running. The child is not dead - it is actively running - but it has no parent.

The kernel immediately reparents orphans to PID 1 (systemd). Systemd will call `wait()` when they eventually die. Orphans are not a problem in themselves - they keep running fine. The issue is that they are now disconnected from any session or terminal, which means they will not receive terminal signals like SIGHUP when you close your SSH session.

This is exactly why `nohup` and `disown` exist - they intentionally orphan your background processes so they survive SSH disconnection.

```bash
## See the parent-child relationships in tree form
pstree -p

## Find all processes whose parent is PID 1 (reparented orphans OR legitimate daemons)
ps -eo pid,ppid,cmd | awk '$2 == 1 {print}'

## Check the PPID of any process
ps -o pid,ppid,cmd -p <PID>
```

### Signals - how processes talk to each other

**Signals** are the kernel's mechanism for sending notifications to processes. They are asynchronous - a process can receive a signal at any point during execution, even in the middle of another operation.

The most important signals for SRE work:

| Signal | Number | Default action | Meaning |
| :--- | :--- | :--- | :--- |
| SIGHUP | 1 | Terminate | Terminal closed, or "reload config" by convention |
| SIGINT | 2 | Terminate | Ctrl+C from keyboard |
| SIGTERM | 15 | Terminate | Polite shutdown request - can be caught and handled |
| SIGKILL | 9 | Kill immediately | Cannot be caught or ignored - kernel kills directly |
| SIGSTOP | 19 | Suspend | Cannot be caught - kernel suspends the process |
| SIGCONT | 18 | Resume | Resume a stopped process |
| SIGCHLD | 17 | Ignore | Child process died - parent receives this |

```bash
## Send SIGTERM (polite - process can clean up)
kill 1234
kill -15 1234
kill -TERM 1234

## Send SIGKILL (instant - no cleanup possible)
kill -9 1234
kill -KILL 1234

## Why SIGKILL cannot be ignored:
## SIGTERM: kernel delivers to process -> process handles it -> process exits
## SIGKILL: kernel kills the process directly -> process never even sees it

## nginx specifically uses SIGHUP to reload its config without downtime
kill -HUP $(cat /var/run/nginx.pid)
## nginx receives SIGHUP -> re-reads nginx.conf -> gracefully drains old workers -> starts new workers

## Send signal to all processes with a name
pkill -TERM nginx
killall -TERM nginx

## Ctrl+C = SIGINT to the foreground process group (more on process groups later)
## Ctrl+Z = SIGSTOP to the foreground process group
## Ctrl+\ = SIGQUIT (like SIGTERM but also dumps core)
```

> 💡 **Tip:** Always try SIGTERM first and wait 5-10 seconds. If the process is well-written, it will shut down cleanly - flushing buffers, closing database connections, finishing in-flight requests. SIGKILL skips all of that and is how you cause data corruption, incomplete database transactions, and half-written log files.

## File Descriptors and the Open File Table

This is the concept behind the Hotstar incident from the introduction. File descriptors are one of the most misunderstood parts of Linux, and exhausting them causes some of the strangest production failures - because the application appears healthy but silently cannot accept new connections or open new files.

### The three-layer model that explains everything

Most people think: "a file descriptor is a number that represents an open file." This is true but incomplete. There are actually three layers involved, and understanding all three is what makes `lsof` output make sense.

    Layer 1: File Descriptor Table (per-process)
    Each process has its own table of integers: 0, 1, 2, 3, 4, ...
    Each integer is a "file descriptor" (FD)
    The FD just points to an entry in Layer 2
    
    Layer 2: Open File Description Table (kernel-wide)
    One global table for the entire kernel
    Each entry holds:
      - current file offset (position for read/write)
      - open flags (read-only? write-only? append?)
      - pointer to the inode (Layer 3)
    
    Layer 3: Inode Table (filesystem)
    The actual file metadata: size, permissions, timestamps
    The actual data blocks on disk

    Process A           Kernel Open File Table      Filesystem Inodes
    FD 0 (stdin) -----> entry 0 (offset=0) -------> /dev/pts/0
    FD 1 (stdout) ----> entry 1 (offset=0) -------> /dev/pts/0
    FD 2 (stderr) ----> entry 2 (offset=0) -------> /dev/pts/0
    FD 3 (log file) --> entry 3 (offset=4096) ----> /var/log/app.log
    FD 4 (socket) ----> entry 4 (offset=0) -------> [socket]

**Why the three-layer model matters - the dup() case:**

When you duplicate a file descriptor (`dup()` syscall), both FDs point to the **same Open File Description**. This means they share the same file offset. Reading through FD 5 advances the position that FD 6 also sees.

This is how shell redirection works: `2>&1` duplicates stderr to point at the same Open File Description as stdout.

```bash
## See all file descriptors for a running process
ls -la /proc/<PID>/fd/
## Each symlink is one FD pointing to what it represents

## Example output for a web server process (PID 2847):
ls -la /proc/2847/fd/
## lrwxrwxrwx 0 -> /dev/null
## lrwxrwxrwx 1 -> /dev/null
## lrwxrwxrwx 2 -> /var/log/nginx/error.log
## lrwxrwxrwx 3 -> socket:[22183]  <- listening socket
## lrwxrwxrwx 4 -> socket:[22184]  <- client connection 1
## lrwxrwxrwx 5 -> socket:[22185]  <- client connection 2
## ... potentially thousands of socket entries for a busy server

## Count how many FDs a process has open right now
ls /proc/2847/fd | wc -l

## lsof gives you the same info in a friendlier format
lsof -p 2847 | head -20
lsof -p 2847 | wc -l   ## total FD count

## See FD usage across ALL processes sorted by count
## This finds the process leaking file descriptors
lsof 2>/dev/null | awk '{print $2}' | sort | uniq -c | sort -rn | head -10
```

### Ulimits - the ceiling that kills your service at the worst moment

Every process has **ulimits** - resource limits set by the kernel. The most critical for web services is `RLIMIT_NOFILE` - the maximum number of open file descriptors per process.

There are two kinds of limit:

* **Soft limit** - the current enforced limit. The process will get EMFILE error when it hits this.
* **Hard limit** - the ceiling. The process can raise its soft limit up to the hard limit, but cannot exceed it. Only root can raise the hard limit.

```bash
## Check your current shell's limits
ulimit -n          ## soft limit for open files
ulimit -Hn         ## hard limit for open files
ulimit -a          ## all limits at once

## Typical output on a default Ubuntu server:
## open files    (-n) 1024     <- way too low for a production web server

## Check limits for a RUNNING process (different from your shell)
cat /proc/2847/limits
## Output:
## Limit                     Soft Limit   Hard Limit   Units
## Max open files            65536        65536        files
## Max processes             32768        32768        processes

## Increase limit temporarily (only up to hard limit)
ulimit -n 65536

## Increase permanently for a specific service via systemd
## Edit /etc/systemd/system/myapp.service:
## [Service]
## LimitNOFILE=65536

## Increase permanently system-wide for all users
echo "* soft nofile 65536" >> /etc/security/limits.conf
echo "* hard nofile 65536" >> /etc/security/limits.conf
## Requires logout/login to take effect

## The kernel-wide maximum (ceiling for all processes combined)
cat /proc/sys/fs/file-max
## And current usage
cat /proc/sys/fs/file-nr
## Output: 12288   0   1048576
## Meaning: 12288 open, 0 free slots in kernel table, 1048576 maximum
```

> ⚠️ **Security:** Setting ulimits too high (`LimitNOFILE=unlimited`) can cause a single misbehaving process to exhaust the kernel-wide file table. Set a high but finite value like 65536 or 524288 for production services. Always set this in the systemd unit file, not just in `/etc/security/limits.conf` - systemd units do not inherit PAM limits by default.

## Memory Management - What the Kernel Does With Your RAM

Running out of memory is one of the most misdiagnosed production problems. People see low `free` memory and panic. They add swap or restart services unnecessarily. Understanding what the kernel actually does with RAM prevents this - and helps you catch the cases where memory really is the problem.

### Virtual memory - every process lives in its own universe

Each process thinks it owns the entire memory address space of the machine. A process running on a 4GB server might address memory location `0x7fff000` just like any other process - but they are not actually accessing the same physical RAM. This is **virtual memory**.

The kernel maintains a **page table** for each process - a translation map that converts virtual addresses (what the process sees) to physical addresses (where the data actually is in RAM).

    Process thinks it owns all 64-bit address space:
    0x0000000000000000 -> 0xFFFFFFFFFFFFFFFF

    Kernel's page table translates:
    Process virtual 0x400000  ->  Physical RAM frame 0x1A3000  (code)
    Process virtual 0x600000  ->  Physical RAM frame 0x2B1000  (data)
    Process virtual 0x7fff000 ->  Physical RAM frame 0x0C2000  (stack)
    Process virtual 0x800000  ->  Swap on disk (not in RAM right now)

Benefits of virtual memory:
* Processes are fully isolated - process A cannot read process B's memory even at the same virtual address
* More total memory than physical RAM (via swap)
* Memory can be shared between processes (shared libraries mapped to different virtual addresses but same physical frames)
* Copy-on-write after `fork()` - parent and child share physical pages until one writes, then the kernel creates a private copy

```bash
## See a process's virtual memory layout
cat /proc/2847/maps
## Output shows: start-end address, permissions, offset, device, inode, name
## 7f8a2c000000-7f8a2c200000 rw-p 00000000 00:00 0
## 7f8a2c200000-7f8a2c400000 r--p 00000000 08:01 131074 /lib/x86_64-linux-gnu/libc.so

## Summary of virtual memory usage for a process
cat /proc/2847/status | grep -E "VmRSS|VmSize|VmSwap|VmPeak"
## VmPeak:   512000 kB  <- peak virtual memory size ever used
## VmSize:   480000 kB  <- current virtual memory size
## VmRSS:    120000 kB  <- Resident Set Size (actually in RAM right now)
## VmSwap:     8000 kB  <- how much is on swap disk

## VmRSS is the real number - what is actually consuming physical RAM
## VmSize includes mapped but not loaded pages - always larger than VmRSS
```

### The page cache - why "free" memory is misleading

The kernel is smart about RAM. Any time you read a file, the kernel copies it into RAM and keeps it there in the **page cache**. Next time you read the same file, it comes from RAM instead of disk - orders of magnitude faster. The kernel uses every byte of available RAM for this cache.

This is why `free -h` shows almost no free memory on a healthy, busy Linux server - the kernel has cached everything it can. This is **intentional and good**.

```bash
free -h
##               total   used    free    shared  buff/cache   available
## Mem:           15Gi   3.2Gi   200Mi   512Mi   12Gi         11Gi

## "free" = 200MB looks alarming but is meaningless
## "available" = 11GB is what actually matters
## available = free + page cache that can be evicted instantly if needed

## The available column is what you monitor in production alerts
## Alert when available drops below your safety threshold (e.g. < 10% of total)

## See current page cache details
cat /proc/meminfo | grep -E "MemTotal|MemFree|MemAvailable|Cached|Buffers|SwapTotal|SwapFree"
## MemTotal:     16384000 kB
## MemFree:        204800 kB   <- nearly zero but that is fine
## MemAvailable:  11534336 kB  <- this is what matters
## Buffers:        524288 kB   <- block device cache
## Cached:       12386304 kB   <- file page cache

## Drop the page cache (useful for benchmarking - not for production)
## sync first to write dirty pages to disk, then drop
sync
echo 3 | sudo tee /proc/sys/vm/drop_caches
```

### The OOM Killer - how the kernel chooses who dies

When the system truly runs out of memory (not page cache - actual allocatable memory), the kernel activates the **OOM (Out of Memory) Killer**. It has to kill something to free memory. The question is: what does it kill?

The kernel scores each process with an **oom_score** from 0 to 1000. Higher score = more likely to be killed. The score is calculated based on:

* How much memory the process uses (main factor - bigger = higher score)
* How long it has been running (longer = slightly lower score)
* Whether it has been manually adjusted via `oom_score_adj`

`oom_score_adj` is the knob you control. Range: -1000 to +1000.
* `-1000` = never kill this process (use for critical system daemons)
* `0` = default, no adjustment
* `+1000` = kill this first

```bash
## Check the OOM score of any process
cat /proc/2847/oom_score
## Output: 342   <- relatively high, will be killed before lower-scored processes

## Check the current adjustment for a process
cat /proc/2847/oom_score_adj
## Output: 0   <- no manual adjustment

## Protect a critical process from OOM killer
## (run as root - cannot be undone by the process itself)
echo -1000 > /proc/$(pgrep postgres)/oom_score_adj

## Make a process more likely to be killed (e.g. a batch job that should die first)
echo 500 > /proc/$(pgrep batch-worker)/oom_score_adj

## When OOM kill happens, it is in the kernel log
dmesg | grep -i "oom\|killed process\|out of memory"
## Output:
## [1234567.890] Out of memory: Kill process 4821 (java) score 742 or sacrifice child
## [1234567.891] Killed process 4821 (java) total-vm:4096000kB, anon-rss:3584000kB

## The "score 742" tells you exactly why that process was chosen
## anon-rss is the anonymous memory (heap) that gets freed when it dies

## journalctl also catches OOM kills
journalctl -k | grep -i "oom\|killed process"
```

> 📌 **Remember:** When Kubernetes says a pod was `OOMKilled`, it does NOT mean the host ran out of memory. It means the pod exceeded its memory **limit** (the cgroup boundary). The kernel's OOM killer fired within the cgroup, not for the whole host. You can have an OOMKilled pod on a host with 10GB free RAM.

## Reading /proc and /sys Without External Tools

During a production incident, tools like `ps`, `top`, and `htop` may not be installed (inside a minimal container), may be broken (their own processes failing), or may be too slow (you need to script a tight monitoring loop). `/proc` and `/sys` are always there - they are the kernel exposing its own state as files. No tool required.

### The /proc filesystem - the kernel's window into itself

`/proc` is a **virtual filesystem** - it has no data on disk. Every file and directory you see is generated on-demand by the kernel when you read it. Reading `/proc/meminfo` does not read a log file - it asks the kernel for the current memory state right now.

```bash
## /proc/<PID>/ - everything about one specific process
ls /proc/2847/
## cmdline    - the command that started this process
## cwd        - symlink to current working directory
## environ    - environment variables as null-separated string
## exe        - symlink to the binary being executed
## fd/        - directory of FD symlinks (as shown earlier)
## limits     - resource limits (ulimits)
## maps       - virtual memory layout
## net/       - network stats for this process
## oom_score  - OOM kill score
## smaps      - detailed memory map with RSS per region
## stat       - process stats (CPU times, state, PPID)
## status     - human-readable process status

## Read what command launched a process (handles spaces in args correctly)
cat /proc/2847/cmdline | tr '\0' ' '
## Output: /usr/bin/python3 /opt/razorpay/payment-service/server.py --port 8080

## Read environment variables for a process
cat /proc/2847/environ | tr '\0' '\n' | grep -E "PORT|DB_HOST|NODE_ENV"

## Get process state, CPU time, memory from the raw stat file
## Field 3 is state: R=running S=sleeping D=disk wait Z=zombie T=stopped
cat /proc/2847/stat | awk '{print "State:", $3, "| PPID:", $4, "| User CPU (jiffies):", $14, "| Sys CPU:", $15}'

## The status file is more human-readable
cat /proc/2847/status
## Name: python3
## State: S (sleeping)
## Pid: 2847
## PPid: 2846
## Threads: 8
## VmRSS: 120000 kB
## VmSize: 480000 kB
```

```bash
## Global system stats in /proc (not per-process)

## CPU info
cat /proc/cpuinfo | grep -E "processor|model name|cpu MHz" | head -12

## Memory info (the real numbers, not free's interpretation)
cat /proc/meminfo

## Load average: 1min, 5min, 15min, runnable procs, total procs, last PID
cat /proc/loadavg
## Output: 2.45 1.87 1.23 3/342 4821
## 2.45 = 1min load, 3 = processes running RIGHT NOW, 342 = total processes

## Currently open files kernel-wide
cat /proc/sys/fs/file-nr
## Output: 14328 0 1048576
## 14328 open, 0 free cache slots, 1048576 max

## Network connections and their states
cat /proc/net/tcp
## Column 3 is local address (hex), column 4 is remote, column 5 is state
## State 0A = LISTEN, 01 = ESTABLISHED, 06 = TIME_WAIT

## Disk I/O stats per device (updated in real time)
cat /proc/diskstats
## Fields: major minor device reads_completed reads_merged sectors_read ...
```

### /sys - tuning the kernel at runtime

`/sys` exposes kernel parameters that you can read AND write to tune behaviour without rebooting. Changes to `/sys` are lost on reboot - use `/etc/sysctl.conf` for permanent changes.

```bash
## /sys/block/<device>/ - storage device parameters
ls /sys/block/sda/queue/
## scheduler      - I/O scheduler (mq-deadline, kyber, bfq, none)
## nr_requests    - depth of the I/O request queue
## read_ahead_kb  - how much to pre-read ahead

## Check and change the I/O scheduler for SSD optimization
cat /sys/block/sda/queue/scheduler
## Output: [mq-deadline] kyber bfq none  <- current is in brackets

## For SSDs and NVMe, 'none' or 'mq-deadline' is usually better
echo mq-deadline > /sys/block/sda/queue/scheduler

## Increase read-ahead for large sequential reads (backup, ETL)
echo 4096 > /sys/block/sda/queue/read_ahead_kb

## /sys/class/net/<interface>/ - network interface parameters
cat /sys/class/net/eth0/speed         ## interface speed in Mbps
cat /sys/class/net/eth0/statistics/rx_bytes   ## bytes received
cat /sys/class/net/eth0/statistics/tx_bytes   ## bytes sent

## Key kernel parameters via sysctl (reads/writes /proc/sys/)
sysctl vm.swappiness           ## how aggressively to use swap (0-100)
sysctl net.core.somaxconn      ## max listen() queue depth for TCP connections
sysctl net.ipv4.tcp_tw_reuse   ## reuse TIME_WAIT sockets (useful for high-traffic servers)

## Tune for a high-throughput API server
sysctl -w net.core.somaxconn=65535
sysctl -w net.ipv4.tcp_tw_reuse=1
sysctl -w vm.swappiness=10     ## prefer RAM over swap for server workloads
```

## cgroups - The Kernel Mechanism Behind Every Container

When you run `kubectl apply -f deployment.yaml` and set `resources.limits.memory: 512Mi`, something real happens in the kernel. That 512Mi does not live in Kubernetes. It lives in a **cgroup**. Understanding this is what makes you an SRE instead of someone who just restarts pods.

### What cgroups actually are

**cgroups (control groups)** are a kernel feature that groups processes together and enforces resource limits on the group as a whole. They are the kernel-level answer to: "how do you stop one process from consuming all the CPU or all the memory on a shared machine?"

Think of it like a budget system for system resources. The kernel gives the entire machine a budget. cgroups let you divide that budget into named sub-budgets and enforce that no group spends more than its allocation.

    Physical Machine: 8 CPU cores, 16GB RAM
    |
    +-- cgroup: system.slice (systemd services)
    |   CPU: 2 cores max, Memory: 4GB max
    |   +-- nginx.service process(es)
    |   +-- postgres.service process(es)
    |
    +-- cgroup: kubepods (Kubernetes workloads)
        CPU: 6 cores max, Memory: 12GB max
        |
        +-- cgroup: pod-abc123 (one Pod)
        |   CPU: 0.5 cores max, Memory: 512MB max
        |   +-- container: app (your application)
        |   +-- container: sidecar (envoy/istio-proxy)
        |
        +-- cgroup: pod-def456 (another Pod)
            CPU: 2 cores max, Memory: 2GB max

```bash
## See the cgroup hierarchy on your system
systemd-cgls
## Or see just the Kubernetes pods
systemd-cgls /kubepods

## Find what cgroup a process belongs to
cat /proc/2847/cgroup
## Output:
## 12:memory:/kubepods/burstable/pod-abc123/container-id
## 8:cpu,cpuacct:/kubepods/burstable/pod-abc123/container-id
## The path after the colon is the cgroup path in /sys/fs/cgroup/

## Navigate to a container's cgroup
ls /sys/fs/cgroup/memory/kubepods/burstable/pod-abc123/container-id/
## memory.limit_in_bytes   <- the 512Mi limit from your YAML
## memory.usage_in_bytes   <- current usage
## memory.memsw.limit_in_bytes  <- swap limit
## memory.oom_control      <- OOM kill settings for this cgroup

## Read the actual limit
cat /sys/fs/cgroup/memory/kubepods/burstable/pod-abc123/container-id/memory.limit_in_bytes
## Output: 536870912  <- 512 * 1024 * 1024 = 512MB in bytes

## Read current usage
cat /sys/fs/cgroup/memory/kubepods/burstable/pod-abc123/container-id/memory.usage_in_bytes
## Output: 524288000  <- 500MB, getting close to the limit

## CPU quota (how many microseconds per period this cgroup gets)
cat /sys/fs/cgroup/cpu/kubepods/burstable/pod-abc123/container-id/cpu.cfs_quota_us
## Output: 50000  <- 50ms per 100ms period = 0.5 CPU cores
cat /sys/fs/cgroup/cpu/kubepods/burstable/pod-abc123/container-id/cpu.cfs_period_us
## Output: 100000  <- 100ms period
```

### cgroups v1 vs v2 - why the version matters

**cgroups v1** (still common on older systems, RHEL 7, Ubuntu 18.04): Each resource type (memory, CPU, blkio) has its own separate hierarchy in `/sys/fs/cgroup/memory/`, `/sys/fs/cgroup/cpu/`, etc. A process can be in different paths in each hierarchy. This causes complexity - different tools needed for different resources.

**cgroups v2** (modern default on Ubuntu 22.04, RHEL 9, Kubernetes 1.25+): Single unified hierarchy in `/sys/fs/cgroup/`. All resources managed in one place. Better for Kubernetes because memory and CPU limits are always on the same cgroup tree.

```bash
## Detect which version you are running
mount | grep cgroup
## cgroup v1:  "cgroup on /sys/fs/cgroup/memory type cgroup"
## cgroup v2:  "cgroup2 on /sys/fs/cgroup type cgroup2"

## cgroup v2 - everything under /sys/fs/cgroup/ unified
ls /sys/fs/cgroup/
## cgroup.controllers  cgroup.procs  memory.current  cpu.stat  io.stat

## cgroup v2 memory limit
cat /sys/fs/cgroup/kubepods.slice/pod-abc123/memory.max
## Output: 536870912   <- 512MB limit

## cgroup v2 memory current usage
cat /sys/fs/cgroup/kubepods.slice/pod-abc123/memory.current
## Output: 498073600   <- 475MB currently used

## See OOM events for a container (cgroup v2)
cat /sys/fs/cgroup/kubepods.slice/pod-abc123/memory.events
## anon 498073600
## oom 3          <- OOM killer fired 3 times in this cgroup
## oom_kill 2     <- 2 processes were killed
```

> 📌 **Remember:** When Kubernetes sets `resources.limits.memory: 512Mi`, it writes `536870912` to `memory.limit_in_bytes` (v1) or `memory.max` (v2). When the container's memory usage hits this number, the kernel's OOM killer fires **inside the cgroup** - it kills the biggest process in that cgroup, which is your app. The host machine may have gigabytes free. The pod still dies.

## Linux Namespaces - What a Container Really Is

A container is not a separate kernel. It is not a VM. It is a regular Linux process - the same as any other process on the host - but with a **restricted view of the system**. That restricted view is created by namespaces.

### The six namespaces that make a container

Linux has 7 namespace types (8 if you count time). Each one isolates a different aspect of the system view:

| Namespace | What it isolates | What the container sees |
| :--- | :--- | :--- |
| PID | Process IDs | Container's PID 1, not host's PID 1 |
| NET | Network interfaces and routing | Its own eth0, its own IP, its own ports |
| MNT | Filesystem mount points | Its own root filesystem (the image) |
| UTS | Hostname and domain name | Its own hostname, not the host's |
| IPC | Inter-process communication | Its own message queues and semaphores |
| USER | User and group IDs | UID 0 inside = non-root UID on host |

```bash
## See the namespaces of any process
ls -la /proc/2847/ns/
## lrwxrwxrwx mnt -> mnt:[4026531840]
## lrwxrwxrwx pid -> pid:[4026531836]
## lrwxrwxrwx net -> net:[4026532008]
## The number in brackets is the namespace ID

## If two processes share the same namespace ID, they are in the same namespace
## Compare a host process vs a container process:
ls -la /proc/1/ns/net        ## host PID 1 network namespace
ls -la /proc/4821/ns/net     ## container process network namespace
## Different IDs = different network namespace = isolated networking

## Enter a process's namespace (what 'kubectl exec' does internally)
nsenter --target 2847 --pid --mount --net -- /bin/bash
## Now you are inside that process's namespace view
## Your shell sees the same filesystem, network, and PID space as PID 2847

## See the PID namespace - what docker exec sees
nsenter --target 2847 --pid -- ps aux
## Container sees PID 1 = its own init, even though host sees it as PID 4821

## Create a new network namespace manually (what Docker does for each container)
ip netns add mycontainer
ip netns exec mycontainer ip addr show
## Only sees 'lo' - completely isolated network
ip netns exec mycontainer ip link set lo up
ip netns del mycontainer
```

The key insight: when you run `docker run`, Docker calls `clone()` with namespace flags. The new process starts in fresh namespaces. Its `/proc` shows only its own processes. Its `ip addr` shows only its own network interfaces. But it uses the exact same kernel as the host - there is only one kernel on the machine.

```bash
## Proof that containers share the host kernel
docker run alpine uname -r
## Output: 5.15.0-91-generic  <- exact same kernel version as the host
uname -r
## Output: 5.15.0-91-generic  <- identical

## The container cannot change kernel parameters (usually)
docker run alpine sysctl -w net.core.somaxconn=65535
## sysctl: setting key "net.core.somaxconn": Read-only file system
## The kernel namespace limits what the container can change
```

## The CPU Scheduler - Who Gets CPU Time and When

The Linux CPU scheduler makes thousands of decisions per second about which process runs on which CPU core. Most of the time this is invisible. It becomes visible during performance problems: why is my latency spiking even though CPU utilization is only 60%? Why is my batch job taking 3x longer on AWS than on bare metal?

### CFS - the Completely Fair Scheduler

**CFS (Completely Fair Scheduler)** is the default Linux scheduler since kernel 2.6.23. Its goal is simple: every runnable process should get an equal share of CPU time over time. It tracks how much CPU time each process has received using a **virtual runtime** counter. The process with the lowest virtual runtime (the one most behind on its fair share) gets scheduled next.

    Process A: virtual_runtime = 100ms  (has received 100ms of CPU)
    Process B: virtual_runtime =  50ms  (has received only 50ms of CPU)
    Process C: virtual_runtime = 150ms  (has received the most CPU)
    
    CFS picks Process B next - it is furthest behind its fair share
    After running Process B for a time slice, recalculate and repeat

**Nice values** adjust how much "weight" a process gets. Nice range: -20 (highest priority) to +19 (lowest priority). A process with nice -10 gets approximately twice as much CPU time as a process with nice 0.

```bash
## See nice values of running processes
ps -eo pid,ni,cmd | head -20
## NI column is the nice value

## Start a process with a lower priority (nice 10 = polite background work)
nice -n 10 ./batch-processor.sh

## Change nice value of a running process
renice -n 5 -p 2847      ## set to nice 5
renice -n -5 -p 2847     ## set to nice -5 (requires root)

## Real-time priority - bypasses CFS entirely (use with extreme care)
## For latency-critical processes like audio servers, trading systems
chrt -f 50 ./trading-algo   ## FIFO scheduling, priority 50

## See CPU scheduler stats for a process
cat /proc/2847/sched
## se.sum_exec_runtime  <- total CPU time this process has received
## nr_switches          <- how many times it was scheduled in/out
## nr_involuntary_switches  <- how many times it was preempted (kicked off CPU)
```

### CPU steal time - the hidden performance killer on cloud

**CPU steal time** is a metric unique to virtual machines (EC2, GCP, Azure VMs). It measures the percentage of time your VM *wanted* to run on a CPU but the hypervisor gave that CPU to another VM instead.

Think of it like a shared taxi. You booked the taxi (your vCPU), but the driver (the hypervisor) is also giving rides to other passengers. Sometimes when you need to go somewhere (your process needs CPU), the driver is busy with someone else. That waiting time is steal time.

On a noisy neighbour scenario - when another VM on the same physical host is hammering the CPUs - your steal time goes up. This causes increased latency and slower request processing even when `top` shows low CPU utilisation on your VM. Your processes are runnable but waiting.

```bash
## See steal time in top - the 'st' column in the CPU line
top
## %Cpu(s): 15.2 us, 3.1 sy, 0.0 ni, 78.3 id, 2.1 wa, 0.0 hi, 1.1 si, 0.2 st
##                                                                          ^^
##                                                    steal time = 0.2%

## 0-1% steal: normal, no impact
## 1-5% steal: noticeable, investigate if latency is elevated
## 5%+ steal: significant, consider moving to a dedicated host or different instance

## More detailed with vmstat (cpu steal is the final column 'st')
vmstat 1 10
## procs memory    swap     io   system   cpu
## r  b  swpd free   buff  cache  si so  bi bo  in  cs  us sy id wa st
## 2  0     0 8192000 524288 12000000 0 0  100  200 500 1000 15  3 80  2  0

## sar (system activity reporter) for historical steal time
sar -u 1 10
## Linux 5.15.0  09:30:01  %user %nice %system %iowait %steal %idle
##               09:30:02   15.2   0.0     3.1     2.1    0.2  79.4

## If steal is consistently high during your slow periods,
## the problem is the hypervisor, not your application
```

### CPU affinity - pinning processes to specific cores

**CPU affinity** lets you pin a process to specific CPU cores. The scheduler will only run that process on those cores.

Use cases:
* Isolate a latency-sensitive process from noisy neighbours
* Prevent a cache-heavy process from constantly migrating between cores (cache miss cost)
* Pin to NUMA-local cores for memory-intensive workloads

```bash
## Check which CPUs a process is allowed to run on
taskset -p 2847
## Output: pid 2847's current affinity mask: ff
## ff in hex = 11111111 in binary = all 8 cores allowed

## Pin to only CPU cores 0 and 1
taskset -cp 0,1 2847

## Start a new process pinned to cores 2,3,4,5
taskset -c 2-5 ./payment-processor

## For Kubernetes, use CPU Manager with static policy for Guaranteed QoS pods
## Add to kubelet config: cpuManagerPolicy: static
```

## I/O Analysis - Finding Disk Bottlenecks

Disk I/O problems are one of the hardest to diagnose because they manifest as everything else - high CPU iowait, slow application response, high latency - without obvious pointing at the disk.

### iowait vs actual disk saturation - the critical distinction

**iowait** is shown in `top` and `vmstat` as the `wa` percentage. It means: the percentage of time the CPU had nothing else to run and was waiting for I/O to complete. This sounds bad but it is not always bad.

High iowait tells you: there were I/O operations pending AND the CPU was otherwise idle. It does not tell you whether the disk is overloaded. A disk at 5% utilization can show 50% iowait if nothing else is running on the CPU.

Low iowait does NOT mean disk is fine. A disk at 100% utilization with a full request queue will cause process blocking - but if those processes are not CPU-bound between I/O operations, iowait may look low.

```bash
## iostat - the primary disk I/O tool
## Install: apt install sysstat
iostat -x 1 10
## -x = extended stats, 1 = every 1 second, 10 = 10 times

## Key columns in iostat -x:
## Device  r/s    w/s    rkB/s  wkB/s  await  r_await  w_await  util
## sda     100    50     8000   4000   2.5    2.0      3.5      45.0

## r/s, w/s    = reads and writes per second (IOPS)
## rkB/s, wkB/s = throughput in KB/s
## await        = average I/O request time including queue wait (milliseconds)
## util         = percentage of time device was busy (THE KEY METRIC)
##               util > 80% = disk is getting saturated, latency will spike
##               util = 100% = disk is fully saturated

## iotop - see which processes are doing the I/O
## Install: apt install iotop
iotop -o -b -n 5
## -o = only show processes doing I/O
## -b = batch mode (non-interactive for scripting)
## -n 5 = 5 iterations

## iostat for a specific device
iostat -x sda 1 5

## Read I/O stats directly from /proc (no tools needed)
cat /proc/diskstats
## 8  0 sda 12345 678 901234 56789 11111 2222 333444 44444 0 55555 100099

## Fields: major minor device | reads_completed reads_merged sectors_read time_spent_reading |
##         writes_completed writes_merged sectors_written time_spent_writing | ...

## Quick disk queue depth check
cat /sys/block/sda/queue/nr_requests   ## max queue depth
```

```bash
## sar for historical I/O data (from collected data, not real-time)
sar -d 1 10   ## disk I/O every 1 second for 10 seconds
sar -d -f /var/log/sysstat/sa$(date +%d)   ## today's historical data

## fio - benchmark disk performance
## Install: apt install fio

## Test sequential read throughput
fio --name=seq-read --rw=read --bs=1M --size=4G --numjobs=1 \
    --filename=/tmp/testfile --direct=1 --runtime=30 --time_based

## Test random read IOPS (simulates database workload)
fio --name=rand-read --rw=randread --bs=4k --size=4G \
    --numjobs=4 --filename=/tmp/testfile --direct=1 \
    --iodepth=32 --runtime=30 --time_based
## Look for: IOPS and lat (latency) in the output
```

## Network Stack Internals - Below the Application Layer

Network problems that look like application problems - connections timing out, intermittent failures under load, high latency spikes - often live in the OS networking stack, not in your application code.

### The accept queue and connection backlog

When a client connects to your server, the connection goes through two kernel queues before your application ever sees it:

    Client sends SYN
          |
    Kernel receives SYN -> puts connection in SYN queue (incomplete connections)
    Kernel sends SYN-ACK back to client
          |
    Client sends ACK -> connection moves to Accept queue (complete connections)
          |
    Your application calls accept() -> takes connection from Accept queue
          |
    Application handles the connection

The **accept queue** has a maximum depth set by `listen(fd, backlog)`. If your application is slow to call `accept()` (because it is busy processing existing connections), the accept queue fills up. New completed connections are dropped. Clients see connection timeouts or connection refused.

```bash
## Check current accept queue depth (ss command)
ss -lnt
## Output:
## State    Recv-Q  Send-Q  Local Address:Port
## LISTEN   0       128     0.0.0.0:80
## LISTEN   0       128     0.0.0.0:443
## Recv-Q when LISTEN = current number of connections waiting in accept queue
## Send-Q when LISTEN = the backlog limit

## If Recv-Q is consistently close to Send-Q, your accept queue is full
## This means connections are being dropped before your app sees them

## Increase the system-wide maximum backlog
sysctl -w net.core.somaxconn=65535
## Your application also needs to call listen() with a matching backlog value

## Check for connection drops at the accept queue level
netstat -s | grep -i "listen\|overflow\|failed"
## "X connections reset due to unexpected data" = accept queue overflows

## conntrack - the connection tracking table
## Linux tracks every connection for stateful firewalling (iptables)
cat /proc/sys/net/nf_conntrack_max       ## max tracked connections
cat /proc/sys/net/netfilter/nf_conntrack_count   ## current count

## If count approaches max, new connections are dropped with no error message
## Common cause of mysterious connection failures under load
conntrack -L 2>/dev/null | wc -l         ## count current tracked connections

## Increase conntrack table size for high-connection-count services
sysctl -w net.netfilter.nf_conntrack_max=524288

## iptables - inspect current rules
iptables -L -n -v --line-numbers         ## all rules with packet/byte counts
iptables -t nat -L -n -v                 ## NAT rules (what kube-proxy writes)
```

## Process Groups, Sessions, and Why Ctrl+C Works

This section explains something most engineers use every day but rarely think about: why pressing Ctrl+C kills your running command, how `nohup` works, and why background jobs sometimes die when you close SSH.

### Sessions and process groups - the kernel's grouping model

Every process belongs to a **process group**. Every process group belongs to a **session**. Sessions have a **controlling terminal** (your SSH session, your terminal window).

    Session (created when you open a terminal)
    Controlling terminal: /dev/pts/0 (your SSH session)
    |
    +-- Process Group 1 (foreground - currently running)
    |   +-- bash (PID 1000)
    |   +-- python app.py (PID 1001)  <- you ran this
    |
    +-- Process Group 2 (background)
        +-- log-watcher.sh (PID 1002) <- you ran with &

When you press Ctrl+C, the terminal sends SIGINT to the **foreground process group** - all processes in it simultaneously. Not just the one you ran, but all its children too.

When you close your SSH session, the terminal sends SIGHUP to the **session leader** (bash). Bash sends SIGHUP to all its process groups. Background jobs receive SIGHUP and (by default) die.

```bash
## See process groups and sessions
ps -eo pid,ppid,pgid,sid,cmd | head -20
## PGID = process group ID, SID = session ID

## nohup - immune to SIGHUP
nohup ./long-script.sh > output.log 2>&1 &
## nohup makes the process ignore SIGHUP signals
## Even when you close SSH, the script keeps running
## Output goes to nohup.out by default (or your redirect)

## disown - remove a job from bash's job table
./long-script.sh &
jobs          ## shows it as job [1]
disown %1     ## removes it from job table
## Now bash will not send SIGHUP to it when you close the session

## setsid - start a process in a completely new session
## It has no controlling terminal - terminal death cannot affect it
setsid ./daemon-process &
## Used in init scripts and service launchers

## screen and tmux create persistent sessions on the server
## Your SSH disconnects, but the screen/tmux session survives
## Reconnect anytime: screen -r or tmux attach
```

## The USE Method - A Systematic Diagnostic Framework

With all the tools and internals covered above, you now need a mental framework for using them systematically. Ad-hoc debugging - trying random things and hoping - wastes time during incidents. The **USE Method** gives you a structured approach.

For every resource (CPU, memory, disk, network), check three things:

* **Utilisation** - how busy is it (0-100%)? High utilisation means approaching saturation.
* **Saturation** - is there work waiting because the resource is too busy? Queue depth, wait time.
* **Errors** - are there any error events? Hardware errors, dropped packets, failed syscalls.

### Applying USE to each resource

**CPU:**

```bash
## Utilisation: percentage of time CPUs are non-idle
top -bn1 | grep "Cpu(s)"
vmstat 1 5   ## us + sy columns = utilisation

## Saturation: is there a run queue? Are processes waiting for CPU?
vmstat 1 5   ## 'r' column = processes ready to run but waiting for CPU
## r > number of CPU cores = saturation
cat /proc/loadavg   ## first number should be < CPU core count

## Errors: CPU errors are rare but checkable
dmesg | grep -i "mce\|machine check\|cpu error"
## MCE = Machine Check Exception = hardware CPU error
```

**Memory:**

```bash
## Utilisation: percentage of RAM actually used (not page cache)
free -h   ## look at 'available' column, not 'free'

## Saturation: is the system swapping? Swap = RAM is full, using disk
vmstat 1 5   ## si/so columns = swap in/swap out per second
## Any si/so > 0 during normal load = memory pressure

## Errors: OOM kills
dmesg | grep -i "oom\|out of memory\|killed process"
journalctl -k | grep -i "oom"
```

**Disk:**

```bash
## Utilisation: percentage of time device is busy
iostat -x 1 5   ## 'util' column per device
## > 80% consistently = approaching saturation

## Saturation: I/O queue depth and wait time
iostat -x 1 5   ## 'await' column = average I/O wait in milliseconds
## await > 20ms for HDD or > 2ms for SSD = saturation signal
## 'aqu-sz' column = average queue depth (> 1 = I/O is queuing up)

## Errors: disk errors
dmesg | grep -i "i/o error\|ata\|scsi\|disk error\|bad sector"
smartctl -a /dev/sda   ## SMART disk health data
```

**Network:**

```bash
## Utilisation: bytes/sec vs interface capacity
cat /proc/net/dev   ## rx_bytes and tx_bytes per interface
sar -n DEV 1 5      ## bytes/sec per interface

## Saturation: packet drops, queue overflows
netstat -s | grep -i "drop\|overflow\|error"
cat /proc/net/dev   ## rx_drop and tx_drop columns

## Errors: interface errors
ip -s link show eth0   ## RX/TX errors, drops, overruns
cat /proc/net/dev      ## errs column
```

## Flame Graphs and eBPF - Finding the Real Bottleneck

When USE tells you CPU utilisation is high but you do not know WHY - which function, which system call, which code path is eating the CPU - flame graphs answer that question in seconds.

### Reading a flame graph

A **flame graph** is a visualisation of a CPU profiling sample. It shows you:
* The x-axis: total CPU time (wider = more time spent here)
* The y-axis: call stack (bottom = running directly on CPU, top = the function that called it)
* Each box: one function. Click to zoom. Width = how much time the program spent here or in its callees.

The "flame" appearance comes from the irregular top edge - functions that use lots of CPU have wide boxes, creating peaks.

```bash
## perf - the kernel's built-in profiler
## Install: apt install linux-perf

## Profile a running process for 30 seconds
perf record -p 2847 -g -- sleep 30
## -p = target PID
## -g = capture call graphs (needed for flame graph)
## Creates perf.data in current directory

## Generate text report
perf report --stdio | head -50

## Generate flame graph (needs flamegraph.pl scripts)
git clone https://github.com/brendangregg/FlameGraph /tmp/flamegraph
perf script | /tmp/flamegraph/stackcollapse-perf.pl | \
    /tmp/flamegraph/flamegraph.pl > flamegraph.svg
## Open flamegraph.svg in a browser

## Quick CPU profiling without flame graph - just top functions
perf top -p 2847
## Shows live view of hottest functions in the process
```

### bpftrace - eBPF tracing for production

**eBPF (extended Berkeley Packet Filter)** lets you run small safe programs inside the kernel to observe anything - syscalls, function calls, network packets - with near-zero overhead. **bpftrace** is a high-level language for writing eBPF programs.

```bash
## Install bpftrace
apt install -y bpftrace

## Trace all open() syscalls system-wide with filename and PID
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%d %s %s\n", pid, comm, str(args->filename)); }'
## Every file open across the entire system, in real time

## Count syscalls per second for a specific process
bpftrace -e 'tracepoint:raw_syscalls:sys_enter /pid == 2847/ { @[probe] = count(); } interval:s:1 { print(@); clear(@); }'

## Trace disk I/O latency - find slow disk operations
bpftrace -e 'tracepoint:block:block_rq_issue { @start[args->sector] = nsecs; }
tracepoint:block:block_rq_complete /@start[args->sector]/ {
    @us = hist((nsecs - @start[args->sector]) / 1000);
    delete(@start[args->sector]);
}'
## Creates a histogram of I/O latency in microseconds

## Count TCP connections being made by process
bpftrace -e 'tracepoint:syscalls:sys_enter_connect /pid == 2847/ {
    printf("connect() called by %s\n", comm);
    @connects = count();
}'

## Trace OOM killer invocations
bpftrace -e 'kprobe:oom_kill_process { printf("OOM kill: %s PID %d\n", str(args->p->comm), args->p->pid); }'
```

## Hands-on Lab

This lab takes you through five real SRE diagnostic scenarios using kernel-level tools. Run each section in order on a Linux server (Ubuntu 22.04 recommended - an EC2 t3.medium on AWS Free Tier works fine).

### Setup

1. Launch the lab environment and install required tools:

```bash
## Update package list
sudo apt update

## Install all tools needed for this lab
sudo apt install -y \
    sysstat \
    iotop \
    strace \
    bpftrace \
    linux-tools-$(uname -r) \
    stress-ng \
    lsof \
    conntrack \
    net-tools

## Verify strace is working
strace -V
## Output: strace -- version 5.x.x

## Verify bpftrace is working
bpftrace --version
## Output: bpftrace v0.17.0
```

2. Create a test application to observe:

```bash
## Create a simple Python web server that we will observe with strace
cat > /tmp/test-server.py << 'EOF'
import socket
import time
import os

## Simple TCP server - opens a socket and accepts connections
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(('0.0.0.0', 9999))
server.listen(10)
print(f"Server PID: {os.getpid()}, listening on :9999")

while True:
    conn, addr = server.accept()
    data = conn.recv(1024)
    conn.send(b"HTTP/1.1 200 OK\r\nContent-Length: 5\r\n\r\nHello")
    conn.close()
EOF

## Start it in background
python3 /tmp/test-server.py &
SERVER_PID=$!
echo "Server PID: $SERVER_PID"
```

### Lab Section 1 - strace a running process

3. Attach strace to the running server and observe its syscalls:

```bash
## Attach strace to the running process non-invasively
## -p = attach to PID, -e = filter to specific syscalls
## -T = show time spent in each syscall
sudo strace -p $SERVER_PID -e trace=accept,recv,send,close -T 2>&1 &
STRACE_PID=$!

## Now send some test connections to generate syscall activity
for i in {1..5}; do
    curl -s http://localhost:9999/ > /dev/null
done

## You should see in strace output:
## accept(3, {sa_family=AF_INET, ...}, [16]) = 4  <0.000123>
## recv(4, "GET / HTTP/1.1\r\n...", 1024, 0) = 78  <0.000045>
## send(4, "HTTP/1.1 200 OK...", 42, 0) = 42  <0.000021>
## close(4) = 0  <0.000008>

## Each line shows: syscall(args) = return_value  <time_in_seconds>

## Stop strace
kill $STRACE_PID 2>/dev/null

## Count which syscalls the server makes most
sudo strace -p $SERVER_PID -c -e trace=all -- sleep 5 2>&1
## -c = count and summarise, runs for 5 seconds then reports
## Shows: syscall name, count, total time, per-call average
```

4. Read the FD table of the server process directly from /proc:

```bash
## See all file descriptors the server has open
ls -la /proc/$SERVER_PID/fd/
## You should see:
## 0 -> /dev/null or /dev/pts/X (stdin)
## 1 -> /dev/pts/X (stdout)
## 2 -> /dev/pts/X (stderr)
## 3 -> socket:[XXXXXX]  <- the listening socket on port 9999

## While a connection is active, FD 4 appears temporarily (the accepted connection)
## Send a slow request to see it
(echo "GET / HTTP/1.1"; sleep 2; echo "Host: localhost") | nc localhost 9999 &
sleep 0.5   ## wait for connection to be established
ls -la /proc/$SERVER_PID/fd/   ## FD 4 should now be visible as socket

## Read FD count
echo "Open FDs: $(ls /proc/$SERVER_PID/fd | wc -l)"

## Read current ulimit for the process
cat /proc/$SERVER_PID/limits | grep "open files"
```

### Lab Section 2 - Trigger and diagnose an OOM kill

5. Create a memory-eating process and watch the OOM killer choose it:

```bash
## First, create a script that eats memory until killed
cat > /tmp/memory-eater.py << 'EOF'
import time
import sys

data = []
chunk_size = 50 * 1024 * 1024  ## 50MB per allocation
total = 0

print("Allocating memory... (watch dmesg for OOM kill)")
while True:
    data.append(b'x' * chunk_size)
    total += chunk_size
    print(f"Allocated: {total // (1024*1024)}MB", flush=True)
    time.sleep(0.5)
EOF

## Check how much RAM you have available
free -h | grep Mem

## Run the memory eater (it will be OOM killed when RAM runs out)
## Note: if you have lots of RAM, this may take a while
## For a quick test on a 2GB VM:
python3 /tmp/memory-eater.py &
EATER_PID=$!

## In a separate watch, monitor its OOM score going up as it grows
watch -n 1 "cat /proc/$EATER_PID/oom_score 2>/dev/null || echo 'Process gone'"

## When OOM kill happens, check dmesg immediately
dmesg | tail -20 | grep -E "oom|killed|memory"
## You should see something like:
## Out of memory: Kill process 5123 (python3) score 892 or sacrifice child
## Killed process 5123 (python3) total-vm:1843200kB, anon-rss:1638400kB

## Read the OOM log from journalctl
journalctl -k --since "2 minutes ago" | grep -i "oom\|killed"
```

6. Write a script that parses /proc directly to report memory and CPU:

```bash
## Create a /proc-based process monitor (no ps or top needed)
cat > /tmp/proc-monitor.sh << 'EOF'
#!/bin/bash
## Monitor top 10 memory-consuming processes using /proc directly
## No ps, top, or any external tools

printf "%-8s %-20s %-10s %-10s\n" "PID" "NAME" "RSS_MB" "STATE"
printf "%-8s %-20s %-10s %-10s\n" "---" "----" "------" "-----"

## Loop through every PID directory in /proc
for pid_dir in /proc/[0-9]*/; do
    pid=$(basename $pid_dir)

    ## Read process name from /proc/<pid>/comm (cleaner than status)
    name=$(cat "$pid_dir/comm" 2>/dev/null) || continue

    ## Read RSS from /proc/<pid>/status
    ## VmRSS line contains: "VmRSS:   12345 kB"
    rss_kb=$(grep "VmRSS:" "$pid_dir/status" 2>/dev/null | awk '{print $2}') || continue
    rss_mb=$(( ${rss_kb:-0} / 1024 ))

    ## Read state from /proc/<pid>/status
    state=$(grep "^State:" "$pid_dir/status" 2>/dev/null | awk '{print $2}') || continue

    echo "$pid $name $rss_mb $state"

done | sort -k3 -rn | head -10 | \
    awk '{printf "%-8s %-20s %-10s %-10s\n", $1, $2, $3, $4}'
EOF

chmod +x /tmp/proc-monitor.sh
bash /tmp/proc-monitor.sh
```

### Lab Section 3 - Capture I/O trace with bpftrace

7. Trace disk I/O operations in real time:

```bash
## Start a write workload in the background to generate I/O
dd if=/dev/zero of=/tmp/testfile bs=4k count=10000 oflag=direct &
DD_PID=$!

## Trace block I/O requests using bpftrace
## This shows every disk read/write with size and PID
sudo bpftrace -e '
tracepoint:block:block_rq_issue {
    printf("PID:%d COMM:%s OP:%s SIZE:%d sectors\n",
        pid, comm,
        args->rwbs,
        args->nr_sector);
}' &
BTRACE_PID=$!

## Let it run for 5 seconds
sleep 5

## Stop bpftrace
kill $BTRACE_PID 2>/dev/null
kill $DD_PID 2>/dev/null

## More useful: histogram of I/O sizes
sudo bpftrace -e '
tracepoint:block:block_rq_issue {
    @io_size_kb = hist(args->nr_sector / 2);
}
END { print(@io_size_kb); }' -- sleep 10 &

## Generate some mixed I/O
dd if=/dev/urandom of=/tmp/randtest bs=512 count=1000 oflag=direct 2>/dev/null &
dd if=/dev/urandom of=/tmp/bigtest bs=1M count=10 oflag=direct 2>/dev/null &
wait

## The histogram output shows distribution of I/O sizes:
## @io_size_kb:
## [0, 1)   500 |@@@@
## [2, 4)   100 |@
## [256, 512)  10 |
```

### Lab Section 4 - Diagnose CPU steal time

8. Simulate and detect CPU steal time (cloud instance):

```bash
## On a real cloud instance, steal time appears when the hypervisor is busy
## We can simulate its effects and learn to read the metrics

## Check baseline steal time
vmstat 1 5 | awk 'NR>2 {print "steal:", $NF, "%"}'

## Use stress-ng to create CPU pressure (simulates noisy neighbour effect)
## This loads all CPUs - on a shared host, this increases steal time for others
sudo stress-ng --cpu $(nproc) --timeout 30s &
STRESS_PID=$!

## Monitor steal time while stress is running
for i in {1..10}; do
    vmstat 1 1 | tail -1 | awk '{
        printf "us:%s%% sy:%s%% id:%s%% wa:%s%% st:%s%%\n",
        $13, $14, $15, $16, $17
    }'
    sleep 2
done

## Also check with sar
sar -u 1 10 | grep -v "^$\|^Linux\|Average\|^CPU" | \
    awk '{printf "user:%.1f%% sys:%.1f%% steal:%.2f%%\n", $3, $5, $8}'

## Stop stress
kill $STRESS_PID 2>/dev/null

## If steal% is consistently > 1% during your incidents on cloud,
## and your application latency correlates with those spikes,
## the fix is: move to dedicated instances, or reserved capacity
```

### Lab Section 5 - Full USE method diagnosis

9. Run a combined USE method check script:

```bash
cat > /tmp/use-method.sh << 'EOF'
#!/bin/bash
echo "============================================"
echo " USE Method System Health Check"
echo " $(hostname) | $(date)"
echo "============================================"
echo ""

## CPU
echo "--- CPU ---"
CPU_UTIL=$(vmstat 1 3 | tail -1 | awk '{print 100-$15}')
CPU_RUN=$(vmstat 1 1 | tail -1 | awk '{print $1}')
CPU_STEAL=$(vmstat 1 1 | tail -1 | awk '{print $17}')
NCPU=$(nproc)
echo "Utilisation: ${CPU_UTIL}%"
echo "Saturation (run queue): ${CPU_RUN} (cores: $NCPU)"
echo "Steal time: ${CPU_STEAL}%"
dmesg --since "1 hour ago" 2>/dev/null | grep -c "mce\|machine check" | \
    xargs -I{} echo "CPU errors (MCE, 1hr): {}"
echo ""

## Memory
echo "--- Memory ---"
MEM_TOTAL=$(grep MemTotal /proc/meminfo | awk '{print $2}')
MEM_AVAIL=$(grep MemAvailable /proc/meminfo | awk '{print $2}')
MEM_UTIL=$(( (MEM_TOTAL - MEM_AVAIL) * 100 / MEM_TOTAL ))
SWAP_IN=$(vmstat 1 1 | tail -1 | awk '{print $7}')
SWAP_OUT=$(vmstat 1 1 | tail -1 | awk '{print $8}')
OOM_COUNT=$(dmesg --since "1 hour ago" 2>/dev/null | grep -c "Killed process" || echo 0)
echo "Utilisation: ${MEM_UTIL}%"
echo "Available: $(( MEM_AVAIL / 1024 ))MB"
echo "Saturation (swap/s in:out): ${SWAP_IN}:${SWAP_OUT}"
echo "Errors (OOM kills, 1hr): ${OOM_COUNT}"
echo ""

## Disk
echo "--- Disk ---"
iostat -x 1 2 2>/dev/null | tail -n +7 | awk '
NF>0 && $1!="Device" {
    printf "Device: %s  Util: %s%%  await: %sms  IOPS r/w: %s/%s\n",
    $1, $NF, $(NF-1), $4, $5
}' | head -5
dmesg --since "1 hour ago" 2>/dev/null | grep -c "I/O error\|ata.*error" | \
    xargs -I{} echo "Disk errors (1hr): {}"
echo ""

## Network
echo "--- Network ---"
cat /proc/net/dev | awk 'NR>2 && $1!~/^lo/ {
    gsub(":", "", $1)
    printf "Interface: %s  RX_drop: %s  TX_drop: %s\n", $1, $5, $13
}'
netstat -s 2>/dev/null | grep -E "failed|dropped|error" | head -5
echo ""

echo "============================================"
EOF

chmod +x /tmp/use-method.sh
bash /tmp/use-method.sh
```

10. Clean up the lab:

```bash
## Stop the test server
kill $SERVER_PID 2>/dev/null

## Remove test files
rm -f /tmp/test-server.py /tmp/memory-eater.py /tmp/proc-monitor.sh
rm -f /tmp/testfile /tmp/randtest /tmp/bigtest /tmp/use-method.sh
rm -f /tmp/flamegraph 2>/dev/null

echo "Lab complete. All test processes and files cleaned up."
```

## Quick Reference

### Essential /proc paths

| Path | What it contains | When to use it |
| :--- | :--- | :--- |
| `/proc/<pid>/status` | Process state, memory, threads | First stop for process investigation |
| `/proc/<pid>/fd/` | All open file descriptors | FD leak diagnosis, lsof alternative |
| `/proc/<pid>/limits` | ulimits for this process | "Too many open files" investigation |
| `/proc/<pid>/oom_score` | OOM kill priority | Protect or expose processes |
| `/proc/<pid>/cgroup` | Which cgroup this process is in | Kubernetes container diagnosis |
| `/proc/<pid>/maps` | Virtual memory layout | Memory debugging, shared lib check |
| `/proc/meminfo` | System memory breakdown | True memory availability |
| `/proc/loadavg` | Load average + runnable procs | CPU saturation quick check |
| `/proc/diskstats` | Disk I/O counters | iostat alternative |
| `/proc/net/tcp` | TCP connection table | netstat alternative |
| `/proc/sys/fs/file-nr` | Open files kernel-wide | FD exhaustion check |
| `/sys/fs/cgroup/` | cgroup resource limits and usage | Container limit diagnosis |

### Key one-liners for incidents

| Task | Command |
| :--- | :--- |
| Find FD leaks | `lsof 2>/dev/null \| awk '{print $2}' \| sort \| uniq -c \| sort -rn \| head` |
| Count zombie processes | `ps aux \| awk '$8 == "Z"' \| wc -l` |
| Check OOM kills (last hour) | `journalctl -k --since "1 hour ago" \| grep -i "killed process"` |
| Real memory available | `awk '/MemAvailable/{print $2/1024 " MB"}' /proc/meminfo` |
| Process FD count | `ls /proc/<PID>/fd \| wc -l` |
| CPU steal time | `vmstat 1 5 \| awk 'NR>2{print "steal:", $17}'` |
| Accept queue depth | `ss -lnt \| awk 'NR>1{print $2, $3, $4}'` |
| Disk saturation | `iostat -x 1 3 \| awk '/^sd\|^nvme/{print $1, "util:", $NF"%"}'` |
| cgroup memory limit | `cat /sys/fs/cgroup/memory/.../memory.limit_in_bytes` |
| Process namespace IDs | `ls -la /proc/<PID>/ns/` |

### bpftrace one-liners

| Task | bpftrace command |
| :--- | :--- |
| Trace file opens | `bpftrace -e 'tracepoint:syscalls:sys_enter_openat{printf("%d %s\n",pid,str(args->filename))}'` |
| Count syscalls by type | `bpftrace -e 'tracepoint:raw_syscalls:sys_enter{@[probe]=count()}'` |
| I/O latency histogram | `bpftrace -e 'tracepoint:block:block_rq_issue{@s[args->sector]=nsecs} tracepoint:block:block_rq_complete{@us=hist((nsecs-@s[args->sector])/1000);delete(@s[args->sector])}'` |
| OOM kill trace | `bpftrace -e 'kprobe:oom_kill_process{printf("OOM kill: %s\n",str(args->p->comm))}'` |

## Quick Reference and Common Mistakes

Treating high iowait as a disk problem is one of the most expensive diagnostic mistakes in SRE work. iowait means the CPU was idle while waiting for I/O - it does not tell you whether the disk is overloaded or under-utilised. A disk doing 2 I/O operations per second can show 90% iowait if nothing else is running. Always check `iostat -x` for the `util` column - that is the actual disk utilisation. If util is low but iowait is high, the disk is fine and your problem is elsewhere. Only util above 80% sustained means disk saturation.

Ignoring ulimits until 3 AM is the most avoidable class of production incident. Every web service should have `LimitNOFILE=65536` (or higher) set in its systemd unit file. The default of 1024 is from 1990s Unix systems and is catastrophically low for any service handling more than a few hundred concurrent connections. Check your production services right now: `cat /proc/$(pgrep your-service)/limits | grep "open files"`. If the soft limit is 1024, fix it before it fails.

Killing zombie processes with `kill -9` wastes time during incidents. Zombie processes cannot be killed - they are already dead. The only fix is to kill or fix the parent process so it calls `wait()`. During an incident, if you have hundreds of zombies, killing the parent process (or restarting it) clears all its zombies immediately. If the parent is PID 1 or a critical service you cannot kill, the zombies stay until the parent is restarted or calls `wait()`.

Confusing host OOM with cgroup OOM leads to wrong diagnosis and wrong fixes. When Kubernetes marks a pod as OOMKilled, the fix is to increase the pod's memory limit in the deployment YAML - not to add RAM to the node or tune the host's vm.swappiness. Check `dmesg | grep "Killed process"` - if the cgroup path appears in the log, it is a cgroup OOM. If you see the host running low on actual memory, check `free -h` for the available column. These are different problems with different solutions.

Misreading `free -h` output causes panic-driven bad decisions. The `free` column is not available memory - the kernel deliberately fills all available RAM with page cache. The `available` column is the real number: how much memory could be allocated to new processes right now, including page cache that can be evicted. Set monitoring alerts on `MemAvailable / MemTotal < 10%`, not on `MemFree`. Many teams have restarted perfectly healthy services because `free` showed 100MB free on a 32GB server.

Not accounting for CPU steal time when diagnosing latency spikes on cloud VMs leads to blaming the application for a hypervisor problem. If your p99 latency spikes correlate with periods of 2%+ steal time, the application is not the bottleneck - the hypervisor is not giving you the CPU time you paid for. The fix is moving to dedicated instances, reserved capacity, or a different instance type. No amount of application optimisation will fix a steal time problem. Add `st` (steal) as a metric in your dashboards alongside CPU utilisation for any cloud-based workload.

Skipping `strace` because it seems advanced means spending hours on a problem that 30 seconds of strace would solve. Strace is safe to attach to running production processes with `-p`. It adds some overhead (typically 10-30% slowdown) while attached, so do not leave it running indefinitely. But for a service that is behaving incorrectly - returning errors, hanging, failing to connect - `strace -p <PID> -e trace=network,file` for 10 seconds often shows exactly which syscall is failing and with what error code, faster than any log parsing.

