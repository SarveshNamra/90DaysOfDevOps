# Day 17 – Shell Scripting: Loops, Arguments & Error Handling

## Objective

Practise Bash loops, command-line arguments, package installation, and basic error handling.

## Task 1: For Loop

### 1. Print Five Fruits

**File:** `for_loop.sh`

```bash
#!/bin/bash

for fruit in Apple Banana Mango Orange Grapes
do
    echo "$fruit"
done
```

**Output:**

```text
Apple
Banana
Mango
Orange
Grapes
```

### 2. Count from 1 to 10

**File:** `count.sh`

```bash
#!/bin/bash

for number in {1..10}
do
    echo "$number"
done
```

**Output:**

```text
1
2
3
4
5
6
7
8
9
10
```

## Task 2: While Loop

**File:** `countdown.sh`

```bash
#!/bin/bash

read -p "Enter a starting number: " NUMBER

while [ "$NUMBER" -ge 0 ]
do
    echo "$NUMBER"
    NUMBER=$((NUMBER - 1))
done

echo "Done!"
```

**Output example:**

```text
Enter a starting number: 5
5
4
3
2
1
0
Done!
```

The `while` loop executes repeatedly while its condition is true.

## Task 3: Command-Line Arguments

### 1. Greeting with an Argument

**File:** `greet.sh`

```bash
#!/bin/bash

if [ "$#" -eq 0 ]; then
    echo "Usage: ./greet.sh <name>"
    exit 1
fi

echo "Hello, $1!"
```

**Command:**

```bash
./greet.sh Sarvesh
```

**Output:**

```text
Hello, Sarvesh!
```

### 2. Arguments Demonstration

**File:** `args_demo.sh`

```bash
#!/bin/bash

echo "Script name: $0"
echo "Total arguments: $#"
echo "All arguments: $@"
```

**Command:**

```bash
./args_demo.sh Linux Docker AWS
```

**Output:**

```text
Script name: ./args_demo.sh
Total arguments: 3
All arguments: Linux Docker AWS
```

### Common Argument Variables

| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Total number of arguments |
| `$@` | All arguments |

## Task 4: Install Packages Using a Script

**File:** `install_packages.sh`

```bash
#!/bin/bash

if [ "$EUID" -ne 0 ]; then
    echo "Please run this script as root."
    echo "Usage: sudo ./install_packages.sh"
    exit 1
fi

PACKAGES="nginx curl wget"

for package in $PACKAGES
do
    if dpkg-query -W -f='${Status}' "$package" 2>/dev/null | grep -q "install ok installed"; then
        echo "$package is already installed. Skipping."
    else
        echo "$package is not installed. Installing..."

        if apt-get install -y "$package"; then
            echo "$package installed successfully."
        else
            echo "Failed to install $package."
            exit 1
        fi
    fi
done

echo "Package installation check completed."
```

**Command:**

```bash
chmod +x install_packages.sh
sudo ./install_packages.sh
```

**My output:**

```text
[Paste your actual package installation output here]
```

The script checks whether each package is installed. It skips installed packages and installs missing packages using `apt-get`.

## Task 5: Error Handling

**File:** `safe_script.sh`

```bash
#!/bin/bash

set -e

mkdir /tmp/devops-test || {
    if [ -d /tmp/devops-test ]; then
        echo "Directory already exists."
    else
        echo "Failed to create directory."
        exit 1
    fi
}

cd /tmp/devops-test || {
    echo "Failed to enter directory."
    exit 1
}

touch test.txt || {
    echo "Failed to create file."
    exit 1
}

echo "Directory and file created successfully."
```

**Commands:**

```bash
chmod +x safe_script.sh
./safe_script.sh
ls -l /tmp/devops-test
```

**Output examples:**

First run:

```text
Directory and file created successfully.
```

Second run:

```text
Directory already exists.
Directory and file created successfully.
```

### Error Handling Concepts

- `set -e`: Exits the script when an unhandled command fails.
- `||`: Executes the command on the right if the command on the left fails.
- `exit 1`: Exits with a failure status.
- `-d`: Checks whether a directory exists.

## Scripts Created

| Script | Purpose |
|---|---|
| `for_loop.sh` | Print five fruits |
| `count.sh` | Print numbers 1–10 |
| `countdown.sh` | Countdown using a while loop |
| `greet.sh` | Accept a name through command-line arguments |
| `args_demo.sh` | Display command-line arguments |
| `install_packages.sh` | Check and install packages |
| `safe_script.sh` | Practise error handling |

## What I Learned

1. **Loops:** For and while loops help automate repetitive tasks.
2. **Arguments:** Command-line arguments allow scripts to accept values when executed.
3. **Error Handling:** `set -e`, `||`, and `exit` help scripts respond to failures.

## Conclusion

Today I practised writing Bash scripts that use loops, accept command-line arguments, install packages, and handle errors.

These concepts are useful for automating repetitive Linux administration and DevOps tasks.
