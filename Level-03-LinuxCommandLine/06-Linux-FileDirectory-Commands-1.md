# Linux File & Directory Management Commands (Part 1)

> **Level:** Beginner  
> **Topic:** File & Directory Management Commands (Part 1)  
> **Goal:** Learn how to create files and directories in Linux using the `touch` and `mkdir` commands.

---

# 1. Introduction

Before working with files and directories, you must know how to create them.

Linux provides simple yet powerful commands for creating:

- Empty files
- Multiple files
- Directories
- Nested directory structures

In this lesson, you'll learn:

- `touch`
- `mkdir`

These are among the first commands every Linux user learns.

---

# 2. touch

The **`touch`** command is primarily used to create empty files.

It can also update the access and modification timestamps of existing files.

---

## Syntax

```bash
touch filename
```

---

## Create an Empty File

Example:

```bash
touch notes.txt
```

Verify:

```bash
ls
```

Output:

```text
notes.txt
```

---

## Create Multiple Files

You can create multiple files at once.

Example:

```bash
touch file1.txt file2.txt file3.txt
```

Output:

```text
file1.txt
file2.txt
file3.txt
```

---

## Create Different File Types

Example:

```bash
touch report.pdf
touch image.png
touch script.sh
touch data.csv
```

Remember:

`touch` only creates empty files.

It does **not** create actual PDF, image, or spreadsheet content.

---

## Update File Timestamp

Suppose:

```bash
touch notes.txt
```

Later run:

```bash
touch notes.txt
```

Instead of creating another file, Linux updates:

- Access time
- Modification time

View timestamps:

```bash
ls -l
```

---

## Create Hidden Files

Files beginning with a dot (`.`) are hidden.

Example:

```bash
touch .secret
```

Verify:

```bash
ls -a
```

Output:

```text
.secret
```

---

## Create Files Using Wildcards?

No.

Wildcards work on existing files.

Example:

```bash
touch *.txt
```

This does **not** create multiple text files.

Instead, specify filenames explicitly.

---

# 3. mkdir

The **`mkdir`** command creates directories.

A directory is simply a container used to organize files.

---

## Syntax

```bash
mkdir directory_name
```

---

## Create One Directory

Example:

```bash
mkdir Projects
```

Verify:

```bash
ls
```

Output:

```text
Projects
```

---

## Create Multiple Directories

Example:

```bash
mkdir Documents Downloads Pictures
```

Output:

```text
Documents
Downloads
Pictures
```

---

## Create Nested Directories

Suppose you want:

```text
Projects
└── Linux
    └── Notes
```

Use:

```bash
mkdir -p Projects/Linux/Notes
```

Directory structure:

```text
Projects
└── Linux
    └── Notes
```

The `-p` option automatically creates parent directories if they don't already exist.

---

## Create Directory Using Absolute Path

Example:

```bash
mkdir /home/student/Test
```

Linux creates:

```text
/home/student/Test
```

---

## Create Directory Using Relative Path

Current directory:

```text
/home/student
```

Command:

```bash
mkdir Projects
```

Result:

```text
/home/student/Projects
```

---

# Common mkdir Options

## `-p`

Creates parent directories automatically.

Example:

```bash
mkdir -p DevOps/Linux/Basics
```

---

## `-v`

Displays each directory as it is created.

Example:

```bash
mkdir -v Test
```

Output:

```text
mkdir: created directory 'Test'
```

---

## Combine Options

Example:

```bash
mkdir -pv Projects/Linux
```

Output:

```text
mkdir: created directory 'Projects'
mkdir: created directory 'Projects/Linux'
```

---

# 4. Real-World Examples

## Example 1

Create a project structure.

```bash
mkdir Project
touch Project/README.md
```

Structure:

```text
Project
└── README.md
```

---

## Example 2

Create student folders.

```bash
mkdir Student1 Student2 Student3
```

---

## Example 3

Create log files.

```bash
touch system.log
touch application.log
touch error.log
```

---

## Example 4

Create a shell script.

```bash
touch backup.sh
```

Later edit it using:

```bash
nano backup.sh
```

---

# 5. Common Mistakes

## Creating an Existing Directory

Command:

```bash
mkdir Documents
```

If the directory already exists:

```text
mkdir: cannot create directory 'Documents': File exists
```

Solution:

Use:

```bash
mkdir -p Documents
```

---

## Creating Files Inside Non-Existing Directories

Incorrect:

```bash
touch Projects/Linux/notes.txt
```

If `Projects/Linux` doesn't exist:

```text
No such file or directory
```

Solution:

```bash
mkdir -p Projects/Linux
touch Projects/Linux/notes.txt
```

---

## Forgetting Quotes Around Spaces

Incorrect:

```bash
touch My Notes.txt
```

Creates:

```text
My
Notes.txt
```

Correct:

```bash
touch "My Notes.txt"
```

Or better:

```text
my_notes.txt
```

---

## Confusing Files and Directories

Incorrect:

```bash
mkdir report.txt
```

This creates a directory named:

```text
report.txt
```

not a file.

To create a file:

```bash
touch report.txt
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `touch file` | Create an empty file |
| `touch file1 file2` | Create multiple files |
| `touch .hidden` | Create a hidden file |
| `mkdir dir` | Create a directory |
| `mkdir dir1 dir2` | Create multiple directories |
| `mkdir -p dir/subdir` | Create nested directories |
| `mkdir -v dir` | Show created directory |
| `mkdir -pv dir/subdir` | Create nested directories with verbose output |

---

# Practice Exercises

## Exercise 1

Create the following files:

```text
notes.txt
report.txt
todo.txt
```

---

## Exercise 2

Create the following hidden files:

```text
.secret
.config
```

Verify them using:

```bash
ls -a
```

---

## Exercise 3

Create the following directory structure:

```text
Linux
├── Commands
└── Notes
```

using a single command.

---

## Exercise 4

Create the following project:

```text
Projects
└── DevOps
    └── Bash
```

using the `-p` option.

---

## Exercise 5

Create these files:

```text
backup.sh
install.sh
cleanup.sh
```

---

## Exercise 6

Create a directory named:

```text
Practice
```

using verbose mode.

---

# Summary

After completing this section, you should be able to:

- Create empty files using `touch`.
- Create multiple files in a single command.
- Create hidden files.
- Understand how `touch` updates timestamps.
- Create directories using `mkdir`.
- Create nested directory structures using `mkdir -p`.
- Use common `mkdir` options such as `-p` and `-v`.
- Avoid common mistakes when creating files and directories.