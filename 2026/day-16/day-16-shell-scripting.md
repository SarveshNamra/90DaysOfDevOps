# Day 16 – Shell Scripting Basics

## Objective

Learn the fundamentals of Bash shell scripting, including shebang, variables, user input, conditional statements, and basic service-status checks.

## Task 1: First Shell Script

**File:** `hello.sh`

```bash
#!/bin/bash

echo "Hello, DevOps!"
```

**Commands:**

```bash
chmod +x hello.sh
./hello.sh
```

**Output:**

```text
Hello, DevOps!
```

**What happens if we remove the shebang?**

The shebang tells the operating system which interpreter should execute the script when it is run directly.

Without the shebang, direct execution may fail or use fallback shell behaviour. Running `bash hello.sh` explicitly uses Bash.

## Task 2: Variables

**File:** `variables.sh`

```bash
#!/bin/bash

NAME="Your Name"
ROLE="DevOps Engineer"

echo "Hello, I am $NAME and I am a $ROLE"
```

**Output example:**

```text
Hello, I am Alex and I am a DevOps Engineer
```

### Single Quotes vs Double Quotes

```bash
NAME="Alex"

echo 'Hello, $NAME'
echo "Hello, $NAME"
```

**Output:**

```text
Hello, $NAME
Hello, Alex
```

- Single quotes treat text literally.
- Double quotes allow variable expansion.

## Task 3: User Input with read

**File:** `greet.sh`

```bash
#!/bin/bash

read -p "Enter your name: " NAME
read -p "Enter your favourite tool: " TOOL

echo "Hello $NAME, your favourite tool is $TOOL"
```

**Output example:**

```text
Enter your name: Alex
Enter your favourite tool: Docker
Hello Alex, your favourite tool is Docker
```

The `read` command accepts input from the user and stores it in a variable.

## Task 4: If-Else Conditions

### A. Number Check

**File:** `check_number.sh`

```bash
#!/bin/bash

read -p "Enter a number: " NUMBER

if [ "$NUMBER" -gt 0 ]; then
        echo "The number is +ve"
elif [ "$NUMBER" -lt 0 ]; then
        echo "The number is -ve"
else
        echo "The number is zero"
fi
```

**Output examples:**

```text
Enter a number: 10
The number is positive.
```

```text
Enter a number: -5
The number is negative.
```

```text
Enter a number: 0
The number is zero.
```

### B. File Existence Check

**File:** `file_check.sh`

```bash
#!/bin/bash

read -p "Enter filename: " FILENAME

if [ -f "$FILENAME" ]; then
    echo "File exists."
else
    echo "File does not exist."
fi
```

**Output example:**

```text
Enter filename: hello.sh
File exists.
```

The `-f` condition checks whether a path exists and is a regular file.

## Task 5: Server Status Check

**File:** `server_check.sh`

```bash
#!/bin/bash

SERVICE="nginx"

read -p "Do you want to check the status of $SERVICE? (y/n): " ANSWER

if [[ "$ANSWER" == "y" || "$ANSWER" == "Y" ]]; then
    systemctl status "$SERVICE" --no-pager

    if systemctl is-active --quiet "$SERVICE"; then
        echo "$SERVICE is active."
    else
        echo "$SERVICE is not active."
    fi

elif [[ "$ANSWER" == "n" || "$ANSWER" == "N" ]]; then
    echo "Skipped."

else
    echo "Invalid choice. Please enter y or n."
fi
```

**Output examples:**

```text
Do you want to check the status of nginx? (y/n): n
Skipped.
```

```text
Do you want to check the status of nginx? (y/n): y
[Actual systemctl status output]
nginx is active.
```

## Scripts Created

| Script | Purpose |
|---|---|
| `hello.sh` | Print a greeting |
| `variables.sh` | Work with variables |
| `greet.sh` | Accept user input |
| `check_number.sh` | Check positive, negative, or zero |
| `file_check.sh` | Check file existence |
| `server_check.sh` | Check service status |

## What I Learned

1. The shebang specifies the interpreter used to execute a script.
2. Variables, `echo`, and `read` help store, display, and accept information.
3. If-else conditions help scripts make decisions and automate basic system checks.

## Conclusion

Today I started learning Bash scripting and practised writing scripts to handle user input, check conditions, and monitor a Linux service.

These fundamentals will help me automate repetitive tasks as I continue my DevOps journey.
