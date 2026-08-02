# File I/O Practice

> Day 06 of #90DaysOfDevOps

Today, I practiced basic file operations in Linux by creating, writing, appending, and reading a text file using fundamental commands.

---

## Step 1: Create a File

```bash
touch notes.txt
```

**Purpose:** Creates an empty file named `notes.txt`.

---

## Step 2: Write to the File

```bash
echo "Learning Linux file operations." > notes.txt
```

**Purpose:** Writes the first line to the file. If the file already exists, its contents are overwritten.

---

## Step 3: Append a New Line

```bash
echo "Practicing file read and write commands." >> notes.txt
```

**Purpose:** Appends a second line without removing the existing content.

---

## Step 4: Use `tee` to Write and Display

```bash
echo "DevOps starts with strong Linux fundamentals." | tee -a notes.txt
```

**Purpose:** Displays the text on the terminal while appending it to the file.

---

## Step 5: Read the Entire File

```bash
cat notes.txt
```

**Purpose:** Displays the complete contents of the file.

---

## Step 6: Read the First Two Lines

```bash
head -n 2 notes.txt
```

**Purpose:** Displays the first two lines of the file.

---

## Step 7: Read the Last Two Lines

```bash
tail -n 2 notes.txt
```

**Purpose:** Displays the last two lines of the file.

---

# Final Content of `notes.txt`

```text
Learning Linux file operations.
Practicing file read and write commands.
DevOps starts with strong Linux fundamentals.
```

---

# Commands Practiced

| Command | Purpose |
|---------|---------|
| `touch` | Create a new empty file |
| `echo >` | Write text to a file (overwrite) |
| `echo >>` | Append text to a file |
| `tee -a` | Display and append text simultaneously |
| `cat` | Read the complete file |
| `head -n 2` | Display the first two lines |
| `tail -n 2` | Display the last two lines |

---

## Key Takeaways

- Learned how to create a file using `touch`.
- Practiced writing and appending text with `>` and `>>`.
- Used `tee` to write and display output simultaneously.
- Used `cat`, `head`, and `tail` to read file contents efficiently.

> These basic file operations are commonly used when working with configuration files, logs, and automation scripts in Linux and DevOps.
