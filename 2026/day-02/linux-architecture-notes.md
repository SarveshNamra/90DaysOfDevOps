# Linux Architecture Notes

> Understanding how Linux works under the hood.

---

# Linux Architecture

```
+---------------------------------------------------+
|                  Applications                     |
|         (Chrome, VS Code, Terminal, etc.)         |
+---------------------------------------------------+
|                      Shell                        |
|        (Bash, Zsh, Fish, etc.)                    |
+---------------------------------------------------+
|                     Kernel                        |
|  Process Management | Memory | Files | Drivers    |
+---------------------------------------------------+
|                    Hardware                       |
|   CPU | RAM | Disk | Keyboard | Monitor | GPU     |
+---------------------------------------------------+
```

## 1. Hardware

Hardware are nothing but the physical components of a computer.

Examples:
- CPU
- RAM
- SSD/HDD
- etc

Operating System cannot run without any hardware.

---

## 2. Kernel

The **Kernel** is the core of the Linux OS.

It like a **manager** for the computer where managing between software and hardware.

Responsibilities of the kernel:

- Process management
- Memory management
- Device management
- etc

The kernel is the 1st major component of Linux that starts interacting with the hardware.

---

## 3. Shell

The **Shell** is the interface between the user and the kernel.

Think of it as a **translator** between user and computer.

When a user types a command, the shell:

1. Reads the command.
2. Sends the request to the kernel.
3. The kernel performs the task.
4. The shell displays the output.

Popular Linux shells:

- Bash
- Zsh
- Fish
- Sh

Example:

```bash
ls
```

The shell sends this request to the kernel, which reads the directory contents and returns the result.

---

## 4. Applications

Applications are programs that users uses on his computer and interact with it.

Examples:

- Chrome
- VS Code
- Terminal

Applications are user friendly interfaced and usually do **not** communicate directly with the hardware.

Instead, they communicate with the **kernel** through **system calls**.

---

# Linux Booting Process

1. The user presses the **Power** button to turn on the computer.
2. The motherboard receives power and starts the firmware (like - BIOS).
3. The firmware checks the hardware (POST - Power-On Self Test).
4. The firmware then loads the **Bootloader** (such as GRUB).
5. The bootloader is a software that loads the Linux kernel into memory.
6. The kernel initializes the hardware and mounts the root filesystem.
7. The kernel starts **systemd** (PID 1 i.e. Process ID 1).
8. `systemd` starts system services (network, login manager, Bluetooth, etc.).
9. Finally, the desktop environment or terminal login screen appears.
10. The computer is now ready to be used.

---

# Process Management

A **process** is nothing but a program that is currently running.

Examples:

- Google Chrome
- VS Code
- Terminal

Every process has a unique **PID (Process ID)**.

The Linux kernel is responsible for:

- Creating processes
- Scheduling CPU time
- Managing memory
- Terminating processes

Useful commands:

```bash
ps
top
htop
kill
```

---

# Process States

Common process states:

| State | Description |
|--------|-------------|
| Running | The process is currently executing on the CPU. |
| Ready | Waiting for CPU time. |
| Sleeping | Waiting for an event (input, file, network, etc.). |
| Stopped | Temporarily paused by the user or another process. |
| Zombie | The process has finished execution but its parent hasn't collected its exit status yet. |

---

# What is systemd?

`systemd` is the **first userspace process** started by the Linux kernel.

It always has **PID 1**.

It is responsible for:

- Starting system services
- Managing background services (daemons)
- Booting the system
- Restarting failed services
- Managing system targets

Examples of services managed by `systemd`:

- Network
- SSH
- Bluetooth
- Docker
- Display Manager

Useful commands:

```bash
systemctl status
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
```

---

# Daily Linux Commands

| Command | Purpose |
|----------|---------|
| `pwd` | Show the current working directory |
| `ls` | List files and directories |
| `cd` | Change directory |
| `mkdir` | Create a new directory |
| `touch` | Create an empty file |

Other commonly used commands:

- `cp`
- `mv`
- `rm`
- `cat`
- `clear`
- `echo`
- `find`
- `grep`
- `chmod`
- `sudo`
