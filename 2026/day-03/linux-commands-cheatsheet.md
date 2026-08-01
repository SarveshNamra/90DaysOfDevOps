# Linux Commands Cheat Sheet

> A quick reference of some of the commonly used Linux commands for DevOps, troubleshooting, and daily development.

---

# File System

| Command | Usage | Example|
|---------|-------|--------|
| `pwd` | Show the current working directory. | pwd |
| `ls` | List files and directories. | ls -l |
| `cd` | Change the current directory. | cd /path/to/folder |
| `mkdir` | Create a new directory. | mkdir new_folder |
| `touch` | Create a new empty file. | touch new_file.txt
| `cp` | Copy files or directories. | cp original.txt copy_of_file.txt |
| `mv` | Move or rename files/directories. | mv old_name.txt new_name.txt |
| `rm` | Delete files or directories. | rm file.txt |
| `cat` | Display the contents of a file. | cat file.txt |
| `clear` | Clear the terminal screen. | clear |

---

# Process Management

| Command | Usage |
|---------|-------|
| `ps` | Display currently running processes. |
| `top` | Monitor system processes in real time. |
| `htop` | Interactive process viewer (if installed). |
| `kill <PID>` | Terminate a process using its Process ID. |

---

# Searching & Permissions

| Command | Usage |
|---------|-------|
| `find` | Search for files and directories. |
| `grep` | Search for text inside files. |
| `chmod` | Change file or directory permissions. |
| `sudo` | Execute commands with administrator privileges. |

---

# Networking

| Command | Usage |
|---------|-------|
| `ping google.com` | Test network connectivity to a host. |
| `ip addr` | Display IP addresses and network interfaces. |
| `curl https://example.com` | Send an HTTP request to test a website or API. |

---

# Logs & Troubleshooting

| Command | Usage |
|---------|-------|
| `cd /var/log/nginx` | Navigate to Nginx log files to inspect errors. |
| `tail -f error.log` | Monitor the Nginx error log in real time. |
| `cd /etc/nginx` | Navigate to Nginx configuration files. |
| `systemctl restart nginx` | Restart the Nginx service after configuration changes. |

---

# Bonus Commands

| Command | Usage |
|---------|-------|
| `df -h` | Display disk space usage in a human-readable format. |
| `du -sh` | Show the size of a directory. |
| `free -h` | Display memory usage. |
| `history` | Show previously executed commands. |

---

## Real-World Troubleshooting Example

Suppose your **Nginx website stops working**.

1. Navigate to the log directory:
   ```bash
   cd /var/log/nginx
   ```

2. Monitor the error log:
   ```bash
   tail -f error.log
   ```

3. If the issue is caused by a configuration error, go to:
   ```bash
   cd /etc/nginx
   ```

4. Fix the configuration and restart Nginx:
   ```bash
   sudo systemctl restart nginx
   ```

---

**Total Commands Covered:** 28+

> 💡 Tip: Mastering these commands will make debugging Linux servers and production issues much easier as a DevOps Engineer.
