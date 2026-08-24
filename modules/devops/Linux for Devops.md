---
title: "Linux for Devops"
slug: "linux-fundamentals-devops"
tags: "linux, fundamentals, bash"
description: "Learn Linux for DevOps from scratch - file system, permissions, processes, bash scripting, and production server management."
primaryKeyword: "linux for devops"
---

## What is an Operating System

Every computer is just raw hardware — a CPU that does calculations, RAM that holds data temporarily, a disk that stores things permanently, and a network card that sends and receives data. That hardware alone does absolutely nothing useful. It needs software to coordinate it all.

The **Operating System** is that software. It sits between you and the hardware, acting as the translator. When you type a command, the OS figures out which piece of hardware needs to do what, tells it to do it, and gives you the result back. Without an OS, you could not run a single application — not even a calculator.

Think of it like a large hospital. The equipment (hardware) — MRI machines, beds, operating rooms — is all there. But without doctors, nurses, and administrators (the OS) coordinating everything, none of it gets used effectively. The OS is the entire coordination layer.

Windows, macOS, and Linux are all operating systems. They all solve the same fundamental problem — making hardware usable — but they make very different design choices about security, performance, cost, and control.

### What an OS actually does

The OS has six core responsibilities. Understanding these helps you understand why Linux behaves the way it does — especially when something goes wrong.

    You type a command or click something
              ↓
        Operating System   (coordination layer)
              ↓
     +--------+---------+--------+---------+
     |        |         |        |         |
    CPU      RAM      Disk   Network    Devices
    (run)   (store)  (save) (connect) (keyboard/mouse)

* **Process Management** — every running program is a "process." The OS decides which process gets CPU time, for how long, and in what order. On a server running 200 processes simultaneously, the OS is constantly juggling — giving each one a few milliseconds of CPU time in rotation, so fast it feels like everything runs at once.

* **Memory Management** — each process needs RAM to work. The OS gives each process its own isolated memory space and strictly prevents one process from reading or writing another's memory. This is why one crashed app does not bring down other apps — they live in separate memory bubbles.

* **File System** — organises how data is stored and retrieved from disk. Without a file system, a disk is just billions of raw bytes with no structure. The OS (through the file system) gives you folders, filenames, permissions, and the ability to find your data again.

* **Device Management** — your keyboard, mouse, network card, and GPU all speak different hardware languages. The OS talks to each through **device drivers** — small translator programs. You plug in a USB device and the OS loads the right driver automatically.

* **Security** — controls who can access what through users, groups, and permissions. On a Linux server, the user who owns the web server process can read web files but cannot read system configuration. This isolation limits damage if anything is compromised.

* **Networking** — manages the network stack (TCP/IP), handles socket connections, and controls which processes can listen on which ports.

### Types of Operating Systems

| Type | Examples | Where You See It |
|---|---|---|
| Desktop OS | Windows 11, macOS | Personal computers, laptops |
| Server OS | Linux (Ubuntu, CentOS, RHEL) | Web servers, cloud, DevOps |
| Mobile OS | Android, iOS | Phones, tablets |
| Embedded OS | RTOS, VxWorks | Routers, cars, IoT devices |
| Real-Time OS | FreeRTOS, QNX | Systems needing microsecond precision |

In DevOps, you live in **Server OS territory**. Almost every server on the planet runs Linux, and almost every tool in the DevOps ecosystem — Docker, Kubernetes, Terraform, Ansible — was built to run on Linux first.

---

## What is Linux

**Linux** is a free, open-source operating system kernel created by **Linus Torvalds in 1991**. He was a Finnish university student frustrated that good operating systems were expensive. So he built one from scratch and gave it away.

Today Linux powers everything:

* 96% of the world's web servers
* Every Android phone (Android is built on the Linux kernel)
* Every Docker container
* Every Kubernetes node
* AWS, GCP, and Azure servers by default
* The International Space Station
* Tesla cars
* Most supercomputers on earth

When you become a DevOps engineer, you will spend most of your working day inside a Linux terminal. There is no path around it.

### Unix vs Linux — the lineage

**Unix** was created at Bell Labs (AT&T) in the 1970s. It was revolutionary — stable, multi-user, powerful. But it was proprietary and expensive. Companies had to pay large licensing fees.

**Linux** arrived in 1991 as a free, from-scratch reimplementation of the same ideas. It follows Unix philosophy but contains none of the original Unix code. This is why Linux is called "Unix-like."

**macOS** is also Unix-based (its core is called Darwin). This is why terminal commands on Mac and Linux are nearly identical — they share Unix DNA.

The Unix/Linux philosophy you will feel everywhere:

* **Everything is a file** — your disk, your keyboard, your network card — Linux treats them all as files in `/dev/`
* **Small tools that do one thing well** — `ls` just lists files, `grep` just searches text, combine them to do powerful things
* **The terminal is king** — everything can be done without any graphical interface

### Linux vs Windows — why servers use Linux

| Feature | Linux | Windows Server |
|---|---|---|
| Cost | Free | Expensive license |
| Source code | Public, auditable | Closed |
| Server uptime | Years without reboot | Regular reboots |
| CLI power | Extremely powerful | Limited (PowerShell helps) |
| Security model | Strong user separation | Less granular |
| Package management | apt / yum / pacman | No native standard |
| DevOps tooling | Native | Mostly ported |

For a company running 1000 servers, the licensing difference alone saves millions per year.

### Where Linux fits in the DevOps stack

    Your laptop terminal     (you type commands here)
              ↓
        SSH connection       (encrypted tunnel to a remote server)
              ↓
    Linux Server on AWS / GCP / Azure   (your app lives here)
              ↓
        Docker containers    (mini Linux environments inside your server)
              ↓
        Kubernetes nodes     (Linux VMs managing your containers)
              ↓
        CI/CD runners        (Linux machines running your automated pipelines)

Every single layer is Linux. Learning Linux does not unlock one tool. It unlocks the entire stack.

---

## The Linux Kernel

When people say "Linux," they technically mean the **kernel** — the single most important piece of software in the entire system. Everything else (the shell, the package manager, the desktop environment) is built on top of it.

The kernel is the very first thing that loads when Linux boots, and it stays running in memory the entire time the system is on. It never stops. You never interact with it directly — it works silently underneath every single thing you do. When you run `ls`, your shell asks the kernel to read directory entries. When nginx serves a web request, it asks the kernel to open a network socket. Every action goes through the kernel.

    Your shell and applications
              ↓
      System Calls (the kernel's door)
              ↓
           KERNEL        <-- always running, never visible directly
              ↓
    +---------+---------+---------+---------+
    |         |         |         |         |
   CPU       RAM      Disk    Network   Devices

### What the kernel does

* **Process Management** — creates a new process when you run a command, schedules which process runs on which CPU core and for how long, and cleans up when a process exits. On a busy server this scheduling happens thousands of times per second.

* **Memory Management** — when an app needs RAM, it asks the kernel. The kernel allocates it, tracks which process owns which memory pages, and swaps memory to disk if RAM runs out. Critically, it enforces isolation — process A cannot read process B's memory, even if they run as the same user.

* **Device Drivers** — hardware speaks binary protocols that nothing else understands. Drivers are translation layers the kernel uses to talk to specific hardware. A network driver knows how to send packets to a network card. A disk driver knows how to read sectors from an SSD. The kernel loads the right driver automatically.

* **File System** — the kernel handles all file operations. When you `cat` a file, the kernel reads the raw blocks from disk and gives you the bytes. When you `echo "hello" > file.txt`, the kernel writes the bytes to disk. The kernel supports dozens of file system formats — ext4, XFS, NTFS, FAT32 — switching between them transparently.

* **System Calls** — applications do not talk to hardware directly. They make **system calls** — requests to the kernel for services. `open()` asks the kernel to open a file. `write()` asks it to write data. `fork()` asks it to create a new process. This is why a program compiled on Linux works on any Linux system — the system call interface is stable and consistent.

* **Networking** — the kernel contains a full TCP/IP networking stack. It manages network interfaces, handles incoming and outgoing packets, and exposes sockets that applications use to send and receive data over the network.

### Kernel types — for interviews

| Type | How it works | Used in | Speed |
|---|---|---|---|
| Monolithic | All services in one kernel space — fast but if one part crashes, everything does | Linux, Unix | Very fast |
| Microkernel | Only absolute bare essentials in kernel, everything else in user space — safer but slower | Minix, QNX | Slower |
| Hybrid | Combines both — some services in kernel, some outside | Windows NT, macOS XNU | Balanced |

Linux uses a **Monolithic kernel** — the scheduler, memory manager, device drivers, and file system are all compiled into one piece of code running in one protected memory space. This eliminates the overhead of constantly switching between kernel space and user space, which is why Linux servers can handle enormous workloads efficiently.

> 💡 **Tip:** You can check which kernel version your server is running with `uname -r`. Kernel version matters when troubleshooting — some features and driver support only exist in newer kernels.

---

## Linux Distributions

The Linux **kernel** alone is not a usable operating system. The kernel manages hardware beautifully, but it cannot do much for you by itself — you need a shell to type commands, a package manager to install software, system libraries that programs depend on, and a set of default tools. A **Linux distribution (distro)** bundles all of this together into a complete, installable operating system.

Think of the kernel as a powerful car engine sitting on the factory floor. A distribution is the finished car built around that engine — different manufacturers (Canonical, Red Hat, the Debian community) design different cars with different dashboards and features, but every single one uses that same Linux engine underneath. This is why a bash command you learn on Ubuntu works identically on CentOS, Alpine, and Amazon Linux — the kernel and core tools are shared.

    Linux Kernel (the engine — same for all)
              |
    +---------+---------+---------+---------+
    |         |         |         |         |
  Ubuntu    Debian    CentOS   Alpine   Amazon Linux
 (Canonical)(comm.)  (Red Hat)(Alpine)  (AWS)
  apt pkg    apt pkg  yum pkg  apk pkg  yum pkg
  Desktop    Server   Enterprise Containers  Cloud

### Major distributions you will encounter in DevOps

| Distro | Package Manager | Release Model | Best Used For |
|---|---|---|---|
| **Ubuntu 22.04 LTS** | `apt` | LTS every 2 years, supported 5 years | Learning, cloud servers, most beginner-friendly |
| **Debian** | `apt` | Stable releases, extremely conservative | Rock-solid production servers, Docker base images |
| **CentOS / Rocky Linux** | `yum` / `dnf` | RHEL-compatible | Enterprise environments, legacy production systems |
| **Red Hat Enterprise Linux (RHEL)** | `dnf` | Paid subscription | Corporate enterprises with support contracts |
| **Alpine Linux** | `apk` | Rolling | Docker containers — only 5MB, incredibly small |
| **Amazon Linux 2023** | `dnf` | AWS-maintained | Default on AWS EC2, highly optimised for AWS |
| **Fedora** | `dnf` | 6-month releases | Developers wanting cutting-edge packages |

### What LTS means and why it matters

**LTS** stands for Long-Term Support. Ubuntu 22.04 LTS is supported with security patches until 2027. For a production server, this means you can install it and receive security updates for years without having to upgrade the entire OS. Non-LTS releases only get support for 9 months — too short for production systems that need to stay stable.

### Why Alpine is everywhere in containers

Alpine Linux is built for one purpose: being as small as possible. A full Alpine installation is about 5MB. Compare that to Ubuntu at ~200MB. In Docker, where you might run thousands of container instances, that size difference compounds massively. It also means a smaller attack surface — fewer packages installed means fewer potential vulnerabilities.

> 💡 **Tip:** Start with Ubuntu 22.04 LTS for learning and cloud servers. It has the largest community, the most Stack Overflow answers, and is used widely across AWS, GCP, and Azure. Everything you learn on Ubuntu transfers directly to other distros — commands are 95% identical.

---

## Virtualization - Computers Inside Computers

**Virtualization** lets one physical machine pretend to be many separate computers. Each "pretend computer" is called a **Virtual Machine (VM)**. They share the physical hardware but are completely isolated from each other.

This is how AWS, GCP, and Azure work. When you launch an EC2 instance, you are getting a VM running on a massive physical server in a data center.

    Physical Hardware (CPU, RAM, Disk, Network)
                      |
             Hypervisor software
                      |
         +------------+------------+
         |            |            |
       VM 1          VM 2         VM 3
    Ubuntu 22.04   CentOS 8    Windows
    Web Server     Database    Test Env

Each VM has its own virtual CPU, virtual RAM, virtual disk, and its own OS. They are completely isolated — if VM 2 crashes, VM 1 and VM 3 keep running perfectly.

### Type 1 vs Type 2 hypervisors

**Type 1 — Bare Metal** — runs directly on the physical hardware. No host OS needed. This is what data centers and cloud providers use. Maximum efficiency.

    Applications (inside VM)
          ↓
    Guest OS (Ubuntu, etc.)
          ↓
    Type-1 Hypervisor   <-- runs directly on hardware
          ↓
    Physical Hardware

Examples: VMware ESXi, Microsoft Hyper-V, KVM (built into Linux)

**Type 2 — Hosted** — runs as an application on top of an existing OS. Easier to set up. Used for local development and learning.

    Applications (inside VM)
          ↓
    Guest OS (Ubuntu, etc.)
          ↓
    Type-2 Hypervisor   <-- runs as a program
          ↓
    Host OS (your Windows or Mac)
          ↓
    Physical Hardware

Examples: VirtualBox, VMware Workstation, Parallels Desktop

For learning Linux: **VirtualBox** is free, works on Windows and Mac, and is perfect for practice.

---

## Setting Up Your Linux Environment

Before practising anything, you need a Linux machine to work on. There are three good ways depending on your situation.

### Option 1 — VirtualBox (best for complete beginners)

VirtualBox lets you run a full Linux computer inside your existing Windows or Mac computer. You can break things, experiment freely, and just reset if something goes wrong — without touching your real machine.

```bash
// After installing VirtualBox and downloading Ubuntu ISO:
// 1. Open VirtualBox → New
// 2. Name: Ubuntu | Type: Linux | Version: Ubuntu (64-bit)
// 3. RAM: 2048 MB minimum (4096 MB recommended)
// 4. Create Virtual Hard Disk → 20 GB minimum
// 5. Start the VM → select your Ubuntu ISO → follow the installer
```

Download: `https://www.virtualbox.org` and `https://ubuntu.com/download/server`

### Option 2 — WSL2 (Windows users, quickest setup)

WSL2 (Windows Subsystem for Linux) runs Ubuntu directly inside Windows — no VM needed.

```powershell
// Open PowerShell as Administrator:
wsl --install

// Restart your PC, then open "Ubuntu" from the Start Menu
// Create a username and password when prompted
// You now have a full Linux terminal inside Windows
```

### Option 3 — Cloud VM (most realistic for DevOps)

This is how real DevOps engineers work. AWS gives you a free t2.micro server for 12 months on their Free Tier.

```bash
// 1. Create free AWS account at aws.amazon.com
// 2. Go to EC2 → Launch Instance
// 3. Choose Ubuntu 22.04 LTS
// 4. Select t2.micro (Free Tier eligible)
// 5. Create a key pair → download the .pem file
// 6. Launch → get the public IP address
// 7. Connect from your terminal:
ssh -i my-key.pem ubuntu@<YOUR-EC2-IP>
```

> ⚠️ **Security:** Always do `chmod 400 my-key.pem` before SSH. AWS will reject the key if permissions are too open.

### Reading the terminal prompt

When you open a Linux terminal you see something like this:

    daksh@webserver-prod:~/projects$
      |        |            |       |
      |        |            |       +-- $ = regular user  (# = root/admin)
      |        |            +---------- ~ = current directory (~ means home)
      |        +----------------------- hostname (which server you are on)
      +-------------------------------- your username

Reading the prompt tells you instantly: who you are, which server you are on, and where in the filesystem you are. This matters when you have SSH sessions open to multiple servers at once.

---

## The Linux Filesystem

On Windows, files live under drive letters: `C:\`, `D:\`. Linux works completely differently. There is **one single unified tree** starting at `/` (called the root directory). Everything — your files, mounted drives, hardware devices, running process info — appears somewhere inside this one tree.

    / (root — the very top of everything)
    |
    +-- etc/         All configuration files (nginx, SSH, users)
    |
    +-- home/        Personal folders for each user
    |   +-- daksh/   Your home folder
    |   +-- john/    Another user's folder
    |
    +-- var/         Variable data that changes constantly
    |   +-- log/     ALL log files live here
    |   +-- www/     Web server files often live here
    |
    +-- tmp/         Temporary files — cleared on reboot
    |
    +-- usr/
    |   +-- bin/     Most installed commands (python3, git, node)
    |
    +-- opt/         Optional third-party software
    |
    +-- proc/        Virtual filesystem — shows running process info
    |                /proc/cpuinfo = your CPU, /proc/meminfo = RAM
    |
    +-- dev/         Device files — disks, terminals, random number generator
    |                /dev/sda = your first hard disk
    |
    +-- bin/         Essential basic commands (ls, cp, mv, cat)
    |
    +-- root/        Home folder for the root (admin) user

### The six directories you will visit every single day

| Directory | What lives there | Real example |
|---|---|---|
| `/etc/` | All config files | `/etc/nginx/nginx.conf` |
| `/var/log/` | All log files | `/var/log/nginx/error.log` |
| `/home/yourname/` | Your personal files | `/home/daksh/projects/` |
| `/opt/` | Manually installed apps | `/opt/myapp/` |
| `/tmp/` | Temporary scratch space | `/tmp/build-cache/` |
| `/usr/bin/` | Installed commands | `/usr/bin/python3` |

This layout is the same on every Linux server, every cloud provider, every Docker container. Learn it once, use it everywhere.

### Absolute vs relative paths

A **path** is the address of a file or folder. Two types exist:

**Absolute path** — starts with `/`, works from anywhere:

```bash
/home/daksh/projects/myapp/config.txt
/etc/nginx/nginx.conf
/var/log/syslog
```

**Relative path** — relative to where you currently are:

```bash
projects/myapp/config.txt    # only works if you are already in /home/daksh/
../john/file.txt             # go up one level, then into john's folder
./script.sh                  # in the current directory
```

> 💡 **Tip:** The `~` shortcut always means your home directory. So `~/projects` is the same as `/home/daksh/projects`. You will use `~` constantly.

---

## Essential Navigation Commands

These are the commands you will type hundreds of times every week. They need to become automatic.

### pwd, ls, cd — the three you use constantly

```bash
pwd                    # Print Working Directory — "where am I right now?"
// Output: /home/daksh
```

```bash
ls                     # List files and directories
ls -l                  # Long format — shows permissions, owner, size, date
ls -la                 # Long format + hidden files (files starting with .)
ls -lh                 # Human readable sizes (shows KB, MB instead of bytes)
ls /etc                # List a specific folder without going there first
ls -lah /var/log       # Combine flags — show all files with readable sizes
```

```bash
cd /etc                # Go to /etc (absolute path)
cd projects            # Go into projects/ from current location (relative)
cd ..                  # Go UP one level
cd ~                   # Go to your home directory — works from anywhere
cd -                   # Go back to the PREVIOUS directory (incredibly useful)
cd /var/log/nginx      # Jump straight to a deeply nested folder
```

### Getting help on any command

```bash
man ls                 # Full manual page (Space = next page, q = quit)
ls --help              # Quick summary of all options
whatis ls              # One-sentence description of what ls does
apropos "copy file"    # Search man pages by keyword — useful when you forget a command name
```

---

## File and Directory Management

This is where you spend a significant portion of your time on any Linux server. Creating project structures, copying config files, moving logs, deleting old builds, reading output files — all of it is file management. These commands need to feel as natural as breathing.

### Creating files and folders

`touch` creates an empty file. The name comes from an old Unix concept — it "touches" the file, which also updates its timestamp if it already exists. In practice, you use it to quickly create placeholder files.

```bash
touch notes.txt                         # Create an empty file
touch file1.txt file2.txt file3.txt     # Create multiple files at once
touch /var/log/myapp/app.log            # Create a file at a specific path
```

`mkdir` creates directories. The most important flag is `-p` which means "parents" — it creates the entire chain of directories in one shot, and does not error if they already exist.

```bash
mkdir projects                          # Create a single folder
mkdir -p projects/devops/docker/notes   # Create entire nested structure in one command
mkdir -p /opt/myapp/{logs,config,data}  # Create multiple subdirs at once with brace expansion
```

### Copying, moving, renaming

`cp` copies files. Without `-r` it only works on single files — you must add `-r` (recursive) to copy an entire directory and all its contents.

```bash
cp file.txt backup.txt                  # Copy file to a new name in the same folder
cp file.txt /tmp/                       # Copy file into a different folder (keep same name)
cp -r projects/ projects-backup/        # Copy entire folder and all contents inside
cp -r /etc/nginx/ /backup/nginx-conf/   # Backup nginx config before changing it
```

`mv` moves OR renames — it is the same command for both operations. If source and destination are in the same directory, it renames. If the destination is a different directory, it moves.

```bash
mv file.txt /tmp/file.txt               # Move to a completely different location
mv oldname.txt newname.txt              # Rename — same folder, different name
mv projects/ /opt/projects/             # Move an entire folder to /opt/
mv *.log /var/log/myapp/                # Move all .log files into the log directory
```

> 🔴 **Common mistake:** `cp` keeps the original. `mv` removes it. A lot of people accidentally move something when they meant to copy it. If you are not sure, always use `cp` first, verify the result, then delete the original.

### Deleting files — the most dangerous commands

`rm` deletes files and directories permanently. There is no Trash, no recycle bin, no undo command, and no recovery prompt. When `rm` finishes, the data is gone.

```bash
rm file.txt                             # Delete a single file — asks nothing, just deletes
rm file1.txt file2.txt file3.txt        # Delete multiple files at once
rm -r projects/                         # Delete folder and everything inside it recursively
rm -rf projects/                        # Force delete — no prompts, no errors for missing files
rm -rf /tmp/old-build-*                 # Delete multiple folders matching a pattern
```

> ⚠️ **Security:** `rm -rf` is the most dangerous command a beginner will regularly use. There is a famous story of a developer running `rm -rf /` on a production server, wiping the entire OS. Modern systems protect against that exact command, but `rm -rf /var/www/html/` or `rm -rf ~/projects/` have no such protection. Always double-check what you are deleting. When in doubt, do `ls` first to see what matches before running `rm`.

### Reading file contents

Different tools exist for different situations. Knowing which to use saves time and avoids scrolling nightmares.

`cat` dumps the entire file to the screen immediately. Good for short files. Terrible for large files — it will flood your terminal with thousands of lines faster than you can stop it.

```bash
cat config.txt                         # Show entire file — good for short config files
cat -n file.txt                        # Show with line numbers on the left
cat /etc/os-release                    # Read the OS version file (always short, cat is fine here)
```

`less` is the right tool for large files. It opens the file in a pager — you scroll through it at your own pace, can search within it, and can exit cleanly.

```bash
less /var/log/syslog                   # Open a large log file — does not flood screen
                                       # Space or f = next page
                                       # b = previous page
                                       # /searchterm = search forward (n = next match)
                                       # q = quit
```

`head` and `tail` let you read just the beginning or end of a file without loading the whole thing. `tail -f` is something you will use every single day in DevOps.

```bash
head file.txt                          # Show first 10 lines (default)
head -20 file.txt                      # Show first 20 lines
head -1 employees.csv                  # Read just the header row of a CSV

tail file.txt                          # Show last 10 lines
tail -20 file.txt                      # Show last 20 lines
tail -f /var/log/nginx/access.log      # FOLLOW mode — prints new lines as they are written
                                       # This is how you watch a live log stream
                                       # Press Ctrl+C to stop following
tail -f /var/log/myapp/app.log | grep "ERROR"   # Watch only error lines in real time
```

### Finding files

`find` is the most powerful file search tool. It searches the actual filesystem in real time and supports an enormous range of filter criteria.

```bash
find /etc -name "nginx.conf"           # Find a file by exact name inside /etc/
find /etc -name "*.conf"               # Find all files ending in .conf (wildcard)
find /home -type f -name "*.log"       # type f = files only (not directories)
find /home -type d                     # type d = directories only
find / -size +100M                     # Files larger than 100 megabytes
find / -size +1G                       # Files larger than 1 gigabyte
find /tmp -mtime +7                    # Files not modified in more than 7 days
find / -perm 777                       # Files where everyone has full permissions (security scan)
find /var/log -name "*.log" -mtime +30 -delete    # Find AND delete log files older than 30 days
```

```bash
which python3                          # Where is this command installed?
// Output: /usr/bin/python3

which node                             # Is node installed and where?
// Output: /usr/local/bin/node (or "not found" if not installed)

whereis nginx                          # Find binary, source, and man page locations
```

### Wildcards — pattern matching

Wildcards let you match multiple files at once using special characters. They save enormous amounts of typing.

```bash
ls *.txt                               # All files ending in .txt in current folder
rm log_*.txt                           # Delete all files starting with "log_" ending with ".txt"
cp *.conf /backup/                     # Copy all config files to backup folder
ls file?.txt                           # ? matches exactly ONE character: file1.txt, fileA.txt
ls file[123].txt                       # Matches only file1.txt, file2.txt, file3.txt
ls [A-Z]*.txt                          # Files starting with any uppercase letter A through Z
ls [a-z][0-9].txt                      # Matches a1.txt, b3.txt, z9.txt — one lower + one digit
```

### Soft links — version management and shortcuts

A **symbolic link** (soft link) is a pointer to another file or directory. The link itself is tiny — it just stores the path to the real file. You can have multiple links pointing to the same real file from different locations.

When you edit a file through a soft link, you are editing the real file. When you delete a soft link, the real file is unaffected. If you delete the real file, the link becomes a "broken link" that points to nothing.

```bash
ln -s /etc/nginx/nginx.conf ~/nginx-shortcut.conf
// Creates a link at ~/nginx-shortcut.conf pointing to /etc/nginx/nginx.conf
// Editing either one edits the same actual file

ls -la ~/nginx-shortcut.conf
// Output: lrwxrwxrwx  nginx-shortcut.conf -> /etc/nginx/nginx.conf
// The l at the start means it is a symlink, the -> shows where it points

// Real DevOps use — managing tool versions without reinstalling:
ln -s /opt/node-18.0.0/bin/node /usr/local/bin/node
// Now "node" command works anywhere on the system

// When upgrading to a new version, just update the link:
ln -sf /opt/node-20.0.0/bin/node /usr/local/bin/node
// -f = force (overwrite the existing link)
// Instant version switch — no reinstall, no downtime
```

---

## File Permissions

Permissions are one of the most important concepts in Linux. Every "permission denied" error, every 403 Forbidden from nginx, every "cannot execute" when running a script — these all trace back to the permission system. Once you fully understand it, these problems become trivially easy to diagnose and fix.

Every single file and directory on Linux has three pieces of ownership information attached to it:

* **Owner** — one specific user who owns this file
* **Group** — one specific group that has shared access
* **Permission bits** — three sets of read/write/execute permissions for the owner, the group, and everyone else

### How the permission string works

Run `ls -la` on any directory and you will see the permission string on the left of each line:

    -rwxr-xr--  1  daksh  devops  4096  Mar 22 14:30  deploy.sh
    ||||||||||| |    |       |      |         |         |
    ||||||||||  |    |       |      |         |         +-- filename
    ||||||||||  |    |       |      |         +------------ last modified date
    ||||||||||  |    |       |      +---------------------- file size in bytes
    ||||||||||  |    |       +----------------------------- group owner
    ||||||||||  |    +------------------------------------- user (owner)
    ||||||||||  +----------------------------------------- number of hard links
    |+--++--++--
    | |   |   |
    | |   |   +-- Others (everyone else): r-- = read only
    | |   +------- Group (devops):        r-x = read + execute
    | +----------- Owner (daksh):         rwx = full access
    +------------- File type: - = regular file, d = directory, l = symlink

The three permission letters mean:

* `r` = **read** — for files: view the contents. For directories: list what is inside with `ls`.
* `w` = **write** — for files: edit or delete. For directories: create, rename, or delete files inside.
* `x` = **execute** — for files: run it as a program. For directories: enter it with `cd`. Without `x` on a directory, you cannot `cd` into it even if you have read permission.
* `-` = this permission is NOT granted.

### The octal number system — chmod in numbers

Every permission string translates to a three-digit number. This is how you will set permissions in practice.

```bash
// Each permission has a numeric value:
// r = 4
// w = 2
// x = 1
// - = 0

// Add them up for each group (owner, group, others):
// rwx = 4+2+1 = 7  (full access — read, write, and execute)
// rw- = 4+2+0 = 6  (read and write, but not execute)
// r-x = 4+0+1 = 5  (read and execute, but not write)
// r-- = 4+0+0 = 4  (read only)
// --- = 0+0+0 = 0  (no access at all)

// chmod 755 means:
//   owner: 7 → rwx (full access)
//   group: 5 → r-x (can read and run, cannot modify)
//   others: 5 → r-x (same as group)

// chmod 644 means:
//   owner: 6 → rw- (can read and edit)
//   group: 4 → r-- (read only)
//   others: 4 → r-- (read only)

// chmod 600 means:
//   owner: 6 → rw- (owner can read and edit)
//   group: 0 → --- (group has NO access)
//   others: 0 → --- (others have NO access)
```

### chmod — changing permissions

```bash
chmod 755 script.sh                    # rwx for owner, r-x for group and others
chmod 644 config.txt                   # rw- for owner, r-- for group and others
chmod 600 ~/.ssh/id_rsa                # ONLY owner can read/write — required for SSH keys
chmod 777 file.txt                     # Everyone can do everything — never use in production
chmod +x deploy.sh                     # Add execute permission without touching read/write
chmod -w important.txt                 # Remove write from everyone (make it read-only)
chmod -R 755 /var/www/html/            # Apply recursively to folder and all contents inside
chmod -R 644 /var/www/html/*.html      # Only HTML files, not the directories
```

> ⚠️ **Security:** SSH private keys MUST be `chmod 600`. If permissions are more open, SSH will outright refuse to use the key and give you a `WARNING: UNPROTECTED PRIVATE KEY FILE!` error. This confuses every beginner the first time. The fix is always `chmod 600 ~/.ssh/id_rsa`.

### chown — changing ownership

Sometimes the right user or group is not set on a file. This happens commonly after copying files as root, or after creating a directory structure before assigning it to a service user.

```bash
chown daksh file.txt                   # Change owner to daksh (group stays the same)
chown daksh:devops file.txt            # Change owner to daksh AND group to devops at once
chown -R nginx:nginx /var/www/html/    # Recursively set nginx as owner of all web files
chown -R deploy:deploy /opt/myapp/     # Give the deploy user ownership of the app folder
chgrp devops file.txt                  # Change only the group — leave owner unchanged
```

### Common permission patterns you will use daily

| Permission | Numeric | Typical Use Case |
|---|---|---|
| `rwx r-x r-x` | `755` | Scripts, directories, executables |
| `rw- r-- r--` | `644` | Config files, HTML, CSS, text files |
| `rw- --- ---` | `600` | SSH private keys, secrets, API key files |
| `rwx --- ---` | `700` | Private scripts only owner should run |
| `rwx rwx r-x` | `775` | Shared directories for a team group |
| `rwx rwx rwx` | `777` | Never in production — opens everything to everyone |

> 📌 **Remember:** When nginx returns a `403 Forbidden` error, the first thing to check is whether nginx (which runs as the `nginx` user) has at least `r` permission on the files AND `x` permission on every directory in the path. `chmod -R 755 /var/www/html` fixes the majority of nginx permission issues.

---

## Text Processing - The DevOps Superpower

Think about what a DevOps engineer actually does every day: search through thousands of log lines to find one specific error, extract IP addresses from an access log, replace a config value across a dozen files, count how many times something happened, find which server made the most API calls. All of these are text processing problems.

Linux has a collection of small, focused tools that each do one thing perfectly. Combined with pipes, they become extraordinarily powerful. A single command pipeline can answer questions that would take minutes of manual work — and you can run it against a file with ten million lines just as easily as ten.

### The pipe — the most important concept in Linux

The `|` (pipe) character takes the **output of one command** and feeds it directly as the **input of the next command**. This is the foundational idea that makes all text processing in Linux work. Each tool in the pipeline does one small, focused job, and you chain them together to do something complex.

Think of it like an assembly line at a factory. Raw material goes in one end, gets processed at each station, and a finished product comes out the other end.

```bash
// How many error lines are in this log right now?
cat /var/log/app.log | grep "ERROR" | wc -l
// Station 1: cat reads the entire file and outputs it
// Station 2: grep keeps only lines containing "ERROR"
// Station 3: wc -l counts how many lines remain
// Result: a single number — your error count
```

```bash
// Top 5 IP addresses hitting your nginx server — a real production question
cat /var/log/nginx/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head -5
// Station 1: cat reads the log
// Station 2: awk extracts column 1 (the IP address) from each line
// Station 3: sort puts identical IPs next to each other
// Station 4: uniq -c counts consecutive duplicates
// Station 5: sort -rn sorts by count, highest first
// Station 6: head -5 shows only the top 5
// Result: a ranked list of your busiest visitors
```

### grep — search inside files

`grep` is your most-used text processing tool. It scans every line of a file and prints only the lines matching your pattern. The name stands for "Global Regular Expression Print."

```bash
grep "error" /var/log/syslog           # Lines containing "error" (case sensitive)
grep -i "error" /var/log/syslog        # -i = case insensitive (matches ERROR, Error, error)
grep -r "DB_PASSWORD" /etc/            # -r = recursive, search all files inside /etc/
grep -r "password" /etc/ --include="*.conf"   # Only search .conf files recursively
grep -n "failed login" /var/log/auth.log      # -n = show line numbers next to each match
grep -v "DEBUG" app.log               # -v = invert, show lines that do NOT match
grep -c "error" app.log               # -c = count only, just print the number of matching lines
grep -A 3 "ERROR" app.log             # -A 3 = show 3 lines After each match (for context)
grep -B 3 "ERROR" app.log             # -B 3 = show 3 lines Before each match
grep -A 2 -B 2 "FATAL" app.log        # Show 2 lines of context both above and below matches
grep "^ERROR" app.log                 # ^ = lines that START WITH "ERROR"
grep "timeout$" app.log               # $ = lines that END WITH "timeout"
```

Real production use — grep is how you find needles in haystacks:

```bash
grep -r "secret_key" /var/www/         # Did someone accidentally commit a secret?
grep -n "port 8080" /etc/nginx/*.conf  # Which nginx config files reference port 8080?
grep "OUT OF MEMORY" /var/log/syslog   # Did the server run out of RAM recently?
```

### awk — column processor for structured text

`awk` is a mini programming language built specifically for processing structured text. It treats each line as a row and splits it into columns by whitespace (or a delimiter you specify). `$1` is the first column, `$2` is the second, and so on.

```bash
awk '{print $1}' access.log            # Print only first column from every line
awk '{print $1, $7}' access.log        # Print columns 1 and 7 (IP and URL in nginx logs)
awk -F: '{print $1}' /etc/passwd       # -F: = use colon as column separator, print usernames
awk -F, '{print $2}' data.csv          # Read CSV file, print second column
awk '/error/ {print $0}' app.log       # Print entire lines that contain "error"
awk 'NR > 5 {print}' file.txt          # NR = row number, skip the first 5 lines
awk 'NR==2 {print $5}' df_output.txt   # Get the 5th column of the 2nd line
awk '{sum += $3} END {print "Total:", sum}' data.txt   # Sum all values in column 3
```

### sed — find and replace in files

`sed` (Stream EDitor) lets you make substitutions in text without opening a file. Essential for scripting — you can modify config files automatically during deployments.

```bash
sed 's/old/new/' file.txt              # Replace FIRST occurrence on each line
sed 's/old/new/g' file.txt            # g = global, replace ALL occurrences on each line
sed -i 's/localhost/prod-db.internal/g' app.conf   # -i = edit the file in place
                                       // Without -i, sed just prints to screen, does not save
sed -i.bak 's/8080/3000/g' config.conf  # Make a .bak backup before editing (safe practice)
sed '/^$/d' file.txt                   # Delete all empty lines (^$ = start immediately followed by end)
sed '/^#/d' nginx.conf                 # Delete all comment lines from a config file
sed -n '10,20p' large-file.txt         # Print ONLY lines 10 through 20 (nothing else)
sed 's/password=.*/password=HIDDEN/g' config.txt   # Hide passwords from output
```

### cut — extract specific columns

`cut` is simpler than `awk` — perfect when you just need one or two columns from structured text.

```bash
cut -d: -f1 /etc/passwd               # -d: = colon delimiter, -f1 = first field → usernames
cut -d, -f2 employees.csv             # Second column from a comma-separated file
cut -d, -f1,3 data.csv                # First AND third columns
cut -d, -f2-4 data.csv                # Columns 2 through 4 (a range)
cut -d' ' -f1 access.log             # First word (IP address) from nginx log lines
cut -c1-10 file.txt                   # Characters 1 through 10 of each line (not column-based)
```

### sort, uniq, wc — counting and deduplicating

These three tools are almost always used together and they combine beautifully with pipes.

```bash
sort file.txt                         # Sort lines alphabetically (A to Z)
sort -n numbers.txt                   # Numeric sort (so 10 comes after 9, not after 1)
sort -r file.txt                      # Reverse sort (Z to A)
sort -rn numbers.txt                  # Reverse numeric sort (largest number first)
sort -k2 file.txt                     # Sort by the second column (not first)
sort -u file.txt                      # Sort AND remove duplicate lines

sort file.txt | uniq                  # Remove duplicate lines (must sort first)
sort file.txt | uniq -c               # Count how many times each line appears
sort file.txt | uniq -d               # Show ONLY the lines that appear MORE than once
sort ips.txt | uniq -c | sort -rn     # Count IPs and sort by frequency — top visitors

wc -l file.txt                        # Count number of lines in a file
wc -w file.txt                        # Count number of words
wc -c file.txt                        # Count number of bytes (characters)
grep "ERROR" app.log | wc -l          # Count error lines — you will type this constantly
ls /etc/*.conf | wc -l                # How many .conf files are in /etc/?
```

### Output redirection — saving and routing output

Every command sends its output somewhere. By default that is your screen. Redirection lets you send it to a file instead, append to a file, discard it, or split it.

```bash
ls -la > file-list.txt                # > overwrites — creates the file if it does not exist
echo "DB_HOST=localhost" > .env       # Create a config file in one command
echo "DB_PORT=5432" >> .env           # >> appends — adds to the end without overwriting

./deploy.sh 2> errors.log             # 2> redirects stderr (error messages) to a file
./deploy.sh > output.log 2>&1         # Redirect BOTH stdout AND stderr to same file
                                       // 2>&1 means "send stderr to wherever stdout is going"
./deploy.sh &> output.log             // Shorthand for the same thing

./script.sh > /dev/null 2>&1          # Throw ALL output away — completely silent
terraform plan | tee plan.txt         # tee: write to file AND show on screen simultaneously
```

### Keyboard shortcuts — muscle memory for the terminal

These shortcuts work in any bash terminal. Learning them feels small but saves enormous time every day.

```bash
// NAVIGATION — move cursor without arrow keys:
Ctrl + A     # Jump to the very beginning of the line
Ctrl + E     # Jump to the very end of the line
Alt + B      # Jump backward one whole word
Alt + F      # Jump forward one whole word

// EDITING — delete and paste quickly:
Ctrl + U     # Delete everything from cursor to beginning of line
Ctrl + K     # Delete everything from cursor to end of line
Ctrl + W     # Delete the word immediately before the cursor
Ctrl + Y     # Paste back what you just deleted (it goes to a kill buffer)
Ctrl + L     # Clear the screen (same as typing "clear" and hitting Enter)

// HISTORY — reuse previous commands:
Ctrl + R     # Search backwards through your command history — start typing to filter
Up / Down    # Scroll through previous commands one at a time
!!           # Repeat the very last command exactly
sudo !!      # Repeat the last command but prepend sudo — used constantly

// CONTROL:
Ctrl + C     # Kill and cancel the currently running command
Ctrl + Z     # Suspend the current command (send it to background)
Ctrl + D     # Send EOF — exits the current shell session
Tab          # Autocomplete — press once to complete, twice to see all options
```

---

## User and Group Management

Linux is a multi-user system by design. Multiple people can be logged in simultaneously, and multiple services can run under different identities. This is not just a feature — it is a security architecture. Each service gets its own user account with exactly the permissions it needs and nothing more.

When you install nginx, a user called `nginx` is created automatically. When nginx runs, it runs as that user — not as root, not as you. This means if nginx is ever compromised by an attacker, the damage is limited to what the `nginx` user can do, which is very little outside the web server's own files. This principle is called the **principle of least privilege**, and it is the foundation of Linux security.

### How users and groups are stored

Linux stores user and group information in plain text files you can read directly.

```bash
cat /etc/passwd                        # Every user account — one per line
// Format: username:x:UID:GID:description:home_dir:shell
// Example: daksh:x:1001:1001:Daksh Sainii:/home/daksh:/bin/bash
// The x in position 2 means the password is stored (encrypted) in /etc/shadow
// UID = User ID number. UIDs below 1000 are usually system accounts.
// GID = primary Group ID. The user's default group.

cat /etc/group                         # All groups and their members — one group per line
// Format: groupname:x:GID:member1,member2,member3
// Example: devops:x:1002:daksh,john,deploy

id daksh                               # Show UID, GID, and ALL groups for a specific user
// Output: uid=1001(daksh) gid=1001(daksh) groups=1001(daksh),27(sudo),998(devops)

groups daksh                           # Show just the group names for a user
who                                    # Who is currently logged in (username + terminal + IP)
w                                      # Who is logged in AND what command they are running right now
last                                   # Full login history — when each user logged in and out
lastb                                  # Failed login attempts — great for spotting brute force attacks
```

### Creating and managing users

```bash
useradd -m john                        # Create user john with a home directory at /home/john
useradd -m -s /bin/bash john           # Create with bash as the default shell
useradd -m -s /bin/bash -G devops john # Create AND immediately add to the devops group
passwd john                            # Set a password for john (will prompt you to type it twice)

// For service accounts (apps that run as their own user, not humans):
useradd -r -s /bin/false nginx         # -r = system account (no home dir, UID < 1000)
                                       // -s /bin/false = no login shell (cannot SSH in)
```

```bash
usermod -aG sudo john                  # Add john to the sudo group — he can now run sudo
                                       // CRITICAL: the -a flag means APPEND to existing groups
                                       // Without -a, this REPLACES all his groups with just sudo
usermod -aG docker john                # Add to docker group (lets him run docker without sudo)
usermod -aG devops,docker john         # Add to multiple groups at once
usermod -s /bin/zsh john               # Change his default shell to zsh
usermod -l newjohn john                # Rename the account from john to newjohn
usermod -L john                        # Lock the account (prevent login without deleting it)
usermod -U john                        # Unlock a locked account
```

```bash
userdel john                           # Delete user account but KEEP the home directory
userdel -r john                        # Delete user AND /home/john AND their mail spool
groupadd devops                        # Create a new group called devops
groupdel devops                        # Delete a group (users in the group are not deleted)
```

### sudo — running commands as root safely

The **root** user has absolute power — it can read any file, write any file, kill any process, delete the entire OS. Working as root all the time is like performing surgery with a chainsaw. Technically effective, but catastrophically dangerous.

`sudo` (Super User DO) is the safe alternative. It lets you run one specific command as root, then immediately returns you to your normal user. Crucially, it logs everything — every sudo command is recorded in `/var/log/auth.log` with a timestamp and the username. This creates an audit trail.

```bash
sudo apt update                        # Run apt as root — needed to install packages
sudo systemctl restart nginx           # Restart nginx — requires root
sudo cat /etc/shadow                   # Read the shadow password file — only root can see it
sudo nano /etc/nginx/nginx.conf        # Edit a system config file

sudo su -                              # Switch fully to the root shell — be very careful
exit                                   # Return to your normal user

sudo visudo                            # The ONLY safe way to edit /etc/sudoers
                                       // visudo checks syntax before saving
                                       // A syntax error in /etc/sudoers breaks sudo for everyone
                                       // Then you need physical server access to fix it
```

Inside visudo you can grant specific permissions:

```bash
// Give john full sudo access (same as admin):
// john ALL=(ALL:ALL) ALL

// Give the deploy user permission to restart nginx without a password:
// deploy ALL=(ALL) NOPASSWD: /bin/systemctl restart nginx

// This is how CI/CD pipelines restart services without interactive password prompts
```

---

## Process Management

A **process** is any running program. When you run `ls`, a process starts, prints output, and exits in milliseconds. When you start nginx, a process starts and runs continuously until you stop it. Every process has a **PID (Process ID)** — a unique number the OS assigns when the process starts. You use the PID to control processes: send signals, check status, kill them.

Understanding processes matters when things go wrong. An app is consuming 100% CPU? Find the PID, check what it is doing, kill and restart it. A port is already in use? Find which process owns it. A service is supposed to be running but is not? Check its status and read its logs.

### Viewing processes

`ps` takes a snapshot of processes running right now. The `aux` flags are almost always used together.

```bash
ps aux                                 # Show ALL processes from ALL users
                                       // a = from all users, not just yours
                                       // u = show the owner username
                                       // x = include processes with no terminal (background daemons)

ps aux | grep nginx                    # Find the nginx process specifically
ps aux | grep -v grep                  # Find processes, excluding the grep command itself
ps -ef                                 # Alternative format — shows parent PID (PPID) too
ps -ef --forest                        # Shows process tree — which process spawned which
```

The output columns for `ps aux`:

    USER    PID   %CPU  %MEM  VSZ    RSS   TTY   STAT  START   TIME   COMMAND
    nginx   1234  0.0   0.1   5120   2048  ?     Ss    10:00   0:00   nginx: master
    nginx   1235  0.0   0.1   5120   2048  ?     S     10:00   0:00   nginx: worker

```bash
top                                    # Live real-time process view — refreshes every few seconds
                                       // q = quit
                                       // M = sort by memory usage (find memory hogs)
                                       // P = sort by CPU usage (find CPU hogs)
                                       // k = kill a process by PID without quitting
                                       // 1 = show individual CPU cores
htop                                   # Improved version with colours and mouse support
                                       // sudo apt install htop  (not installed by default)
```

### Process states — what STAT column means

| State | Meaning |
|---|---|
| `R` | Running — actively using CPU right now |
| `S` | Sleeping — waiting for input or an event |
| `D` | Uninterruptible sleep — waiting for disk I/O (cannot be killed normally) |
| `Z` | Zombie — finished but parent has not cleaned it up |
| `T` | Stopped — suspended with Ctrl+Z |

### Stopping processes

When a process needs to stop, you send it a **signal** — a message from the OS. Processes can handle signals differently.

```bash
kill 1234                              # Send SIGTERM (signal 15) to PID 1234
                                       // SIGTERM is polite — "please shut down gracefully"
                                       // Well-written programs save state and exit cleanly
kill -9 1234                           # Send SIGKILL (signal 9) — cannot be ignored or caught
                                       // The kernel kills the process immediately
                                       // Use only when normal kill fails — no chance to clean up
kill -15 1234                          # Explicit SIGTERM — same as plain kill
kill -HUP 1234                         # SIGHUP — often causes a process to reload its config

killall nginx                          # Kill all processes with the name "nginx"
pkill -f "python myapp.py"             # Kill processes matching the full command string
pkill -u john                          # Kill all processes owned by user john
```

### Managing services with systemctl

A **service** (also called a daemon) is a process that runs continuously in the background. nginx, PostgreSQL, SSH, your Node.js app — these are all services. Linux uses **systemd** to manage all of them, and `systemctl` is the command to control systemd.

```bash
systemctl start nginx                  # Start the nginx service now
systemctl stop nginx                   # Stop nginx
systemctl restart nginx                # Stop then immediately start — use after config changes
systemctl reload nginx                 # Send reload signal — nginx re-reads config without downtime
                                       // Not all services support reload — nginx does
systemctl status nginx                 # Show if running, last few log lines, exit code if crashed
systemctl enable nginx                 # Configure nginx to start automatically when server boots
systemctl disable nginx                # Stop nginx from auto-starting on boot
systemctl is-active nginx              # Returns "active" or "inactive" — good for scripts
systemctl list-units --type=service --state=running   # Show all currently running services
systemctl list-units --type=service --state=failed    # Show all services that have crashed
```

The output of `systemctl status nginx` is very informative:

    ● nginx.service - A high performance web server
       Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
       Active: active (running) since Mon 2026-03-22 10:00:00 UTC; 2h 15min ago
      Process: 1234 ExecStart=/usr/sbin/nginx -g daemon off; (code=exited, status=0)
     Main PID: 1235 (nginx)
       CGroup: /system.slice/nginx.service
               ├─1235 nginx: master process
               └─1236 nginx: worker process

### Reading service logs

```bash
journalctl -u nginx                    # All logs ever recorded for nginx
journalctl -u nginx -f                 # Follow nginx logs in real time (new lines appear instantly)
journalctl -u nginx --since "1 hour ago"   # Only the last hour of logs
journalctl -u nginx --since "2026-03-22 10:00:00"   # Logs since a specific time
journalctl -u nginx -n 50              # Last 50 lines only
journalctl -b                          # All logs from the current boot
journalctl -b -1                       # All logs from the PREVIOUS boot — critical for crash debugging
journalctl -p err                      # Only error-level messages across all services
```

### Running things in the background

```bash
./long-script.sh &                     # & sends the process to the background immediately
                                       // Your terminal prompt returns instantly
                                       // The script keeps running
jobs                                   # List all background jobs in this terminal session
fg 1                                   # Bring background job #1 back to the foreground
Ctrl+Z                                 # Pause (suspend) the current foreground process
bg                                     # Resume the paused process in the background

nohup ./script.sh > output.log 2>&1 &  # Run in background AND survive when you log out
                                       // nohup = "no hangup" — keeps running after SSH disconnect
                                       // Without nohup, background jobs die when you close SSH
```

---

## System Monitoring

A full disk is one of the most common causes of production outages. When disk fills up, the application cannot write logs, the database cannot write data, and the OS itself starts behaving erratically. Memory exhaustion causes processes to crash or be killed by the OS. High CPU load causes slow response times. Monitoring these resources is not optional — it is part of keeping a server alive.

### Disk space

```bash
df -h                                  # Disk usage for all mounted filesystems
                                       // -h = human readable sizes (GB, MB instead of bytes)
                                       // Shows filesystem, size, used, available, % used, mount point
df -h /var                             # Disk usage just for the /var partition
df -h /                                # How full is the root filesystem?
```

Example output of `df -h`:

    Filesystem      Size  Used Avail Use% Mounted on
    /dev/sda1        50G   38G  9.5G  80%  /
    /dev/sdb1       100G   22G   73G  23%  /data
    tmpfs           2.0G     0  2.0G   0%  /dev/shm

When Use% hits 95% or higher, you need to act immediately.

```bash
du -sh /var/log/                       # Total size of the /var/log/ directory
du -sh /var/log/*                      # Size of each item inside /var/log/
du -sh /var/log/* | sort -rh           # Sort by size, biggest first — find what is eating space
du -sh /home/* | sort -rh              # Which user's home directory is largest?
du -ah /var/log/ | sort -rh | head -20 # Top 20 largest individual files in /var/log/
```

### Memory usage

```bash
free -h                                # Show RAM and swap usage in human-readable format
```

Example output of `free -h`:

                   total   used    free   shared  buff/cache  available
    Mem:           7.7Gi   2.1Gi   3.2Gi   123Mi   2.4Gi        5.2Gi
    Swap:          2.0Gi     0B    2.0Gi

The `available` column is what matters — it is the memory actually available to new processes. Linux deliberately uses RAM for disk caching (`buff/cache`), which makes the `free` column misleadingly low. Always look at `available`.

```bash
free -h                                # Human readable — shows GB/MB
free -m                                # Show in megabytes
vmstat 1 5                             # Memory stats refreshed every 1 second, 5 times
                                       // Shows CPU activity, swap usage, IO wait
```

### CPU and load

```bash
uptime                                 # How long server has been running + load average
// Output: 14:30:00 up 45 days, 3:21, 2 users, load average: 0.52, 0.48, 0.45
//                                                              1min  5min  15min

// Load average meaning:
// On a 1-CPU server: 1.0 = 100% busy, 0.5 = 50% busy, 2.0 = overloaded
// On a 4-CPU server: 4.0 = 100% busy, 2.0 = 50% busy
// Rule of thumb: load average should stay below your number of CPU cores

nproc                                  # How many CPU cores does this server have?
lscpu                                  # Detailed CPU information — architecture, cores, speed
```

### Network ports — what is listening

```bash
netstat -tulpn                         # Show all listening ports
                                       // t = TCP, u = UDP, l = listening, p = show process name, n = numbers not names
ss -tulpn                              # Same information but faster — modern replacement for netstat
lsof -i :80                            # What specific process is using port 80?
lsof -i :3000                          # Is my Node.js app actually listening on port 3000?
lsof -i :5432                          # Is PostgreSQL running and on which address?
```

Example output of `ss -tulpn`:

    Netid  State  Local Address:Port  Process
    tcp    LISTEN 0.0.0.0:80         users:(("nginx",pid=1234))
    tcp    LISTEN 0.0.0.0:22         users:(("sshd",pid=999))
    tcp    LISTEN 127.0.0.1:5432     users:(("postgres",pid=2345))

This tells you nginx is listening for anyone on port 80, SSH is open on 22, and PostgreSQL is only listening on localhost (127.0.0.1) — not exposed externally, which is correct.

### System information

```bash
uname -a                               # All kernel info: kernel version, hostname, OS, architecture
uname -r                               # Just the kernel version number
cat /etc/os-release                    # What Linux distro and exact version is this?
hostname                               # What is this server called?
hostnamectl                            # Full hostname details including OS name and version
arch                                   # CPU architecture: x86_64 or arm64
lsblk                                  # All disks and their partition structure (tree view)
lspci                                  # List PCI devices (network cards, GPUs, storage controllers)
```

---

## Environment Variables

**Environment variables** are named values that exist in your shell session and can be read by any program you launch from that session. They are the standard, secure way to configure applications without hardcoding sensitive values like passwords, API keys, or hostnames directly into code.

Think of them as sticky notes on your desk. Every program you run can read any sticky note. When you close the terminal, all the sticky notes disappear. This is why setting `export DATABASE_URL=...` in your terminal and then running your app works — the app can read that variable. But if you open a new terminal window, the variable is gone.

### Reading environment variables

```bash
env                                    # Print every environment variable currently set (there are many)
printenv PATH                          # Print a single specific variable
echo $HOME                             # Your home directory — e.g. /home/daksh
echo $USER                             # Your username
echo $SHELL                            # Which shell you are running — /bin/bash or /bin/zsh
echo $PATH                             # Colon-separated list of directories where Linux looks for commands
echo $PWD                              # Current working directory (same as running pwd)
echo $HOSTNAME                         # The server's hostname
echo $LANG                             # System language and locale setting
```

### Setting variables

```bash
MY_VAR="hello world"                   # Set a variable — only available in THIS shell process
echo $MY_VAR                           # Output: hello world

export MY_VAR="hello world"            # export makes it visible to child processes too
                                       // Without export: only your current shell can see it
                                       // With export: any program you run from this shell can see it
node server.js                         // If NODE_ENV was exported above, node can read it

unset MY_VAR                           // Remove a variable entirely
```

### Real DevOps usage — configuring apps without hardcoding

```bash
// Set everything your app needs before starting it:
export NODE_ENV=production
export DATABASE_URL="postgresql://appuser:s3cr3t@db.internal:5432/myapp"
export REDIS_URL="redis://cache.internal:6379"
export JWT_SECRET="my-very-long-random-secret-key"
export PORT=3000
export LOG_LEVEL=warn
node server.js                         // Node.js reads all exported vars via process.env.VARIABLE_NAME
```

### Making variables permanent

Variables set in the terminal last only as long as that terminal session. To make them permanent, add them to a startup file that runs every time a terminal opens.

```bash
// For your user account — add to ~/.bashrc (runs for every new bash terminal):
echo 'export JAVA_HOME=/opt/java/17' >> ~/.bashrc
echo 'export PATH=$PATH:/opt/myapp/bin' >> ~/.bashrc
echo 'export EDITOR=vim' >> ~/.bashrc

source ~/.bashrc                       // Apply changes immediately — re-reads the file
                                       // Without this, you would need to log out and back in

// For all users system-wide (requires root):
sudo nano /etc/environment             // Format: KEY=value (no export keyword here)
```

### The PATH variable — why commands work

`PATH` is the most important environment variable. When you type `nginx`, Linux does not search the entire filesystem — it only looks in the directories listed in `PATH`, in order.

```bash
echo $PATH
// Output: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/home/daksh/.local/bin

// If you install a tool to /opt/mytool/bin/ and it is not in PATH, typing "mytool" says "not found"
// Fix: add it to PATH
export PATH=$PATH:/opt/mytool/bin
// Now Linux will look in /opt/mytool/bin/ when you type a command
```

> 📌 **Remember:** Always append to PATH (`$PATH:/new/dir`) not replace it (`/new/dir`). If you accidentally replace PATH, suddenly no commands work — even `ls` and `cd` will say "command not found" because they cannot be found anymore.

---

## The vi Editor - You Must Know This

`vi` is installed on **every single Linux system** — including the most minimal Docker container and broken servers in recovery mode. Other editors might not be there. vi will always be there. So you must know the basics.

`vim` is "vi improved" — same commands, but with syntax highlighting. Install it with `sudo apt install vim`.

### The two modes — this is what confuses everyone

vi has TWO modes. You cannot just open it and start typing.

    Open vi → you are in NORMAL MODE
          |                    |
          |  press i, a, or o  |  press Escape
          v                    |
       INSERT MODE ────────────+
    (type text here)

* **Normal mode** — keys do commands (navigate, delete, copy, paste). This is the default.
* **Insert mode** — actually type text. You must enter this explicitly.

### Essential vi commands

```bash
vi filename.txt                        # Open a file
vim filename.txt                       # Open with vim (recommended if installed)
```

```bash
// SWITCHING MODES:
i          # Enter INSERT at cursor position
a          # Enter INSERT after cursor
o          # Enter INSERT on a new line below
Esc        # Return to NORMAL mode — press this whenever confused

// SAVING AND QUITTING (must be in NORMAL mode first):
:w         # Save the file
:q         # Quit (only if no unsaved changes)
:wq        # Save AND quit — the most common way out
:q!        # Quit WITHOUT saving — discard all changes

// NAVIGATION (NORMAL mode):
gg         # Jump to first line
G          # Jump to last line
:42        # Jump to line 42
/word      # Search for "word" — press n for next match

// EDITING (NORMAL mode):
dd         # Delete entire current line
yy         # Copy (yank) current line
p          # Paste below
u          # Undo
Ctrl+r     # Redo
x          # Delete single character

// FIND AND REPLACE:
:%s/old/new/g    # Replace "old" with "new" throughout the whole file
:set number      # Show line numbers
```

> 💡 **Tip:** Practice ritual: open `vi test.txt`, press `i`, type something, press `Esc`, type `:wq`. Do this five times and you will have the muscle memory forever.

### nano — the beginner-friendly editor

`nano` shows all its shortcuts at the bottom of the screen. No modes — just open and type.

```bash
nano filename.txt                      # Open a file, start typing immediately
```

```bash
// Nano shortcuts (^ means Ctrl):
// ^O = Save    ^X = Exit    ^W = Search    ^K = Cut line    ^U = Paste
```

---

## Package Management

This is how you install, update, and remove software on Linux — like an app store from the terminal.

### Ubuntu / Debian — apt

```bash
sudo apt update                        # Refresh list of available packages
sudo apt upgrade                       # Upgrade all installed packages to latest
sudo apt install nginx                 # Install nginx
sudo apt install -y git vim curl wget  # Install multiple, -y = yes to all prompts
sudo apt remove nginx                  # Remove package (keeps config files)
sudo apt purge nginx                   # Remove package AND its config files
sudo apt autoremove                    # Remove dependencies no longer needed
apt search nginx                       # Search available packages
apt show nginx                         # Detailed info about a package
```

### CentOS / RHEL — yum / dnf

```bash
sudo yum update                        # Update all packages
sudo yum install nginx                 # Install nginx
sudo yum remove nginx                  # Remove nginx
sudo dnf install nginx                 # dnf = modern replacement (RHEL 8+)
```

---

## Networking Basics

### Checking your network

```bash
ip addr show                           # Show all network interfaces and IP addresses
hostname                               # Server name
ping google.com                        # Test connectivity (Ctrl+C to stop)
ping -c 4 google.com                   # Send exactly 4 packets then stop
curl -s ifconfig.me                    # What is this server's public IP?
```

### DNS — how names become IPs

```bash
nslookup google.com                    # Basic DNS lookup
dig google.com                         # Detailed DNS query
dig +short google.com                  # Just the IP address
cat /etc/resolv.conf                   # What DNS server is this machine using?
cat /etc/hosts                         # Local hostname overrides (checked before DNS)
```

### SSH — connecting to remote servers

```bash
ssh username@192.168.1.100             # Connect with password
ssh -i my-key.pem ec2-user@54.1.2.3   # Connect with key file (AWS style)
ssh -p 2222 username@server            # Connect to non-standard port
exit                                   # Disconnect and return to your machine
```

### SSH keys — the professional way

Passwords can be brute-forced. SSH keys are cryptographically secure and the industry standard.

```bash
ssh-keygen -t ed25519 -C "you@email.com"
// Creates two files:
// ~/.ssh/id_ed25519      → private key — never share this
// ~/.ssh/id_ed25519.pub  → public key — put this on servers

ssh-copy-id -i ~/.ssh/id_ed25519.pub daksh@192.168.1.100
// Copies your public key to the server
// After this: ssh daksh@192.168.1.100 → no password needed

chmod 400 my-aws-key.pem               # Required before using AWS key files
```

### Transferring files

```bash
scp config.txt daksh@server:/home/daksh/     # Upload a file
scp daksh@server:/var/log/app.log ./          # Download a file
scp -r ./my-app/ daksh@server:/opt/           # Upload entire directory

rsync -avz ./website/ daksh@server:/var/www/html/
// -a = archive (preserves permissions and timestamps)
// -v = verbose
// -z = compress during transfer
// Only transfers files that changed — much smarter than scp for directories
```

### wget and curl — downloading from the internet

```bash
wget https://example.com/file.tar.gz          # Download a file
wget -c https://example.com/big.iso           # Resume an interrupted download

curl -O https://example.com/file.tar.gz       # Download (keep original name)
curl -s https://ifconfig.me                   # Silent HTTP request — just the response
curl -X POST https://api.example.com/data \
  -H "Content-Type: application/json" \
  -d '{"name":"John"}'                        # POST request with JSON — very common in DevOps
```

### Firewall management

```bash
sudo ufw status                        # Is firewall on? What rules exist?
sudo ufw enable                        # Turn it on
sudo ufw allow 22                      # Allow SSH (do this BEFORE enabling or you lock yourself out)
sudo ufw allow 80                      # Allow HTTP
sudo ufw allow 443                     # Allow HTTPS
sudo ufw deny 3306                     # Block MySQL from internet (keep it internal)
sudo ufw status verbose                # Detailed view of all rules
```

---

## Scheduling with Crontab

**Cron** runs commands automatically at specified times. Backups at 2am, weekly reports, log cleanup — all done without anyone manually triggering them.

```bash
crontab -e                             # Edit your scheduled jobs
crontab -l                             # List your current jobs
sudo crontab -e                        # Edit root's scheduled jobs
```

```bash
// Crontab format:
// +--------- minute (0-59)
// | +------- hour (0-23)
// | | +----- day of month (1-31)
// | | | +--- month (1-12)
// | | | | +- day of week (0=Sunday ... 6=Saturday)
// | | | | |
// * * * * *  command

0  2  * * *    /opt/backup.sh                   # 2:00am every day
*/5 * * * *    /opt/healthcheck.sh              # Every 5 minutes
0  0  * * 0    /opt/weekly-cleanup.sh           # Midnight every Sunday
0  9  * * 1-5  /opt/report.sh                   # 9am Mon-Fri
0  2  * * *    /opt/backup.sh >> /var/log/backup.log 2>&1
// Always redirect output — otherwise errors are silently swallowed
```

---

## Shell Scripting - Automating Everything

A shell script is a text file containing a sequence of shell commands that runs automatically from top to bottom. Instead of typing twenty commands every time you deploy an app, you put them in a script, run it once, and it does everything — on one server or a thousand.

Shell scripting is the first and most fundamental automation skill in DevOps. Before Ansible, before Terraform, before any tool with a GUI — there was the shell script. They are still everywhere: every GitHub Actions workflow runs shell commands, every Jenkins pipeline step runs shell commands, every Docker `RUN` instruction is a shell command, every cron job is a script.

### What a shell is

The **shell** is the program that reads your typed commands and translates them into actions the kernel can execute. You never talk to the kernel directly — the shell is your interface.

    You type a command
          ↓
    Shell reads and interprets it
          ↓
    Shell calls the Kernel (via system calls)
          ↓
    Kernel executes on hardware (CPU, disk, network)
          ↓
    Result returned to you via the shell

`bash` is the default shell on most Linux systems and what you should learn first. Check yours with `echo $SHELL`.

### Creating and running your first script

Every script needs a **shebang** on line one to tell the OS which interpreter to use.

```bash
#!/bin/bash
// #!/bin/bash = use bash to interpret this file. Always the VERY FIRST line, no blank line before it.
// Lines starting with // are comments in our notes. In real bash scripts use # for comments.

echo "Deployment script starting..."
echo "Server: $(hostname)"
echo "Time:   $(date '+%Y-%m-%d %H:%M:%S')"
echo "User:   $(whoami)"
echo "Done."
```

```bash
chmod +x deploy.sh                     # Make it executable — only needs to be done once
./deploy.sh                            # Run it — ./ means "in the current directory"
bash deploy.sh                         # Alternative if you forget chmod
```

### Variables — storing and reusing values

Rules for variables: no spaces around the `=` sign, names are case-sensitive, and by convention constants/config vars are UPPERCASE.

```bash
#!/bin/bash
APP_NAME="myapp"
PORT=3000
SERVER="192.168.1.100"
APP_DIR="/opt/myapp"
LOG_DIR="/var/log/myapp"

echo "Starting $APP_NAME on $SERVER:$PORT"
echo "App directory: $APP_DIR"
echo "Logs: ${LOG_DIR}/app.log"       # Use curly braces to separate from surrounding text
```

**Command substitution** — capture the output of a command into a variable:

```bash
TODAY=$(date +%Y-%m-%d)               # Run date, store the result as a string
DISK_USED=$(df -h / | awk 'NR==2 {print $5}')    # Root disk usage percentage
FREE_MEM=$(free -m | awk 'NR==2 {print $7}')     # Available memory in MB
RUNNING_PROCS=$(ps aux | wc -l)       # How many processes are running?
GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)     # Current git branch (in a repo)

echo "Date: $TODAY | Disk: $DISK_USED | Free RAM: ${FREE_MEM}MB"
```

**Special built-in variables** — always available:

```bash
echo "Script path:       $0"          # Full path to this script file
echo "First argument:    $1"          # First word after the script name when you ran it
echo "Second argument:   $2"          # Second word
echo "All arguments:     $@"          # Every argument as a list
echo "Argument count:    $#"          # How many arguments were passed
echo "Last exit code:    $?"          # 0 = last command succeeded, non-zero = failed
echo "This script PID:   $$"          # Process ID of this running script

// How you use $1 — pass a version at runtime:
// ./deploy.sh v1.4.2
// Inside the script: $1 is "v1.4.2"
```

### If statements — making decisions

```bash
#!/bin/bash

// Basic if-else:
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

if [ $DISK_USAGE -gt 90 ]; then
    echo "WARNING: Disk is ${DISK_USAGE}% full — take action now"
elif [ $DISK_USAGE -gt 75 ]; then
    echo "NOTICE: Disk is ${DISK_USAGE}% full — start planning"
else
    echo "OK: Disk at ${DISK_USAGE}%"
fi                                     # Every if block MUST end with fi

// Number comparison operators:
// -eq  equal to              [ $A -eq $B ]
// -ne  not equal to          [ $A -ne $B ]
// -gt  greater than          [ $A -gt $B ]
// -lt  less than             [ $A -lt $B ]
// -ge  greater than or equal [ $A -ge $B ]
// -le  less than or equal    [ $A -le $B ]
```

```bash
// Checking files and directories — extremely common in DevOps scripts:
if [ -f "/etc/nginx/nginx.conf" ]; then     # -f = path exists AND is a regular file
    echo "nginx config found"
    nginx -t && systemctl reload nginx       # Test config then reload
else
    echo "ERROR: nginx config missing"
    exit 1                                   # Exit with non-zero = failure
fi

if [ -d "/opt/myapp" ]; then               # -d = path exists AND is a directory
    echo "App directory found"
else
    mkdir -p /opt/myapp && echo "Created app directory"
fi

// String and variable checks:
// [ -z "$VAR" ]  = variable is empty (zero length)
// [ -n "$VAR" ]  = variable is NOT empty (has content)
// [ "$A" = "$B" ] = strings are equal (note: = not ==)
// [ "$A" != "$B" ] = strings are not equal

if [ -z "$1" ]; then                        # Was an argument passed?
    echo "ERROR: No version provided"
    echo "Usage: $0 v1.2.3"
    exit 1
fi

VERSION=$1
echo "Deploying version: $VERSION"
```

### For loops — repeating actions across a list

```bash
#!/bin/bash

// Basic loop over a fixed list:
for SERVER in web01 web02 web03 db01; do
    echo "Checking $SERVER..."
    ping -c 1 $SERVER > /dev/null && echo "  $SERVER is UP" || echo "  $SERVER is DOWN"
done

// Loop over a range of numbers:
for NUMBER in {1..10}; do
    echo "Processing item $NUMBER of 10"
done

// Loop over files matching a pattern:
for LOGFILE in /var/log/*.log; do
    SIZE=$(du -sh "$LOGFILE" | cut -f1)
    echo "$LOGFILE — $SIZE"
done

// Loop over an array (the most DevOps-friendly pattern):
SERVERS=("web01.prod" "web02.prod" "web03.prod")
VERSION=$1

for SERVER in "${SERVERS[@]}"; do      # "${SERVERS[@]}" = expand all array elements
    echo "--- Deploying to $SERVER ---"
    scp app-${VERSION}.tar.gz deploy@$SERVER:/opt/
    ssh deploy@$SERVER "
        cd /opt/
        tar -xzf app-${VERSION}.tar.gz
        sudo systemctl restart myapp
        sleep 2
        systemctl is-active --quiet myapp && echo 'Service OK' || echo 'Service FAILED'
    "
done
echo "All deployments complete"
```

### While loops — repeat until a condition is met

```bash
#!/bin/bash

// Basic counter loop:
COUNTER=1
while [ $COUNTER -le 5 ]; do
    echo "Iteration $COUNTER"
    COUNTER=$((COUNTER + 1))           # $((expression)) = bash arithmetic
done

// Real DevOps use case — wait for a service to become ready before proceeding:
echo "Waiting for database to start..."
ATTEMPTS=0
MAX_ATTEMPTS=30

while ! pg_isready -h localhost -p 5432 -q; do
    ATTEMPTS=$((ATTEMPTS + 1))
    echo "  Attempt $ATTEMPTS/$MAX_ATTEMPTS — not ready yet"
    sleep 2

    if [ $ATTEMPTS -ge $MAX_ATTEMPTS ]; then
        echo "ERROR: Database did not start after $MAX_ATTEMPTS attempts"
        exit 1                         # Non-zero exit = failure (CI/CD pipeline sees this)
    fi
done

echo "Database is ready — continuing with deployment"
```

### Case statements — cleaner than many if-elif blocks

```bash
#!/bin/bash
ENV=$1                                 # Get environment name from command line argument

case $ENV in
    dev|development)                   # Matches "dev" OR "development"
        DB_HOST="localhost"
        LOG_LEVEL="debug"
        echo "Starting in DEVELOPMENT mode"
        ;;                             # ;; marks the end of each case block

    staging)
        DB_HOST="staging-db.internal"
        LOG_LEVEL="info"
        echo "Starting in STAGING mode"
        ;;

    prod|production)
        DB_HOST="prod-db.internal"
        LOG_LEVEL="warn"
        echo "Starting in PRODUCTION mode"
        ;;

    *)                                 # * = default — matches anything not matched above
        echo "ERROR: Unknown environment '$ENV'"
        echo "Usage: $0 [dev|staging|prod]"
        exit 1
        ;;
esac

export DB_HOST LOG_LEVEL
node server.js
```

### A real production deployment script

This is representative of what real DevOps engineers write. Study each section.

```bash
#!/bin/bash
// deploy.sh — Deploy a new version to all production web servers
// Usage: ./deploy.sh v1.4.2

set -e                                 # Exit immediately if any command fails
set -u                                 # Treat unset variables as errors

VERSION=$1
SERVERS=("web01.prod" "web02.prod" "web03.prod")
DEPLOY_USER="deploy"
APP_DIR="/opt/myapp"
LOG="/var/log/deployments.log"
SSH_KEY="$HOME/.ssh/deploy_key"

// Validate input
if [ -z "$VERSION" ]; then
    echo "ERROR: Version required"
    echo "Usage: $0 v1.4.2"
    exit 1
fi

// Check the archive exists before trying to deploy it
if [ ! -f "app-${VERSION}.tar.gz" ]; then
    echo "ERROR: app-${VERSION}.tar.gz not found"
    exit 1
fi

echo "===== Deploying $VERSION at $(date) =====" | tee -a $LOG

for SERVER in "${SERVERS[@]}"; do
    echo "--- $SERVER ---" | tee -a $LOG

    scp -i $SSH_KEY app-${VERSION}.tar.gz $DEPLOY_USER@$SERVER:/tmp/
    ssh -i $SSH_KEY $DEPLOY_USER@$SERVER "
        cd $APP_DIR
        tar -xzf /tmp/app-${VERSION}.tar.gz
        sudo systemctl restart myapp
        sleep 3
        if systemctl is-active --quiet myapp; then
            echo 'OK: Service running'
        else
            echo 'FAILED: Service not running after restart'
            exit 1
        fi
        rm /tmp/app-${VERSION}.tar.gz
    " | tee -a $LOG
done

echo "===== Deployment complete at $(date) =====" | tee -a $LOG
```

```bash
// Run it:
chmod +x deploy.sh
./deploy.sh v1.4.2
```

---

## Disk and Storage Management

### Understanding your storage

```bash
lsblk                                  # Clean tree view of all disks and partitions
// Example output:
// NAME    SIZE TYPE MOUNTPOINT
// sda      50G disk
// +- sda1  49G part /
// +- sda2   1G part [SWAP]
// sdb     100G disk              <- new empty disk

fdisk -l                               # Detailed view of all disks
df -h                                  # Mounted filesystems and their usage
```

```bash
// Device naming conventions:
// /dev/sda        first disk
// /dev/sda1       first partition on first disk
// /dev/sdb        second disk (one you just added)
// /dev/nvme0n1    NVMe SSD
// /dev/xvda       AWS EC2 virtual disk
```

### Adding and using a new disk

```bash
// Step 1: Partition the new disk
sudo fdisk /dev/sdb
// Inside fdisk: n = new partition, p = primary, 1 = number, Enter for defaults, w = write

// Step 2: Format with a filesystem
sudo mkfs.ext4 /dev/sdb1              # ext4 = standard and reliable
sudo mkfs.xfs /dev/sdb1               # XFS = preferred on RHEL, better for large files

// Step 3: Mount it
sudo mkdir /data
sudo mount /dev/sdb1 /data
df -h /data                           # Verify it is mounted

// Step 4: Make it permanent (survives reboots)
echo '/dev/sdb1  /data  ext4  defaults  0  2' | sudo tee -a /etc/fstab
sudo mount -a                         # Test the fstab entry is valid
```

### LVM — expand storage without downtime

Without LVM, resizing a disk on a live server means hours of downtime. With LVM, you can add storage in minutes while the server is running and serving traffic.

    Physical Disks (PVs)  →  Volume Group (VG)  →  Logical Volumes (LVs)
    /dev/sdb + /dev/sdc       (one big pool)        lv_app, lv_db, lv_logs

```bash
// Initialize disks as Physical Volumes
sudo pvcreate /dev/sdb
sudo pvcreate /dev/sdc
sudo pvs                              # List physical volumes

// Create a Volume Group (pool)
sudo vgcreate data-vg /dev/sdb /dev/sdc
sudo vgs                              # List volume groups

// Carve out Logical Volumes
sudo lvcreate -L 50G -n app-lv data-vg      # 50GB for the app
sudo lvcreate -L 20G -n db-lv data-vg       # 20GB for the database
sudo lvs                                     # List logical volumes

// Format and mount
sudo mkfs.ext4 /dev/data-vg/app-lv
sudo mkdir /opt/app
sudo mount /dev/data-vg/app-lv /opt/app

// The real power — extend while live (zero downtime)
sudo lvextend -L +20G /dev/data-vg/app-lv   # Add 20GB
sudo resize2fs /dev/data-vg/app-lv           # Expand filesystem (ext4)
// For XFS:
sudo xfs_growfs /opt/app                     # XFS resize while mounted
df -h /opt/app                               # Verify new size
```

### Swap space

```bash
free -h                                # Check current RAM and swap usage

// Add a 2GB swap file
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile               # Secure it — only root
sudo mkswap /swapfile                  # Set it up as swap
sudo swapon /swapfile                  # Activate now
free -h                                # Verify it shows 2GB swap

// Make permanent
echo '/swapfile  none  swap  sw  0  0' | sudo tee -a /etc/fstab
```

---

## The Linux Boot Process

Understanding the boot process helps you fix servers that will not start and understand how services initialise.

    1. POWER ON
           ↓
    2. BIOS / UEFI
       Hardware firmware — checks CPU, RAM, storage are working
       Finds the bootloader on disk
           ↓
    3. GRUB (Grand Unified Bootloader)
       Small program that loads the Linux kernel
       The menu you sometimes see when booting
           ↓
    4. Linux Kernel
       Loads into memory
       Detects hardware — CPU, RAM, disks, network cards
       Mounts the root filesystem (/)
       Starts the first process: systemd
           ↓
    5. systemd (PID 1 — the mother of all processes)
       The very first process — every other process is started by it
       Reads /etc/systemd/ configuration
       Starts all services: networking, SSH, nginx, your apps
           ↓
    6. Login prompt
       Server is ready

```bash
dmesg | less                           # Kernel messages during boot
dmesg | grep -i error                  # Any hardware errors during boot?
journalctl -b                          # All logs from current boot
journalctl -b -1                       # Logs from PREVIOUS boot (if server crashed)

systemctl get-default                  # What state does this server boot into?
// Output: multi-user.target (server) or graphical.target (desktop)

sudo systemctl set-default multi-user.target   # Boot to text-only mode

sudo systemctl reboot                  # Graceful reboot
sudo systemctl poweroff                # Graceful shutdown
sudo shutdown -r +10                   # Reboot in 10 minutes (warns logged-in users)
sudo shutdown -c                       # Cancel scheduled shutdown
```

---

## Quick Reference - Commands You Will Use Every Single Day

### Navigation and files

| Command | What it does | Example |
|---|---|---|
| `pwd` | Where am I? | `pwd` |
| `ls -lah` | List all with sizes | `ls -lah /etc` |
| `cd /path` | Go to directory | `cd /var/log` |
| `cd ~` | Go home | `cd ~` |
| `cd -` | Go back to previous dir | `cd -` |
| `cat file` | Show file contents | `cat /etc/hosts` |
| `less file` | Page through big file | `less /var/log/syslog` |
| `tail -f file` | Follow live log | `tail -f /var/log/nginx/access.log` |
| `grep "text" file` | Search in file | `grep -r "error" /var/log/` |
| `find / -name "f"` | Find by name | `find /etc -name "*.conf"` |

### Create, copy, move, delete

| Command | What it does | Example |
|---|---|---|
| `touch file` | Create empty file | `touch app.log` |
| `mkdir -p a/b/c` | Create nested folders | `mkdir -p project/src` |
| `cp -r src/ dst/` | Copy directory | `cp -r app/ backup/` |
| `mv old new` | Move or rename | `mv old.conf new.conf` |
| `rm -rf dir/` | Delete directory | `rm -rf /tmp/old-build/` |
| `ln -s src dst` | Create soft link | `ln -s /opt/node-18/bin/node /usr/bin/node` |

### Permissions

| Command | What it does | Example |
|---|---|---|
| `chmod 755 file` | rwx for owner, rx for others | `chmod 755 deploy.sh` |
| `chmod 644 file` | rw for owner, r for others | `chmod 644 config.txt` |
| `chmod 600 file` | Owner only | `chmod 600 ~/.ssh/id_rsa` |
| `chmod +x file` | Add execute bit | `chmod +x script.sh` |
| `chown u:g file` | Change owner and group | `chown nginx:nginx /var/www` |

### Text processing

| Command | What it does | Example |
|---|---|---|
| `grep -i "err" f` | Case-insensitive search | `grep -i "error" app.log` |
| `grep -r "text" /` | Search all files | `grep -r "DB_PASS" /etc/` |
| `grep -v "DEBUG"` | Exclude matches | `grep -v "DEBUG" app.log` |
| `awk '{print $1}'` | First column | `awk '{print $1}' access.log` |
| `sed -i 's/a/b/g'` | Find and replace | `sed -i 's/localhost/prod-db/g' conf` |
| `sort \| uniq -c` | Count occurrences | `sort ips.txt \| uniq -c \| sort -rn` |
| `wc -l` | Count lines | `grep ERROR app.log \| wc -l` |

### Processes and services

| Command | What it does | Example |
|---|---|---|
| `ps aux \| grep x` | Find process | `ps aux \| grep nginx` |
| `kill -9 PID` | Force kill process | `kill -9 1234` |
| `systemctl status x` | Check service | `systemctl status nginx` |
| `systemctl restart x` | Restart service | `systemctl restart nginx` |
| `systemctl enable x` | Auto-start on boot | `systemctl enable nginx` |
| `journalctl -u x -f` | Follow service logs | `journalctl -u myapp -f` |
| `df -h` | Disk space | `df -h` |
| `free -h` | Memory usage | `free -h` |

### Networking

| Command | What it does | Example |
|---|---|---|
| `ping host` | Test connectivity | `ping google.com` |
| `ssh user@host` | Connect to server | `ssh -i key.pem ec2-user@ip` |
| `scp file u@h:/p` | Upload file | `scp app.tar.gz server:/opt/` |
| `curl url` | HTTP request | `curl -s https://ifconfig.me` |
| `netstat -tulpn` | Open ports | `netstat -tulpn \| grep :80` |
| `dig domain` | DNS lookup | `dig google.com` |

### Packages and system

| Command | What it does | Example |
|---|---|---|
| `apt update` | Refresh package list | `sudo apt update` |
| `apt install pkg` | Install (Ubuntu) | `sudo apt install nginx -y` |
| `yum install pkg` | Install (CentOS) | `sudo yum install nginx` |
| `uptime` | Uptime and load | `uptime` |
| `uname -a` | Kernel and OS info | `uname -a` |
| `lsblk` | Show all disks | `lsblk` |

---

