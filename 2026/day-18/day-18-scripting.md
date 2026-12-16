# Day 18 – Shell Scripting: Functions & Intermediate Concepts

## Objective

Learn Bash functions, function arguments, output capture, local variables, strict mode, and reusable scripts for Linux system monitoring.

## Task 1: Basic Functions

**File:** `functions.sh`

```bash
#!/bin/bash

echo "DevOps Engineer"

greet() {
    echo "Hello, $1!"
}

add() {
    local SUM=$(($1 + $2))
    echo "Sum: $SUM"
}

greet "Linux"
add 10 20
```

**Command:**

```bash
./functions.sh
```

**Actual Output:**

```text
DevOps Engineer
Hello, Linux!
Sum: 30
```

**Learning:** Functions allow us to reuse commands without writing the same code repeatedly. Function arguments can be accessed using positional parameters such as `$1` and `$2`.

## Task 2: Functions with Return Values

**File:** `disk_check.sh`

```bash
#!/bin/bash

check_disk() {
    df -h /
}

check_memory() {
    free -h
}

echo "===== DISK USAGE ====="
DISK_RESULT=$(check_disk)
echo "$DISK_RESULT"

echo ""
echo "===== MEMORY USAGE ====="
MEMORY_RESULT=$(check_memory)
echo "$MEMORY_RESULT"
```

**Command:**

```bash
./disk_check.sh
```

**Actual Output:**

```text
====== DISK USAGE ======
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       6.7G  5.1G  1.6G  76% /

===== MEMORY USAGE =====
               total        used        free      shared  buff/cache   available
Mem:           908Mi       378Mi       266Mi       2.8Mi       394Mi       530Mi
Swap:             0B          0B          0B
```

**Learning:**

- `df -h /` checks root filesystem disk usage.
- `free -h` displays memory statistics.
- `$(function_name)` captures the standard output of a function.
- Bash functions can also use `return` to communicate an exit status.

**Observation:** The root filesystem was 76% utilized, with 1.6 GB available. The system had 908 MiB of total memory and 530 MiB available at the time of execution.

## Task 3: Strict Mode

**File:** `strict_demo.sh`

```bash
#!/bin/bash

set -euo pipefail

MODE="${1:-all}"

case "$MODE" in
    undefined)
        echo "Testing undefined variable..."
        echo "$UNDEFINED_VARIABLE"
        echo "This line will not execute."
        ;;

    failure)
        echo "Testing command failure..."
        ls /directory-that-does-not-exist
        echo "This line will not execute."
        ;;

    pipeline)
        echo "Testing pipeline failure..."
        false | true
        echo "This line will not execute."
        ;;

    all)
        echo "Choose one test:"
        echo "./strict_demo.sh undefined"
        echo "./strict_demo.sh failure"
        echo "./strict_demo.sh pipeline"
        ;;

    *)
        echo "Invalid option."
        exit 1
        ;;
esac
```

**Commands:**

```bash
./strict_demo.sh undefined
./strict_demo.sh failure
./strict_demo.sh pipeline
```

**Actual Outputs:**

**1. Testing `set -u`:**

```text
Testing undefined variable...
./strict_demo.sh: line 10: UNDEFINED_VARIABLE: unbound variable
```

**2. Testing `set -e`:**

```text
Testing command failure...
ls: cannot access '/directory-that-does-not-exist': No such file or directory
```

**3. Testing `set -o pipefail`:**

```text
Testing pipeline failure...
```

The pipeline test produced no additional error message. However, the script exited before executing the next `echo` statement because the pipeline returned a non-zero status.

**Observations:**

| Flag | Purpose | Observation |
|---|---|---|
| `set -e` | Exits when an unhandled command fails. | Script exits after the failed `ls` command. |
| `set -u` | Treats unset variables as errors. | Script exits when `UNDEFINED_VARIABLE` is accessed. |
| `set -o pipefail` | Makes a pipeline fail if any command fails. | `false \| true` returns a failure status. |

Strict mode helps catch unexpected errors and makes scripts safer.

## Task 4: Local Variables

**File:** `local_demo.sh`

```bash
#!/bin/bash

local_function() {
    local MESSAGE="I am a local variable"
    echo "$MESSAGE"
}

global_function() {
    MESSAGE="I am a global variable"
    echo "$MESSAGE"
}

echo "===== LOCAL VARIABLE TEST ====="
local_function
echo "Outside function: ${MESSAGE:-Variable is not available}"

echo ""
echo "===== GLOBAL VARIABLE TEST ====="
global_function
echo "Outside function: $MESSAGE"
```

**Command:**

```bash
./local_demo.sh
```

**Actual Output:**

```text
===== LOCAL VARIABLE TEST =====
I am a local variable
Outside Function: Variable is not available

===== GLOBAL VARIABLE TEST =====
I am a global variable
Outside Function: I am a global variable
```

**Learning:**

- `local` limits a variable to the function in which it is declared and its nested calls.
- Regular variables assigned inside a Bash function are available outside the function.
- Local variables help prevent unwanted changes to variables elsewhere in a script.

## Task 5: System Info Reporter

**File:** `system_info.sh`

```bash
#!/bin/bash

set -euo pipefail

show_system_info() {
    echo "Hostname: $(hostname)"

    if [ -r /etc/os-release ]; then
        . /etc/os-release
        echo "Operating System: $PRETTY_NAME"
    else
        echo "Operating System information unavailable."
    fi
}

show_uptime() {
    uptime -p
}

show_disk_usage() {
    du -ahx / 2>/dev/null | sort -rh | sed -n '1,5p' || true
}

show_memory_usage() {
    free -h
}

show_cpu_processes() {
    ps -eo pid,comm,%cpu --sort=-%cpu | sed -n '1,6p'
}

main() {
    echo "================================"
    echo "       SYSTEM INFO REPORT"
    echo "================================"

    echo ""
    echo "----- HOSTNAME AND OS -----"
    show_system_info

    echo ""
    echo "----- SYSTEM UPTIME -----"
    show_uptime

    echo ""
    echo "----- TOP 5 DISK USAGE -----"
    show_disk_usage

    echo ""
    echo "----- MEMORY USAGE -----"
    show_memory_usage

    echo ""
    echo "----- TOP 5 CPU PROCESSES -----"
    show_cpu_processes

    echo ""
    echo "================================"
    echo "       REPORT COMPLETED"
    echo "================================"
}

main
```

**Command:**

```bash
./system_info.sh
```

**Actual Output:**

```text
================================
       SYSTEM INFO REPORT
================================

----- HOSTNAME AND OS -----
Hostname: ip-172-31-37-251
Operating System: Ubuntu 26.04.1 LTS

----- SYSTEM UPTIME -----
up 55 minutes

----- TOP 5 DISK USAGE -----
3.1G    /
2.4G    /usr
1.3G    /usr/lib
715M    /var
507M    /var/lib

----- MEMORY USAGE -----
               total        used        free      shared  buff/cache   available
Mem:           908Mi       384Mi       271Mi       2.8Mi       383Mi       524Mi
Swap:             0B          0B          0B

----- TOP 5 CPU PROCESSES -----
    PID COMMAND         %CPU
   2350 fwupd            0.3
    781 containerd       0.1
      1 systemd          0.0
   2203 sshd-session     0.0
    688 amazon-ssm-agen  0.0

================================
       REPORT COMPLETED
================================
```

**Learning:**

This script combines multiple functions to create a readable Linux system information report.

- `hostname` displays the server hostname.
- `/etc/os-release` provides operating system information.
- `uptime -p` displays system uptime.
- `du -ahx /` identifies disk usage by files and directories on the root filesystem.
- `free -h` displays memory statistics.
- `ps` displays running processes sorted by CPU usage.

**Observation:** The script successfully generated a system report from my AWS EC2 Ubuntu instance.

The disk usage reported by `du` and `df` is different because they measure different things. `du` totals accessible file and directory usage, whereas `df` reports filesystem-level space usage.

## Scripts Created

| Script | Purpose |
|---|---|
| `functions.sh` | Basic functions and arguments |
| `disk_check.sh` | Disk and memory checks |
| `strict_demo.sh` | Demonstrates Bash strict mode |
| `local_demo.sh` | Local and global variables |
| `system_info.sh` | Generates a system information report |

## What I Learned

1. **Functions:** Functions make scripts reusable, organised, and easier to maintain.
2. **Function Arguments:** Positional parameters such as `$1` and `$2` allow functions to accept input.
3. **Output Capture:** Command substitution `$(...)` captures command or function output.
4. **Strict Mode:** `set -euo pipefail` helps detect command failures, undefined variables, and pipeline errors.
5. **Local Variables:** The `local` keyword prevents function variables from unintentionally affecting other parts of a script.
6. **System Monitoring:** Bash functions can combine Linux commands to automate routine server checks.

## Conclusion

Today I learned how to write more organised and reliable Bash scripts using functions, local variables, function arguments, and strict mode.

I also built a System Info Reporter that combines Linux commands into a single reusable script and tested it on my AWS EC2 Ubuntu instance.

These concepts are useful for building automation scripts and performing routine server administration in DevOps.
