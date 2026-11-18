# Day 07 – Linux File System Hierarchy & Scenario-Based Practice

> Day 07 of #90DaysOfDevOps

Today, I explored the Linux File System Hierarchy and practiced solving real-world troubleshooting scenarios that a DevOps engineer may encounter.

---

# Part 1: Linux File System Hierarchy

Linux follows a hierarchical file system structure, where everything starts from the root directory (`/`).

## 1. Core Directories

| Directory | Purpose | I would use this when... |
|---|---|---|
| `/` | The root directory and starting point of the entire Linux filesystem. | I need to understand the overall filesystem structure. |
| `/home` | Contains home directories of regular users. | I need to access user files and personal configurations. |
| `/root` | Home directory of the root (administrator) user. | I need to access root user's files and configurations. |
| `/etc` | Contains system-wide configuration files. | I need to inspect or modify application configurations. |
| `/var/log` | Stores system and application log files. | I need to investigate errors and troubleshoot services. |
| `/tmp` | Stores temporary files that applications and users create. | I need temporary storage for testing or scripts. |

## 2. Additional Directories

| Directory | Purpose | I would use this when... |
|---|---|---|
| `/bin` | Contains essential user commands and executable binaries. | I need to use basic commands like `ls`, `cat`, and `cp`. |
| `/usr/bin` | Contains most user command binaries and installed programs. | I need to locate commonly installed commands. |
| `/opt` | Used for optional or third-party software installations. | I need to locate manually installed applications. |

## 3. Exploring Linux Directories

To understand what these directories contain, I used the following commands:

```bash
ls -l /
ls -l /home
ls -l /root
ls -l /etc
ls -l /var/log
ls -l /tmp
ls -l /bin
ls -l /usr/bin
ls -l /opt
```

**Note:** The actual files and folders displayed depend on the Linux distribution and installed applications. Access to some directories may require `sudo`.

## 4. Hands-on Practice

### Find the Largest Log Files

```bash
du -sh /var/log/* 2>/dev/null | sort -h | tail -5
```

**Purpose:** Displays the five largest entries inside `/var/log`.

### Check the Hostname Configuration

```bash
cat /etc/hostname
```

**Purpose:** Displays the system's configured hostname.

### Explore the Home Directory

```bash
ls -la ~
```

**Purpose:** Lists all files and directories, including hidden files, in the current user's home directory.

---

# Part 2: Scenario-Based Practice

## Solved Example: Check Whether a Service Is Running

**Question:** How do I check whether the Nginx service is running?

**Step 1: Check service status**

```bash
systemctl status nginx
```

**Why:** Displays whether Nginx is active, inactive, or failed.

**Step 2: List available services**

```bash
systemctl list-units --type=service
```

**Why:** Lists currently loaded service units.

**Step 3: Check whether the service starts automatically**

```bash
systemctl is-enabled nginx
```

**Why:** Checks whether Nginx is enabled to start during boot.

**What I learned:** Always check the service status first and investigate based on the result.

---

## Scenario 1: Service Not Starting

**Problem:** A web application service called `myapp` failed to start after a server reboot.

**Step 1: Check service status**

```bash
systemctl status myapp
```

**Why:** Identifies whether the service is running or has failed.

**Step 2: Inspect recent service logs**

```bash
journalctl -u myapp -n 50
```

**Why:** Helps identify errors that caused the service to fail.

**Step 3: Check whether the service is enabled**

```bash
systemctl is-enabled myapp
```

**Why:** Checks whether the service is configured to start automatically during boot.

**Step 4: Check service processes**

```bash
ps aux | grep myapp
```

**Why:** Checks whether a process related to the application is running.

**What I learned:** A service failure can be caused by configuration errors, missing dependencies, or incorrect startup settings.

---

## Scenario 2: High CPU Usage

**Problem:** The application server is running slowly, and I need to identify which process is consuming excessive CPU resources.

**Step 1: Monitor processes in real time**

```bash
top
```

**Why:** Displays CPU and memory usage along with running processes.

**Step 2: Find the top CPU-consuming processes**

```bash
ps aux --sort=-%cpu | head -10
```

**Why:** Lists the top 10 processes sorted by CPU usage.

**Step 3: Identify the process using its PID**

```bash
ps -p <PID> -o pid,ppid,pcpu,pmem,comm
```

**Why:** Displays detailed CPU and memory information for a specific process.

**What I learned:** Identifying resource-heavy processes is the first step toward investigating performance issues.

---

## Scenario 3: Finding Service Logs

**Problem:** A developer asks where the logs for the Docker service are stored.

**Step 1: Check Docker service status**

```bash
systemctl status docker
```

**Why:** Checks whether the Docker service is running.

**Step 2: View the last 50 log entries**

```bash
journalctl -u docker -n 50
```

**Why:** Displays recent logs generated by the Docker service.

**Step 3: Follow logs in real time**

```bash
journalctl -u docker -f
```

**Why:** Continuously displays new log entries as they are generated.

**What I learned:** Systemd-managed services commonly send their logs to the systemd journal, which can be inspected using `journalctl`.

---

## Scenario 4: File Permissions Issue

**Problem:** A backup script at `/home/user/backup.sh` is not executing and displays a `Permission denied` error.

**Step 1: Check current file permissions**

```bash
ls -l /home/user/backup.sh
```

**Why:** Checks whether the file has execute (`x`) permission.

**Step 2: Add execute permission**

```bash
chmod +x /home/user/backup.sh
```

**Why:** Grants execute permission to the file.

**Step 3: Verify the permissions**

```bash
ls -l /home/user/backup.sh
```

**Why:** Confirms that execute permission has been added.

**Step 4: Execute the script**

```bash
/home/user/backup.sh
```

**Why:** Runs the script using its absolute path.

**What I learned:** Linux requires execute permission to run a script directly. File ownership and directory permissions can also affect execution.

---

# Key Takeaways

- Understood the Linux File System Hierarchy and the purpose of important directories.
- Learned where Linux stores configuration files, logs, binaries, and temporary files.
- Practiced finding large log files and exploring system configurations.
- Learned to troubleshoot service startup failures.
- Practiced identifying CPU-intensive processes.
- Understood how to inspect systemd service logs using `journalctl`.
- Learned how to troubleshoot file permission issues.

**My Learning Approach:**

Understand → Explore → Troubleshoot → Practice → Document

> Learning Linux is not just about remembering commands. It's about knowing which command to use, when to use it, and why.
