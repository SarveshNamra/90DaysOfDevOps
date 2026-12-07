# Day 12 – Revision & Breather (Days 01–11)

## Objective

Day 12 was dedicated to revising the Linux and DevOps fundamentals covered during Days 01–11.

The goal was to strengthen my understanding through quick command practice, reviewing previous notes, and checking my progress.

## Topics Revised

### 1. Mindset & Learning Plan

Reviewed my learning framework:

**Learn → Build → Deploy → Document → Repeat**

My main goals:
- Understand CI/CD pipelines.
- Deploy a real-world project using DevOps tools.
- Strengthen Linux, Docker, and Kubernetes fundamentals.
- Become job-ready through consistent hands-on practice.

### 2. Processes & Services

Commands revised:

```bash
ps -ef
top
systemctl status nginx
journalctl -u nginx -n 20
```

Key takeaways:
- `ps` helps inspect running processes.
- `top` displays real-time system resource usage.
- `systemctl` helps check and manage services.
- `journalctl` helps investigate service logs.

**Observation:** [Write what you actually observed when running these commands.]

### 3. File Operations & Permissions

Commands practiced:

```bash
mkdir revision-practice
echo "Day 12 Linux Revision" > notes.txt
echo "Practicing file operations" >> notes.txt
cat notes.txt
cp notes.txt backup.txt
chmod 640 notes.txt
ls -l notes.txt
```

Key takeaways:
- `>` creates or overwrites file content.
- `>>` appends content.
- `cp` copies files.
- `chmod` modifies file permissions.
- `ls -l` verifies file permissions and ownership.

### 4. User & Group Ownership

Commands practiced:

```bash
touch ownership-test.txt
ls -l ownership-test.txt

sudo chown tokyo ownership-test.txt
sudo chgrp heist-team ownership-test.txt

ls -l ownership-test.txt
id tokyo
getent group heist-team
```

Key takeaways:
- `chown` changes file ownership.
- `chgrp` changes the file's group.
- `id` displays user and group information.
- `getent group` checks group information.

### 5. Important Commands Refreshed

| Command | Purpose |
|---|---|
| `top` | Monitor processes and resource usage |
| `df -h` | Check disk space |
| `free -h` | Check memory usage |
| `systemctl status` | Check service status |
| `journalctl` | Inspect system and service logs |

## Mini Self-Check

### 1. Which 3 commands save you the most time right now, and why?

- `top` – Helps identify processes consuming high CPU or memory.
- `df -h` – Quickly shows available disk space.
- `journalctl` – Helps investigate service failures through logs.

### 2. How do you check if a service is healthy?

My initial checks:

```bash
systemctl status nginx
journalctl -u nginx -n 50
ps -ef | grep nginx
```

These commands help check service status, recent logs, and running processes.

### 3. How do you safely change ownership and permissions?

First, inspect the current ownership and permissions:

```bash
ls -l filename
```

Then make the required change:

```bash
sudo chown user:group filename
chmod 640 filename
```

Finally, verify the result using `ls -l`.

### 4. What will you focus on improving in the next 3 days?

- Improve my understanding of Linux commands and troubleshooting.
- Strengthen my Docker fundamentals.
- Practice container creation and deployment.

## Key Takeaways

- Regular revision helps retain Linux fundamentals.
- Checking processes, services, and logs is important for troubleshooting.
- File permissions and ownership are essential for managing server access.
- Hands-on practice makes commands easier to understand and remember.

## Conclusion

Day 12 was a chance to revisit the fundamentals I learned during the first 11 days.

Instead of learning new concepts, I focused on remembering commands, practicing important operations, and identifying areas that need more revision.

Consistency and hands-on practice will remain important throughout my DevOps journey.
