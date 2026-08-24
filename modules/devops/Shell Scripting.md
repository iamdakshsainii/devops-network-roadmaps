---
title: "Shell Scripting"
slug: "shell-scripting-bash-automation"
tags: "BASH, SHELL-SCRIPTING, AUTOMATION, LINUX, CRON-JOBS, SCRIPT-DEBUGGING"
description: "Learn shell scripting and Bash for DevOps - write production scripts, automate tasks, handle errors, and schedule with cron."
primaryKeyword: "shell scripting"
---

## 1. What is Shell and How Linux Works

When you open a terminal on a Linux machine and type a command, something has to read what you typed, understand it, and tell the operating system what to do. That something is the **shell**.

The shell is a program that sits between you and the operating system. You type human-readable commands into it. It interprets them and passes them to the kernel — the core of the operating system — which actually talks to the hardware.

### Terminal, Shell, and Kernel

These three terms get confused constantly. Here is what each one actually does:

**Terminal** is the window you type into. It is just an interface — it accepts your input and displays output. It cannot understand commands on its own. It passes everything to the shell.

**Shell** is the interpreter. It reads what you type, checks if it is valid, and converts it into instructions the kernel can execute. It is also a programming environment — you can write scripts, use variables, loops, and functions.

**Kernel** is the core of the operating system. It manages memory, processes, files, and hardware. The shell talks to the kernel through system calls. You never interact with the kernel directly.

```
You type a command in the Terminal
          ↓
Shell reads it, validates it, translates it
          ↓
Kernel receives the instruction
          ↓
Hardware executes it
          ↓
Result comes back through the same path
          ↓
Terminal displays the output
```

### Types of Shells

Linux supports multiple shell programs. Each does the same core job but differs in features and syntax.

| Shell | Name | Notes |
|---|---|---|
| `bash` | Bourne Again Shell | Most widely used. Default on most Linux distros and older macOS |
| `zsh` | Z Shell | Bash-compatible with better autocomplete and plugins |
| `sh` | Bourne Shell | Oldest, minimal features. Found on every Unix system |
| `ksh` | Korn Shell | Common in enterprise Unix environments |
| `fish` | Fish Shell | Beginner-friendly, syntax highlighting built in |

To check which shell you are currently using:

```bash
echo $SHELL        # shows default shell (e.g. /bin/bash)
echo $0            # shows current running shell
cat /etc/shells    # lists all shells installed on the system
```

### What is Shell Scripting

A shell script is a plain text file that contains a sequence of shell commands. Instead of typing commands one by one every time, you put them all in a file and run the file. The shell reads and executes them in order.

Shell scripting is used for:
* Automating repetitive tasks (backups, cleanup, deployments)
* System monitoring and health checks
* Processing files and logs
* CI/CD pipeline steps
* Managing cloud infrastructure via CLI

---

## 2. Writing and Running Your First Script

### Creating the File

A shell script is just a text file. You can create it with any text editor. The convention is to use `.sh` as the file extension — it does not make it executable automatically, but it tells anyone reading the directory what the file is.

```bash
nano myscript.sh    # create and open in nano editor
```

### The Shebang Line

The very first line of every shell script should be the **shebang** (also called hashbang). It tells the operating system which interpreter should run this file.

```bash
#!/bin/bash
```

The `#!` is the shebang. `/bin/bash` is the path to the bash interpreter. Without this line, the system may use the wrong shell or fail to run the script.

```bash
#!/bin/bash    # use bash (most common)
#!/bin/sh      # use sh (for portability across systems)
#!/usr/bin/env bash   # find bash wherever it is installed (recommended for portability)
```

### Your First Script

```bash
#!/bin/bash

# This is a comment — ignored during execution
# Comments help explain what the script does

echo "Hello, World!"
echo "Today's date is: $(date)"
echo "Current user: $USER"
echo "Current directory: $PWD"
```

`echo` prints text to the terminal. `$(date)` runs the `date` command and inserts its output. `$USER` and `$PWD` are environment variables that the shell provides automatically.

### Making the Script Executable

When you create a new file, it has no execute permission by default. If you try to run it directly, you will get a "Permission denied" error.

```bash
chmod +x myscript.sh   # give execute permission

# Now you can run it
./myscript.sh           # ./ means "in the current directory"
```

### Three Ways to Run a Script

```bash
./myscript.sh          # run directly (requires execute permission)
bash myscript.sh       # run with bash explicitly (no chmod needed)
source myscript.sh     # run in current shell (variables persist after)
```

The difference with `source`: when you run `./myscript.sh` or `bash myscript.sh`, the script runs in a new child process — variables set inside it disappear when it finishes. When you use `source`, it runs in your current shell session — variables and changes persist.

### Comments

```bash
#!/bin/bash

# This is a single-line comment

echo "This line runs"

# You can comment out a command to disable it temporarily
# echo "This line is disabled"

: '
This is a multi-line comment block.
Everything between the quotes is ignored.
Useful for longer explanations.
'

echo "Done"
```

### Essential Configuration Files

When you open a terminal, your shell reads configuration files to set up your environment — variables, aliases, functions, prompt appearance. Knowing which file does what saves a lot of debugging time.

| File | When it runs | Use for |
|---|---|---|
| `~/.bashrc` | Every new interactive bash shell | Aliases, functions, prompt customization |
| `~/.bash_profile` | Login shells only (SSH, terminal login) | Environment variables like PATH |
| `~/.profile` | Login shells (sh-compatible) | Same as bash_profile but for sh |
| `/etc/profile` | All users, login shells | System-wide settings |
| `/etc/bashrc` | All users, all bash shells | System-wide aliases and functions |

For most daily use, you put your custom settings in `~/.bashrc`:

```bash
# Add to ~/.bashrc

# Custom alias
alias ll='ls -la'
alias k='kubectl'
alias gs='git status'

# Add a directory to PATH
export PATH="$HOME/.local/bin:$PATH"

# Set default editor
export EDITOR="nano"
```

After editing `~/.bashrc`, apply changes without reopening the terminal:

```bash
source ~/.bashrc
```

---

## 3. Variables and User Input

### Declaring Variables

Variables in bash store values you want to reuse. You assign them with `=` and access them with `$`.

```bash
#!/bin/bash

name="Daksh"
age=25
city="Mumbai"

echo "Name: $name"
echo "Age: $age"
echo "City: $city"
```

Important rules for variable names:
* No spaces around the `=` sign — `name = "Daksh"` is wrong, `name="Daksh"` is correct
* Variable names are case-sensitive — `Name` and `name` are different variables
* Names can contain letters, numbers, and underscores
* Names cannot start with a number
* Use lowercase for your own variables to avoid clashing with system variables which are usually uppercase

### Reading User Input

The `read` command waits for the user to type something and stores it in a variable.

```bash
#!/bin/bash

echo "Enter your name:"
read username

echo "Hello, $username!"

# Read with a prompt on the same line
read -p "Enter your age: " age
echo "You are $age years old"

# Read a password (input hidden, not shown on screen)
read -sp "Enter your password: " password
echo ""   # newline after hidden input
echo "Password stored (not shown)"

# Read with a timeout — continue after 5 seconds if no input
read -t 5 -p "Quick! Enter something (5 seconds): " answer
```

### Types of Variables

**Local variables** — exist only in the current script or function

```bash
#!/bin/bash
myvar="hello"
echo $myvar    # works fine here
```

**Environment variables** — available to the current shell and all child processes. You export them.

```bash
export DB_HOST="localhost"
export DB_PORT="5432"

# Now any command or script you run from here can see these
./myapp.sh   # myapp.sh can access DB_HOST and DB_PORT
```

**Shell variables** — predefined by the shell itself. Always available.

```bash
echo $HOME       # home directory of current user
echo $USER       # current logged in username
echo $PATH       # directories to search for commands
echo $PWD        # current working directory
echo $SHELL      # current shell
echo $HOSTNAME   # machine hostname
echo $BASH_VERSION  # bash version
```

**Constant variables** — variables whose value should not change. Use `readonly`.

```bash
readonly MAX_RETRIES=3
readonly APP_NAME="my-app"

MAX_RETRIES=5   # this will fail — cannot change a readonly variable
```

### Command Substitution

You can store the output of a command in a variable.

```bash
#!/bin/bash

# Two equivalent syntaxes — $() is preferred
current_date=$(date)
current_date_old=`date`   # older backtick syntax, avoid this

files=$(ls /etc)
hostname=$(hostname)
free_memory=$(free -m | awk 'NR==2{print $4}')

echo "Date: $current_date"
echo "Hostname: $hostname"
echo "Free memory: ${free_memory}MB"
```

### Variable Scope — Local vs Global in Functions

In bash, variables declared anywhere in a script (even inside a function) are **global by default**. To make a variable local to a function, use the `local` keyword.

```bash
#!/bin/bash

name="global name"   # global variable

myfunction() {
    local name="local name"   # only exists inside this function
    echo "Inside function: $name"
}

myfunction
echo "Outside function: $name"   # still "global name"
```

Output:
```
Inside function: local name
Outside function: global name
```

Without `local`, any variable changed inside a function changes the global version — which causes hard-to-find bugs in longer scripts.

---

## 4. Operators and Arithmetic

### Arithmetic Operations

Bash treats everything as a string by default. To do math, you need to tell it explicitly that you want arithmetic.

```bash
#!/bin/bash

a=10
b=3

# Method 1: $(( )) — recommended
echo $((a + b))    # 13
echo $((a - b))    # 7
echo $((a * b))    # 30
echo $((a / b))    # 3 (integer division — no decimals)
echo $((a % b))    # 1 (remainder/modulo)
echo $((a ** b))   # 1000 (exponentiation)

# Store result in variable
result=$((a * b))
echo "Result: $result"

# Method 2: expr (older, still works)
result=$(expr $a + $b)
echo $result
```

#### Increment and Decrement

```bash
count=0

count=$((count + 1))    # increment
((count++))              # shorthand increment
((count--))              # shorthand decrement
((count += 5))           # add 5

echo $count
```

#### Floating Point — Use bc

Bash cannot do decimal math natively. Use `bc` (basic calculator):

```bash
result=$(echo "scale=2; 10 / 3" | bc)
echo $result    # 3.33

pi=$(echo "scale=5; 22 / 7" | bc)
echo $pi        # 3.14285
```

`scale=2` sets 2 decimal places.

### Comparison Operators

Used inside `if` statements to compare values.

#### Numeric Comparisons

| Operator | Meaning | Example |
|---|---|---|
| `-eq` | Equal to | `[ $a -eq $b ]` |
| `-ne` | Not equal to | `[ $a -ne $b ]` |
| `-gt` | Greater than | `[ $a -gt $b ]` |
| `-ge` | Greater than or equal | `[ $a -ge $b ]` |
| `-lt` | Less than | `[ $a -lt $b ]` |
| `-le` | Less than or equal | `[ $a -le $b ]` |

#### String Comparisons

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal | `[ "$a" == "$b" ]` |
| `!=` | Not equal | `[ "$a" != "$b" ]` |
| `-z` | Empty string | `[ -z "$a" ]` |
| `-n` | Not empty string | `[ -n "$a" ]` |

#### File Test Operators

These are very commonly used in DevOps scripts:

| Operator | Meaning |
|---|---|
| `-f file` | File exists and is a regular file |
| `-d dir` | Directory exists |
| `-e path` | File or directory exists |
| `-r file` | File is readable |
| `-w file` | File is writable |
| `-x file` | File is executable |
| `-s file` | File exists and is not empty |

```bash
if [ -f "/etc/nginx/nginx.conf" ]; then
    echo "Nginx config exists"
fi

if [ -d "/var/log" ]; then
    echo "Log directory exists"
fi
```

### Logical Operators

```bash
# AND — both conditions must be true
if [ $age -ge 18 ] && [ $age -le 60 ]; then
    echo "Working age"
fi

# OR — at least one condition must be true
if [ $status -eq 0 ] || [ $status -eq 1 ]; then
    echo "Status is acceptable"
fi

# NOT — reverse the condition
if ! [ -f "/tmp/lockfile" ]; then
    echo "No lockfile found, safe to proceed"
fi
```

---

## 5. Conditional Statements

### If-Else

The most fundamental decision-making structure. The script runs one block of code if a condition is true, and a different block if it is false.

```bash
#!/bin/bash

read -p "Enter a number: " num

if [ $num -gt 0 ]; then
    echo "$num is positive"
elif [ $num -lt 0 ]; then
    echo "$num is negative"
else
    echo "The number is zero"
fi
```

The structure:
* `if` starts the condition
* `then` runs if the condition is true
* `elif` adds another condition to check if the first was false
* `else` runs if none of the conditions were true
* `fi` closes the if block (it is `if` backwards)

#### Real DevOps Example — Check if a Service is Running

```bash
#!/bin/bash

SERVICE="nginx"

if systemctl is-active --quiet $SERVICE; then
    echo "$SERVICE is running"
else
    echo "$SERVICE is not running — attempting to start"
    systemctl start $SERVICE

    if systemctl is-active --quiet $SERVICE; then
        echo "$SERVICE started successfully"
    else
        echo "Failed to start $SERVICE — check logs"
        exit 1
    fi
fi
```

#### Checking Exit Status

Every command in Linux returns an exit code when it finishes. `0` means success. Any non-zero value means failure.

```bash
#!/bin/bash

ping -c 1 google.com > /dev/null 2>&1

if [ $? -eq 0 ]; then
    echo "Internet connection is working"
else
    echo "No internet connection"
fi

# $? holds the exit code of the last command
```

### Case Statement

When you have many possible values for one variable, `case` is cleaner than a chain of `elif` statements.

```bash
#!/bin/bash

read -p "Enter day (1-7): " day

case $day in
    1) echo "Monday" ;;
    2) echo "Tuesday" ;;
    3) echo "Wednesday" ;;
    4) echo "Thursday" ;;
    5) echo "Friday" ;;
    6) echo "Saturday" ;;
    7) echo "Sunday" ;;
    *) echo "Invalid day — enter 1 to 7" ;;
esac
```

`*)` is the default case — it matches anything not matched above. `esac` closes the case block (case backwards).

#### Case with Patterns

```bash
#!/bin/bash

read -p "Enter environment (dev/staging/prod): " env

case $env in
    dev|development)
        echo "Deploying to development server"
        SERVER="dev.company.com"
        ;;
    staging|stage)
        echo "Deploying to staging server"
        SERVER="staging.company.com"
        ;;
    prod|production)
        echo "Deploying to PRODUCTION"
        SERVER="prod.company.com"
        ;;
    *)
        echo "Unknown environment: $env"
        exit 1
        ;;
esac

echo "Target server: $SERVER"
```

---

## 6. Loops

Loops let you repeat a block of commands multiple times — either a fixed number of times, or until a condition changes.

### For Loop

Iterates over a list of items.

```bash
#!/bin/bash

# Loop over a list of values
for color in red green blue yellow; do
    echo "Color: $color"
done

# Loop over a range of numbers
for i in {1..5}; do
    echo "Count: $i"
done

# Loop with step — {start..end..step}
for i in {0..20..5}; do
    echo $i   # 0 5 10 15 20
done

# C-style for loop (like most programming languages)
for ((i=1; i<=5; i++)); do
    echo "Iteration: $i"
done
```

#### Loop Over Files

```bash
#!/bin/bash

# Process every .log file in /var/log
for logfile in /var/log/*.log; do
    echo "Processing: $logfile"
    wc -l "$logfile"   # count lines in each file
done

# Loop over output of a command
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "User: $user"
done
```

#### For Loop to Read Values from a File

```bash
#!/bin/bash

# servers.txt contains one server hostname per line
while IFS= read -r server; do
    echo "Checking $server..."
    ping -c 1 "$server" > /dev/null 2>&1
    if [ $? -eq 0 ]; then
        echo "$server is reachable"
    else
        echo "$server is DOWN"
    fi
done < servers.txt
```

### While Loop

Runs as long as a condition is true. Use when you do not know in advance how many times to loop.

```bash
#!/bin/bash

count=1

while [ $count -le 5 ]; do
    echo "Count is: $count"
    ((count++))
done
```

#### While Loop Reading a File Line by Line

```bash
#!/bin/bash

while IFS= read -r line; do
    echo "Line: $line"
done < /etc/hosts
```

`IFS=` prevents leading/trailing whitespace from being stripped. `-r` prevents backslash processing. This is the correct and safe way to read files line by line.

#### While Loop for Retry Logic

```bash
#!/bin/bash

MAX_RETRIES=5
attempt=1

while [ $attempt -le $MAX_RETRIES ]; do
    echo "Attempt $attempt of $MAX_RETRIES..."

    curl -s https://api.example.com/health > /dev/null

    if [ $? -eq 0 ]; then
        echo "Service is up!"
        break   # exit the loop
    fi

    echo "Service not ready, waiting 10 seconds..."
    sleep 10
    ((attempt++))
done

if [ $attempt -gt $MAX_RETRIES ]; then
    echo "Service failed to respond after $MAX_RETRIES attempts"
    exit 1
fi
```

### Until Loop

Opposite of while — runs until a condition becomes true (runs while it is false).

```bash
#!/bin/bash

count=1

until [ $count -gt 5 ]; do
    echo "Count: $count"
    ((count++))
done
```

Not used as often as while, but useful when the logic reads more naturally as "until X happens, keep doing Y."

### Infinite Loop

Sometimes you genuinely want something to run forever — like a monitoring daemon.

```bash
#!/bin/bash

while true; do
    echo "Checking disk usage..."
    df -h | grep -E '([89][0-9]|100)%'   # alert if any disk is over 80% full

    sleep 60   # check every 60 seconds
done
```

### Break and Continue

`break` exits the loop immediately. `continue` skips the rest of the current iteration and jumps to the next one.

```bash
#!/bin/bash

for i in {1..10}; do
    if [ $i -eq 3 ]; then
        continue   # skip 3
    fi

    if [ $i -eq 7 ]; then
        break      # stop at 7
    fi

    echo $i
done
# Output: 1 2 4 5 6
```

---

## 7. Functions and Arguments

### Writing Functions

A function is a named block of reusable commands. Instead of writing the same logic in multiple places, you define it once and call it by name.

```bash
#!/bin/bash

# Define the function first, then call it
greet() {
    echo "Hello from the greet function!"
    echo "Current time: $(date +%H:%M)"
}

# Call the function
greet
greet   # call it again — runs the same code
```

Functions must be defined before they are called. The shell reads the script top to bottom.

### Functions with Arguments

Arguments are passed when calling the function and accessed inside using `$1`, `$2`, etc.

```bash
#!/bin/bash

deploy() {
    local app_name=$1
    local environment=$2
    local version=$3

    echo "Deploying $app_name version $version to $environment"
    echo "Starting deployment at $(date)"

    # ... actual deploy commands here

    echo "Deployment complete"
}

# Call with arguments
deploy "my-api" "production" "2.1.0"
deploy "frontend" "staging" "1.5.3"
```

Inside the function:
* `$1` — first argument
* `$2` — second argument
* `$3` — third argument
* `$@` — all arguments as a list
* `$#` — count of arguments passed

### Return Values

Bash functions cannot return strings directly. The `return` keyword only returns a numeric exit code (0-255). To return actual data, use `echo` inside the function and capture it with command substitution.

```bash
#!/bin/bash

# Return an exit code (0 = success, non-zero = failure)
check_file() {
    if [ -f "$1" ]; then
        return 0   # success
    else
        return 1   # failure
    fi
}

check_file "/etc/hosts"
if [ $? -eq 0 ]; then
    echo "File exists"
fi

# Return a value by echoing it
get_timestamp() {
    echo $(date +%Y%m%d_%H%M%S)
}

timestamp=$(get_timestamp)
echo "Timestamp: $timestamp"   # e.g. 20260329_143022
```

### Passing Arguments to the Script Itself

When you run a script, you can pass arguments on the command line. These are accessed inside the script with positional parameters.

```bash
#!/bin/bash
# Usage: ./deploy.sh my-app production 2.0.0

echo "Script name: $0"        # name of the script
echo "First argument: $1"     # my-app
echo "Second argument: $2"    # production
echo "Third argument: $3"     # 2.0.0
echo "All arguments: $@"      # my-app production 2.0.0
echo "Argument count: $#"     # 3

# Validate that required arguments were passed
if [ $# -lt 2 ]; then
    echo "Usage: $0 <app-name> <environment>"
    exit 1
fi

APP=$1
ENV=$2

echo "Deploying $APP to $ENV"
```

Run it as:
```bash
./deploy.sh my-app production
```

### Special Variables

| Variable | What it holds |
|---|---|
| `$0` | Script name |
| `$1` to `$9` | Positional arguments |
| `${10}` onwards | Arguments beyond 9 (need braces) |
| `$#` | Number of arguments |
| `$@` | All arguments as separate strings |
| `$*` | All arguments as one string |
| `$?` | Exit code of last command |
| `$$` | PID of current script/shell |
| `$!` | PID of last background job |

---

## 8. Arrays

Arrays let you store multiple values in a single variable — useful for managing lists of servers, files, environments, or any collection of items.

### Creating and Accessing Arrays

```bash
#!/bin/bash

# Declare an array
servers=("web01" "web02" "web03" "db01")

# Access individual elements (index starts at 0)
echo ${servers[0]}    # web01
echo ${servers[1]}    # web02
echo ${servers[3]}    # db01

# Access all elements
echo ${servers[@]}    # web01 web02 web03 db01

# Get the length of the array
echo ${#servers[@]}   # 4

# Get all indexes
echo ${!servers[@]}   # 0 1 2 3
```

### Adding and Removing Elements

```bash
#!/bin/bash

environments=("dev" "staging")

# Add an element
environments+=("production")
echo ${environments[@]}   # dev staging production

# Remove an element by index (sets it to empty, does not re-index)
unset environments[1]
echo ${environments[@]}   # dev production

# Update an element
environments[0]="development"
echo ${environments[@]}   # development production
```

### Looping Over Arrays

```bash
#!/bin/bash

servers=("web01.company.com" "web02.company.com" "db01.company.com")

# Loop through all elements
for server in "${servers[@]}"; do
    echo "Pinging $server..."
    ping -c 1 "$server" > /dev/null 2>&1
    if [ $? -eq 0 ]; then
        echo "$server is UP"
    else
        echo "$server is DOWN"
    fi
done

# Loop with index
for i in "${!servers[@]}"; do
    echo "Server $i: ${servers[$i]}"
done
```

### Practical Array Example — Deploy to Multiple Servers

```bash
#!/bin/bash

SERVERS=("10.0.0.1" "10.0.0.2" "10.0.0.3")
APP_VERSION="2.1.0"
FAILED=()

for server in "${SERVERS[@]}"; do
    echo "Deploying version $APP_VERSION to $server..."

    ssh ubuntu@$server "docker pull myapp:$APP_VERSION && docker restart myapp"

    if [ $? -eq 0 ]; then
        echo "$server: deployment successful"
    else
        echo "$server: deployment FAILED"
        FAILED+=("$server")
    fi
done

if [ ${#FAILED[@]} -gt 0 ]; then
    echo ""
    echo "The following servers failed:"
    for s in "${FAILED[@]}"; do
        echo "  - $s"
    done
    exit 1
else
    echo "All servers deployed successfully"
fi
```

---

## 9. Useful Shell Concepts

### Input and Output Redirection

By default, commands read from the keyboard (standard input) and write to the screen (standard output). Redirection lets you change where input comes from and where output goes.

```bash
# Standard output → file (overwrite)
echo "Hello" > output.txt

# Standard output → file (append, do not overwrite)
echo "Another line" >> output.txt

# Standard error → file
ls /nonexistent 2> errors.txt

# Both stdout and stderr → same file
./deploy.sh > deploy.log 2>&1

# Input from file (instead of keyboard)
while read line; do
    echo $line
done < myfile.txt

# Discard all output (send to the black hole)
./noisy_script.sh > /dev/null 2>&1
```

`/dev/null` is a special file that discards everything written to it. When you redirect to `/dev/null`, the output vanishes silently. Useful for suppressing noisy command output.

### Pipe — Connecting Commands

The pipe `|` sends the output of one command as the input of the next. This is one of the most powerful features of the shell.

```bash
# Count lines in a file
cat /etc/passwd | wc -l

# Find all running processes containing "nginx"
ps aux | grep nginx

# Show the 5 largest files in current directory
ls -lS | head -5

# Show disk usage sorted by size
du -sh /* 2>/dev/null | sort -rh | head -10

# Chain multiple pipes
cat access.log | grep "404" | awk '{print $1}' | sort | uniq -c | sort -rn | head -10
```

### BASH Variables

Some special bash variables are useful in DevOps scripts:

```bash
echo $BASH_VERSION     # version of bash running
echo $LINENO           # current line number in the script (useful for debugging)
echo $RANDOM           # random number between 0 and 32767
echo $SECONDS          # number of seconds since shell started
echo $IFS              # internal field separator (default: space, tab, newline)

# PIPESTATUS — exit codes of all commands in a pipeline
ls /tmp | grep "something" | wc -l
echo ${PIPESTATUS[@]}   # exit code of each command in the pipeline
```

### String Operations

```bash
#!/bin/bash

str="Hello, DevOps Engineer"

# Length of string
echo ${#str}                    # 22

# Substring — ${var:start:length}
echo ${str:7:6}                 # DevOps

# Replace first occurrence
echo ${str/DevOps/Cloud}        # Hello, Cloud Engineer

# Replace all occurrences
sentence="the cat sat on the mat"
echo ${sentence//the/a}         # a cat sat on a mat

# Convert to uppercase
echo ${str^^}                   # HELLO, DEVOPS ENGINEER

# Convert to lowercase
echo ${str,,}                   # hello, devops engineer

# Remove prefix (shortest match)
filename="deploy_prod_2026.sh"
echo ${filename#deploy_}        # prod_2026.sh

# Remove suffix
echo ${filename%.sh}            # deploy_prod_2026

# Split string — change IFS
SERVERS="web01,web02,web03"
IFS=',' read -ra server_array <<< "$SERVERS"
for s in "${server_array[@]}"; do
    echo $s
done
```

### Exit Codes and Error Handling

Every command returns an exit code. `0` means success. Anything else means something went wrong. Good scripts check these.

```bash
#!/bin/bash

# Exit immediately if any command fails
set -e

# Exit on undefined variable
set -u

# Show a trace of commands as they execute (for debugging)
set -x

# Combine all three — common at top of production scripts
set -euo pipefail

# pipefail: if any command in a pipe fails, the whole pipe fails
# Without it: ls /nonexistent | wc -l returns 0 (success) even though ls failed
```

```bash
#!/bin/bash
set -euo pipefail

# Trap — run a function when the script exits or receives a signal
cleanup() {
    echo "Script exited. Cleaning up temporary files..."
    rm -f /tmp/deploy_lock
}
trap cleanup EXIT    # runs cleanup() when script exits for any reason
trap cleanup INT     # also runs on Ctrl+C

echo "Starting deployment..."
touch /tmp/deploy_lock

# ... rest of script ...
```

---

## 10. Text Processing — grep, sed, awk

These three tools are the most powerful text processing utilities in Linux. Every DevOps engineer uses them daily — for parsing logs, extracting data, and transforming files.

### grep — Search for Patterns

`grep` searches files or input for lines matching a pattern.

```bash
# Basic search
grep "error" /var/log/syslog

# Case-insensitive search
grep -i "ERROR" /var/log/syslog

# Show line numbers
grep -n "nginx" /etc/hosts

# Invert — show lines that do NOT match
grep -v "^#" /etc/hosts     # exclude comment lines

# Count matching lines
grep -c "404" access.log

# Recursive search in directory
grep -r "DB_PASSWORD" /etc/   # search for hardcoded passwords

# Show context — N lines before and after the match
grep -A 2 -B 2 "ERROR" app.log    # 2 lines after (-A) and before (-B)

# Extended regex — use | for OR, + for one or more
grep -E "ERROR|WARN|CRITICAL" app.log

# Search multiple files and show filename
grep -l "failed" /var/log/*.log   # list which files contain "failed"
```

### sed — Stream Editor

`sed` processes text line by line — substitute, delete, insert, extract.

```bash
# Substitute — replace text
sed 's/old/new/' file.txt          # replace first occurrence per line
sed 's/old/new/g' file.txt         # replace ALL occurrences (g = global)
sed 's/old/new/gi' file.txt        # case-insensitive replace

# Edit file in-place (saves changes back to file)
sed -i 's/DEBUG/INFO/g' config.txt

# Delete lines matching a pattern
sed '/^#/d' config.txt             # delete comment lines
sed '/^$/d' config.txt             # delete blank lines

# Print specific lines
sed -n '5,10p' file.txt            # print lines 5 to 10

# Replace with variable
old_version="1.0"
new_version="2.0"
sed -i "s/$old_version/$new_version/g" config.yaml

# Real DevOps use: update image tag in a yaml file
IMAGE_TAG="v2.1.0"
sed -i "s/image: myapp:.*/image: myapp:$IMAGE_TAG/" deployment.yaml
```

### awk — Data Extraction and Reporting

`awk` processes text column by column. Think of it as a programmable way to work with structured text.

```bash
# Print specific columns (fields)
# $1 = first column, $2 = second, $NF = last column
awk '{print $1}' file.txt           # print first column
awk '{print $1, $3}' file.txt       # print first and third columns
awk '{print $NF}' file.txt          # print last column

# Default field separator is whitespace. Change it with -F
awk -F: '{print $1}' /etc/passwd    # print usernames (colon-separated)
awk -F, '{print $2}' data.csv       # print second column of CSV

# Add a condition
awk '$3 > 80 {print $1, $3}' cpu.log   # lines where column 3 > 80

# Print line count
awk 'END {print NR}' file.txt       # NR = number of records (lines)

# Sum a column
awk '{sum += $2} END {print "Total:", sum}' data.txt

# Practical: find top 5 IPs hitting your web server
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5

# Practical: check free memory
free -m | awk 'NR==2{print "Free memory:", $4, "MB"}'

# Practical: extract IPs from a log file
awk '{match($0, /[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/, ip); print ip[0]}' app.log | sort -u
```

---

## 11. Process and Job Management

### Checking Running Processes

```bash
# List all running processes
ps aux

# Find a specific process
ps aux | grep nginx

# Tree view of processes
pstree

# Real-time process monitor
top
htop   # better version — may need to install
```

### Killing Processes

```bash
# Kill by process ID
kill 1234          # sends SIGTERM (polite — asks process to stop)
kill -9 1234       # sends SIGKILL (force kill — no cleanup)

# Kill by process name
killall nginx      # kills all processes named nginx
pkill -f "python app.py"   # kill by matching command line

# Find PID and kill in one line
kill $(pgrep nginx)
```

### Background Jobs

```bash
# Run a command in the background with &
./long_running_script.sh &

# See background jobs
jobs

# Bring background job to foreground
fg %1    # bring job 1 to foreground
fg %2    # bring job 2 to foreground

# Send foreground job to background
# First press Ctrl+Z to pause it, then:
bg %1

# Keep a job running after you log out
nohup ./my_script.sh > output.log 2>&1 &
echo "Job PID: $!"   # $! is PID of last background job
```

`nohup` prevents the process from stopping when you close the terminal or log out of SSH. Combined with `&`, the process runs in the background and keeps running even after your session ends.

### Wait for Background Jobs

```bash
#!/bin/bash

# Run multiple tasks in parallel
deploy_service "service-a" &
deploy_service "service-b" &
deploy_service "service-c" &

# Wait for all background jobs to finish
wait

echo "All services deployed"
```

---

## 12. Scheduling with Cron

### What is Cron

Cron is the Linux job scheduler. It runs commands or scripts automatically at specified times — every minute, daily, weekly, on specific days, or any schedule you define.

### The Crontab

Each user has their own crontab file — a list of scheduled jobs. Edit it with:

```bash
crontab -e    # edit your crontab
crontab -l    # list your current jobs
crontab -r    # delete all your cron jobs (careful!)
```

### Cron Syntax

```
* * * * * command_to_run
│ │ │ │ │
│ │ │ │ └── Day of week (0-7, Sunday is both 0 and 7)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)

* means "every"
```

### Common Cron Examples

```bash
# Run every minute
* * * * * /path/to/script.sh

# Run every day at midnight
0 0 * * * /scripts/backup.sh

# Run every day at 6 AM
0 6 * * * /scripts/morning_report.sh

# Run every Monday at 9 AM
0 9 * * 1 /scripts/weekly_cleanup.sh

# Run every 15 minutes
*/15 * * * * /scripts/health_check.sh

# Run at 8 AM and 6 PM every weekday
0 8,18 * * 1-5 /scripts/deploy_check.sh

# Run on the 1st of every month at midnight
0 0 1 * * /scripts/monthly_report.sh

# Run every hour
0 * * * * /scripts/log_rotate.sh
```

### Always Redirect Cron Output

Cron runs in a minimal environment without a terminal. If your script has any output and you do not redirect it, cron will try to email it (which usually does not work). Always redirect.

```bash
# In your crontab:
0 6 * * * /scripts/backup.sh >> /var/log/backup.log 2>&1
```

### The AT Command — One-Time Scheduling

For running a command once at a specific future time (not recurring):

```bash
# Run at 3 PM today
echo "/scripts/deploy.sh" | at 15:00

# Run at 3 PM tomorrow
echo "/scripts/deploy.sh" | at 15:00 tomorrow

# Run in 5 minutes
echo "systemctl restart nginx" | at now + 5 minutes

# View scheduled jobs
atq

# Remove a scheduled job (by job number from atq)
atrm 3
```

---

## 13. Logging and Debugging

### Logging in Scripts

Good scripts write logs. This makes it easy to know what happened when a script ran at 3 AM.

```bash
#!/bin/bash

LOG_FILE="/var/log/myapp/deploy.log"
mkdir -p $(dirname $LOG_FILE)

# Simple log function
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

log "INFO: Starting deployment"
log "INFO: Deploying version $VERSION"

# Do deployment
if deploy_app; then
    log "INFO: Deployment successful"
else
    log "ERROR: Deployment failed — check $LOG_FILE for details"
    exit 1
fi
```

`tee -a` writes to both the terminal and the log file at the same time. `-a` appends rather than overwriting.

### Log Levels

```bash
#!/bin/bash

LOG_FILE="/var/log/myscript.log"

log_info()    { echo "[$(date +%H:%M:%S)] [INFO]    $*" | tee -a $LOG_FILE; }
log_warn()    { echo "[$(date +%H:%M:%S)] [WARNING] $*" | tee -a $LOG_FILE >&2; }
log_error()   { echo "[$(date +%H:%M:%S)] [ERROR]   $*" | tee -a $LOG_FILE >&2; }

log_info "Script started"
log_warn "Config file missing, using defaults"
log_error "Cannot connect to database"
```

### Debugging Techniques

```bash
#!/bin/bash

# Method 1: set -x traces every command before it runs
set -x
name="Daksh"
echo "Hello $name"
set +x   # turn off trace

# Method 2: run the entire script in trace mode
bash -x myscript.sh

# Method 3: verbose mode — prints each line as it is read
bash -v myscript.sh

# Method 4: dry run check without executing
bash -n myscript.sh   # syntax check only — does not run
```

With `set -x`, every command is printed with a `+` prefix before it runs:

```
+ name=Daksh
+ echo 'Hello Daksh'
Hello Daksh
```

This makes it obvious exactly what the script is doing and in what order — invaluable when something is not working as expected.

### Common Debugging Tips

```bash
# Check if a variable has the value you expect
echo "DEBUG: value of var is '$var'"

# Print the line number when something fails
set -eE
trap 'echo "Error on line $LINENO"' ERR

# Check exit code after each critical step
some_command
echo "Exit code: $?"

# Temporarily add set -x around a specific block
set -x
# ... the section you're debugging ...
set +x
```

---

## 14. API Integration with curl

`curl` is a command-line tool for making HTTP requests. In shell scripts, it is used to call REST APIs, check health endpoints, send alerts, and interact with cloud services.

### Basic curl Usage

```bash
# GET request — fetch a URL
curl https://api.example.com/data

# GET with output saved to file
curl -o response.json https://api.example.com/data

# Silent mode — no progress bar
curl -s https://api.example.com/health

# Show HTTP status code only
curl -s -o /dev/null -w "%{http_code}" https://api.example.com/health
```

### GET Request with Headers

```bash
#!/bin/bash

API_KEY="your-api-key-here"
BASE_URL="https://api.example.com"

response=$(curl -s \
    -H "Authorization: Bearer $API_KEY" \
    -H "Content-Type: application/json" \
    "$BASE_URL/users")

echo $response
```

### POST Request — Send Data

```bash
#!/bin/bash

# POST with JSON body
curl -s -X POST \
    -H "Content-Type: application/json" \
    -d '{"username": "admin", "password": "secret"}' \
    https://api.example.com/login

# POST with variable data
user="daksh"
email="daksh@example.com"

curl -s -X POST \
    -H "Content-Type: application/json" \
    -d "{\"name\": \"$user\", \"email\": \"$email\"}" \
    https://api.example.com/users
```

### Checking HTTP Status and Handling Errors

```bash
#!/bin/bash

URL="https://api.example.com/health"

http_code=$(curl -s -o /dev/null -w "%{http_code}" "$URL")

if [ "$http_code" -eq 200 ]; then
    echo "Service is healthy"
elif [ "$http_code" -eq 503 ]; then
    echo "Service is unavailable"
    exit 1
else
    echo "Unexpected response: $http_code"
    exit 1
fi
```

### Sending Slack Alerts from a Script

```bash
#!/bin/bash

SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

send_slack_alert() {
    local message=$1

    curl -s -X POST \
        -H "Content-Type: application/json" \
        -d "{\"text\": \"$message\"}" \
        "$SLACK_WEBHOOK" > /dev/null

    echo "Alert sent: $message"
}

# Usage
send_slack_alert "Deployment complete: myapp v2.1.0 is live on production"
send_slack_alert "ALERT: Disk usage on web01 is above 90%"
```

### Parsing JSON Response with jq

`curl` gives you JSON. `jq` helps you extract specific fields.

```bash
# Install jq
apt-get install jq   # Ubuntu/Debian
yum install jq       # CentOS/RHEL

response=$(curl -s https://api.github.com/repos/torvalds/linux)

# Extract specific fields
echo $response | jq '.name'
echo $response | jq '.stargazers_count'
echo $response | jq '.open_issues_count'

# Practical: get current public IP
my_ip=$(curl -s https://ipinfo.io/json | jq -r '.ip')
echo "Public IP: $my_ip"
```

---

## 15. Storage and Disk Commands

These commands are used in scripts that monitor disk usage, clean up old files, and manage storage.

### df — Disk Free Space

`df` shows how much space is used and available on each mounted filesystem.

```bash
df -h                  # human-readable sizes (GB, MB)
df -h /var/log         # show space for specific directory
df -h --total          # include a total line at the bottom

# In a script — check if disk usage is above 80%
disk_usage=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')
if [ $disk_usage -gt 80 ]; then
    echo "WARNING: Root disk is ${disk_usage}% full"
fi
```

### du — Disk Usage of Files and Directories

`du` shows how much disk space files and directories are using.

```bash
du -sh /var/log           # total size of /var/log
du -sh /var/log/*         # size of each item inside /var/log
du -sh * | sort -rh       # list all items sorted by size (largest first)
du -h --max-depth=1 /var  # one level deep in /var

# Find the top 10 largest directories
du -sh /* 2>/dev/null | sort -rh | head -10

# Find files larger than 100MB
find / -type f -size +100M -exec du -sh {} \; 2>/dev/null
```

### lsblk — Block Storage Devices

`lsblk` shows all storage devices and their mount points — disks, partitions, and how they are organized.

```bash
lsblk                  # list all block devices
lsblk -f               # include filesystem type and UUID
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT   # specific columns

# Useful for seeing disk layout on a new server
lsblk
# Output:
# NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
# sda       8:0    0   50G  0 disk
# ├─sda1    8:1    0   49G  0 part /
# └─sda2    8:2    0    1G  0 part [SWAP]
```

### Practical Disk Monitoring Script

```bash
#!/bin/bash

THRESHOLD=85
LOG="/var/log/disk_monitor.log"
SLACK_WEBHOOK="${SLACK_WEBHOOK_URL}"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> $LOG
}

check_disk() {
    df -h | awk 'NR>1' | while read line; do
        usage=$(echo $line | awk '{print $5}' | tr -d '%')
        mount=$(echo $line | awk '{print $6}')

        if [ -n "$usage" ] && [ "$usage" -gt "$THRESHOLD" ]; then
            message="DISK ALERT: $mount is ${usage}% full on $(hostname)"
            log "$message"

            if [ -n "$SLACK_WEBHOOK" ]; then
                curl -s -X POST \
                    -H "Content-Type: application/json" \
                    -d "{\"text\": \"$message\"}" \
                    "$SLACK_WEBHOOK" > /dev/null
            fi
        fi
    done
}

log "Starting disk check"
check_disk
log "Disk check complete"
```

---

## 16. Real-World Projects

### Project 1 — Monitor Free RAM and Alert

```bash
#!/bin/bash
# Monitor free memory and alert when below threshold
# Cron: */5 * * * * /scripts/ram_monitor.sh

THRESHOLD=500     # alert if less than 500MB free
LOG="/var/log/ram_monitor.log"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> $LOG
}

free_ram=$(free -m | awk 'NR==2{print $4}')
total_ram=$(free -m | awk 'NR==2{print $2}')
used_percent=$(free | awk 'NR==2{printf "%.0f", $3/$2*100}')

log "RAM check: ${free_ram}MB free of ${total_ram}MB total (${used_percent}% used)"

if [ $free_ram -lt $THRESHOLD ]; then
    log "WARNING: Low memory — ${free_ram}MB free"
    echo "LOW MEMORY ALERT on $(hostname): ${free_ram}MB free" | \
        mail -s "Memory Alert" admin@company.com
fi
```

### Project 2 — Disk Space Monitor with Email Alert

```bash
#!/bin/bash
# Monitor disk space across all mounts
# Cron: 0 * * * * /scripts/disk_monitor.sh

THRESHOLD=90
ADMIN_EMAIL="admin@company.com"
HOSTNAME=$(hostname)

alert_sent=0

df -h | awk 'NR>1 && $5~/[0-9]/' | while read fs size used avail use mount; do
    usage=${use%%%}   # strip the % sign

    if [ $usage -ge $THRESHOLD ]; then
        message="DISK ALERT on $HOSTNAME: $mount is ${usage}% full ($used used of $size)"
        echo "$message" | mail -s "Disk Alert: $HOSTNAME" $ADMIN_EMAIL
        echo "[$(date)] $message" >> /var/log/disk_alerts.log
    fi
done
```

### Project 3 — Archive Older Log Files

```bash
#!/bin/bash
# Archive log files older than 30 days
# Cron: 0 2 * * * /scripts/archive_logs.sh

LOG_DIR="/var/log/myapp"
ARCHIVE_DIR="/backup/logs"
DAYS=30

mkdir -p $ARCHIVE_DIR

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

log "Starting log archival — files older than $DAYS days"

find $LOG_DIR -name "*.log" -mtime +$DAYS | while read logfile; do
    filename=$(basename $logfile)
    archive_name="${filename%.log}_$(date +%Y%m%d).log.gz"

    log "Archiving: $logfile -> $ARCHIVE_DIR/$archive_name"
    gzip -c "$logfile" > "$ARCHIVE_DIR/$archive_name"

    if [ $? -eq 0 ]; then
        rm "$logfile"
        log "Archived and removed: $filename"
    else
        log "ERROR: Failed to archive $filename"
    fi
done

# Remove archives older than 90 days
find $ARCHIVE_DIR -name "*.gz" -mtime +90 -delete
log "Removed archives older than 90 days"
log "Archival complete"
```

### Project 4 — User Management Script

```bash
#!/bin/bash
# Create, delete, and list system users
# Usage: ./user_manager.sh [create|delete|list] [username]

ACTION=$1
USERNAME=$2

create_user() {
    if id "$USERNAME" &>/dev/null; then
        echo "User $USERNAME already exists"
        exit 1
    fi

    useradd -m -s /bin/bash "$USERNAME"
    echo "$USERNAME:$(openssl rand -base64 12)" | chpasswd
    echo "User $USERNAME created"
}

delete_user() {
    if ! id "$USERNAME" &>/dev/null; then
        echo "User $USERNAME does not exist"
        exit 1
    fi

    userdel -r "$USERNAME"
    echo "User $USERNAME deleted"
}

list_users() {
    echo "System users (UID >= 1000):"
    awk -F: '$3 >= 1000 {print $1, "(UID:", $3 ")"}' /etc/passwd
}

case $ACTION in
    create) create_user ;;
    delete) delete_user ;;
    list)   list_users  ;;
    *)
        echo "Usage: $0 [create|delete|list] [username]"
        exit 1
        ;;
esac
```

---

## Quick Reference

```bash
Variables
  name="value"          → declare variable
  $name or ${name}      → access variable
  export NAME="value"   → environment variable
  readonly CONST="val"  → constant
  unset name            → remove variable

Special Variables
  $0  → script name
  $1  → first argument
  $#  → number of arguments
  $@  → all arguments
  $?  → exit code of last command
  $$  → PID of current shell

Arithmetic
  $((a + b))            → addition
  $((a % b))            → modulo
  ((count++))           → increment
  $(echo "1.5*2" | bc)  → decimal math

Conditions
  [ $a -eq $b ]         → numbers equal
  [ "$a" == "$b" ]      → strings equal
  [ -f file ]           → file exists
  [ -d dir ]            → directory exists
  [ -z "$var" ]         → variable is empty

Loops
  for i in {1..5}       → range
  for item in list      → over list
  while [ condition ]   → while true
  until [ condition ]   → until true
  break                 → exit loop
  continue              → skip iteration

Functions
  myfunc() { commands; }
  myfunc arg1 arg2      → call with args
  local var="val"       → local scope
  return 0              → return exit code
  result=$(myfunc)      → capture output

Text Processing
  grep "pattern" file   → search
  grep -i -r -n         → ignore case, recursive, line numbers
  sed 's/old/new/g'     → replace all
  sed -i                → edit file in place
  awk '{print $1}'      → first column
  awk -F: '{print $1}'  → custom delimiter

Redirection
  >   → overwrite
  >>  → append
  2>  → stderr to file
  2>&1 → stderr to same as stdout
  /dev/null → discard

Cron
  * * * * * command
  min hour day month weekday

Debugging
  bash -x script.sh     → trace mode
  bash -n script.sh     → syntax check
  set -e                → exit on error
  set -x                → trace on
```

