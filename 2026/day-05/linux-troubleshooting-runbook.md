# Linux Troubleshooting Runbook

> Day 05 of #90DaysOfDevOps

## Target Service

**Service:** Nginx Web Server

**Goal:** Perform a quick health check by inspecting CPU, memory, disk, network, and logs before taking any action.

---

# 1. Environment Basics

### Check Linux Kernel

```bash
uname -a
```

**Observation:** Displays the Linux kernel version, architecture, and system information.

---

### Check OS Information

```bash
cat /etc/os-release
```

**Observation:** Shows the Linux distribution and version installed on the system.

---

# 2. Filesystem Sanity

### Create a Temporary Directory

```bash
mkdir /tmp/runbook-demo
```

**Observation:** Successfully created a temporary directory for testing.

---

### Copy and Verify a File

```bash
cp /etc/hosts /tmp/runbook-demo/hosts-copy
ls -l /tmp/runbook-demo
```

**Observation:** File copied successfully and verified using `ls`.

---

# 3. CPU & Memory Snapshot

### View Running Processes

```bash
top
```

**Observation:** CPU and memory usage appear normal. No unexpected resource spikes.

---

### Check Memory Usage

```bash
free -h
```

**Observation:** Sufficient free memory available with no signs of memory pressure.

---

# 4. Disk & Storage Snapshot

### Check Disk Usage

```bash
df -h
```

**Observation:** Disk utilization is within safe limits.

---

### Check Log Directory Size

```bash
du -sh /var/log
```

**Observation:** Log directory size is reasonable and does not require cleanup.

---

# 5. Network Snapshot

### View Listening Ports

```bash
ss -tulpn
```

**Observation:** Nginx is listening on the expected HTTP/HTTPS ports.

---

### Test HTTP Response

```bash
curl -I http://localhost
```

**Observation:** Server responds successfully with HTTP headers.

---

# 6. Log Review

### Check Nginx Service Logs

```bash
journalctl -u nginx -n 50
```

**Observation:** No recent service failures or critical errors found.

---

### Check Nginx Error Log

```bash
tail -n 50 /var/log/nginx/error.log
```

**Observation:** No new error entries detected.

---

# Quick Findings

- ✅ System information verified.
- ✅ Filesystem is healthy.
- ✅ CPU and memory usage are normal.
- ✅ Disk usage is within limits.
- ✅ Nginx is listening on the expected ports.
- ✅ No critical errors found in recent logs.

---

# If This Worsens

If the issue persists or becomes critical, I would:

1. Restart the Nginx service using:
   ```bash
   sudo systemctl restart nginx
   ```

2. Increase log verbosity and inspect detailed logs using:
   ```bash
   journalctl -xe
   ```

3. Investigate resource bottlenecks or collect deeper diagnostics using tools such as:
   ```bash
   vmstat
   iostat
   strace
   ```

---

# Commands Practiced

| Category | Commands |
|----------|----------|
| Environment | `uname -a`, `cat /etc/os-release` |
| Filesystem | `mkdir`, `cp`, `ls -l` |
| CPU & Memory | `top`, `free -h` |
| Disk | `df -h`, `du -sh /var/log` |
| Network | `ss -tulpn`, `curl -I http://localhost` |
| Logs | `journalctl -u nginx -n 50`, `tail -n 50 /var/log/nginx/error.log` |

---

## Key Takeaways

- Always collect system information before making changes.
- Check CPU, memory, disk, network, and logs before restarting a service.
- Logs provide valuable clues and should be reviewed before taking corrective actions.
- Following a repeatable troubleshooting checklist helps reduce downtime and avoid guesswork during production incidents.
