# Day 10 – Linux File Permissions & File Operations Challenge

## Objective

The goal of Day 10 was to practice Linux file operations, understand file permissions, and modify access permissions using `chmod`.

## Files Created

| File / Directory | Purpose |
|---|---|
| `devops.txt` | Empty practice file |
| `notes.txt` | File containing learning notes |
| `script.sh` | Shell script to print Hello DevOps |
| `project/` | Practice directory |

## File Reading Operations

Commands used:

```bash
cat notes.txt
vim -R script.sh
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```

## Permission Changes

| File | Permission Before | Permission After |
|---|---|---|
| `devops.txt` | `644 (rw-r--r--)` | `444 (r--r--r--)` |
| `notes.txt` | `644 (rw-r--r--)` | `640 (rw-r-----)` |
| `script.sh` | `644 (rw-r--r--)` | `744 (rwxr--r--)` |
| `project/` | N/A | `755 (rwxr-xr-x)` |

## Commands Used

### File Creation
```bash
touch devops.txt
echo "Learning Linux file permissions." > notes.txt
vim script.sh
```

### File Reading
```bash
cat notes.txt
vim -R script.sh
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```

### Permission Management
```bash
ls -l
chmod +x script.sh
chmod a-w devops.txt
chmod 640 notes.txt
mkdir project
chmod 755 project
```

### Permission Testing
```bash
echo "Testing write permission" >> devops.txt
chmod a-x script.sh
./script.sh
chmod u+x script.sh
./script.sh
```

## Challenges Faced

- `script.sh` can't be executed by `./script.sh` command
- To tackel this issue first check(verify) permission `ls -l script.sh` and if execution permission is messing use `chmod 755 script.sh`

## What I Learned

- How to create, read, and edit files using Linux commands.
- How Linux permissions work for owners, groups, and others.
- How to modify file permissions using symbolic and numeric methods.
- Why execute permission is required to run shell scripts.
- How to verify permission changes using `ls -l`.

## Conclusion

Day 10 helped me understand how Linux controls access to files and directories.

I practiced creating files, editing shell scripts, changing permissions, and testing what happens when access is restricted.

These fundamentals are important for managing Linux servers and securing applications in a DevOps environment.
