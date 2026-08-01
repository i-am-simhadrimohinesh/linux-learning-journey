# Linux File & Directory Concepts (Part 1)

> **Level:** Beginner  
> **Topic:** File & Directory Concepts (Part 1)  
> **Goal:** Understand how Linux organizes files and directories, how files should be named, how wildcards work, and how hidden files are used.

---

# 1. Introduction

Everything in Linux is organized using **files** and **directories**.

Before learning commands like `cp`, `mv`, and `rm`, it's important to understand some basic concepts about how Linux stores and identifies files.

In this lesson, you'll learn:

- File naming conventions
- Wildcards
- Hidden files

These concepts are fundamental and are used throughout Linux administration and shell scripting.

---

# 2. File Naming Conventions

A file name is the name assigned to a file or directory.

Linux allows almost any character in a filename, but following good naming conventions makes files easier to manage and avoids command-line issues.

---

## Basic Rules

A filename can contain:

- Letters (`A-Z`, `a-z`)
- Numbers (`0-9`)
- Underscore (`_`)
- Hyphen (`-`)
- Period (`.`)

Examples:

```text
notes.txt
report.pdf
backup.tar.gz
script.sh
project_v1
```

---

## Case Sensitivity

Linux filenames are **case-sensitive**.

This means the following are different files:

```text
Report.txt
report.txt
REPORT.txt
```

Example:

```bash
touch Report.txt
touch report.txt
```

Result:

```text
Report.txt
report.txt
```

Two completely different files are created.

> **Note:** Always pay attention to letter case when typing filenames.

---

## File Extensions

Unlike Windows, Linux does **not** require file extensions to determine a file's type.

For example:

```text
notes
```

is a perfectly valid filename.

However, using extensions makes files easier for users and applications to recognize.

Common examples:

| Extension | Purpose |
|-----------|----------|
| `.txt` | Text file |
| `.pdf` | PDF document |
| `.jpg` | Image |
| `.png` | Image |
| `.sh` | Shell script |
| `.log` | Log file |
| `.conf` | Configuration file |
| `.tar.gz` | Compressed archive |

---

## Recommended Naming Practices

Use meaningful names.

Good:

```text
employee_data.csv
backup_2026.tar.gz
project_notes.md
```

Avoid:

```text
abc.txt
temp1
file
newfile
```

Meaningful names make files easier to identify later.

---

## Avoid Spaces

Linux allows spaces in filenames.

Example:

```text
My Document.txt
```

However, spaces require quoting or escaping.

Example:

```bash
cat "My Document.txt"
```

or

```bash
cat My\ Document.txt
```

Instead, prefer:

```text
my_document.txt
```

or

```text
my-document.txt
```

---

## Avoid Special Characters

Although Linux allows many special characters, avoid using them unless necessary.

Examples:

```text
&
$
!
*
?
<
>
|
;
(
)
```

These characters often have special meanings in the shell.

Good filename:

```text
backup_2026.tar.gz
```

Poor filename:

```text
backup&new?.tar.gz
```

---

## Length of File Names

Linux supports long filenames, but shorter and descriptive names are easier to manage.

Example:

Good:

```text
project_report.pdf
```

Instead of:

```text
project_report_final_final_latest_new_version.pdf
```

---

# 3. Wildcards

Wildcards are special characters used by the shell to match multiple files or directories.

They save time by allowing a single command to work on many files.

For example, instead of typing ten filenames individually, you can use a wildcard.

---

## Common Wildcards

| Wildcard | Meaning |
|-----------|---------|
| `*` | Matches zero or more characters |
| `?` | Matches exactly one character |
| `[]` | Matches one character from a set |

---

# 3.1 Asterisk (`*`)

The asterisk matches **zero or more characters**.

Example directory:

```text
notes.txt
linux.txt
report.txt
image.png
```

Command:

```bash
ls *.txt
```

Output:

```text
linux.txt
notes.txt
report.txt
```

Only `.txt` files are displayed.

---

Another example:

```bash
rm *.log
```

Deletes every file ending with:

```text
.log
```

---

# 3.2 Question Mark (`?`)

The question mark matches **exactly one character**.

Suppose you have:

```text
file1.txt
file2.txt
file3.txt
file10.txt
```

Command:

```bash
ls file?.txt
```

Matches:

```text
file1.txt
file2.txt
file3.txt
```

Does **not** match:

```text
file10.txt
```

because `10` contains two characters.

---

# 3.3 Square Brackets (`[]`)

Square brackets match one character from a specified set.

Example:

```bash
ls file[123].txt
```

Matches:

```text
file1.txt
file2.txt
file3.txt
```

---

You can also specify ranges.

Example:

```bash
ls file[1-5].txt
```

Matches:

```text
file1.txt
file2.txt
file3.txt
file4.txt
file5.txt
```

---

Alphabetical example:

```bash
ls report[a-c].txt
```

Matches:

```text
reporta.txt
reportb.txt
reportc.txt
```

---

## Combining Wildcards

Wildcards can be combined.

Example:

```bash
ls *.sh
```

Lists every shell script.

Example:

```bash
cp *.txt backup/
```

Copies every text file into the **backup** directory.

---

# 4. Hidden Files

Linux treats files beginning with a **dot (`.`)** as hidden files.

These files are normally used to store configuration settings.

Example:

```text
.bashrc
.profile
.gitconfig
.vimrc
```

---

## Why Hidden Files Exist

Hidden files reduce clutter in your home directory while storing important configuration information.

Applications automatically read these files when they start.

For example:

```text
.bashrc
```

contains shell configuration.

---

## Viewing Hidden Files

The normal `ls` command hides them.

```bash
ls
```

Output:

```text
Documents
Downloads
Pictures
```

---

Use:

```bash
ls -a
```

Output:

```text
.
..
.bashrc
.profile
Documents
Downloads
Pictures
```

---

## Special Hidden Entries

Every directory contains two special entries.

### Current Directory

```text
.
```

Represents the current directory.

---

### Parent Directory

```text
..
```

Represents the parent directory.

---

## Creating Hidden Files

Simply begin the filename with a dot.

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

## Common Hidden Files

| File | Purpose |
|------|----------|
| `.bashrc` | Bash shell configuration |
| `.profile` | Login shell configuration |
| `.gitconfig` | Git configuration |
| `.vimrc` | Vim editor settings |
| `.ssh` | SSH keys and configuration |

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| File Naming Convention | Rules and best practices for naming files |
| Case Sensitivity | `File.txt` and `file.txt` are different |
| Wildcards | Match multiple filenames |
| `*` | Zero or more characters |
| `?` | Exactly one character |
| `[]` | Match one character from a set |
| Hidden Files | Files beginning with `.` |
| `ls -a` | Display hidden files |

---

# Practice Exercises

## Exercise 1

Create the following files:

```text
report.txt
notes.txt
linux.txt
```

List only the `.txt` files using a wildcard.

---

## Exercise 2

Create:

```text
file1.txt
file2.txt
file10.txt
```

Use a wildcard that lists only:

```text
file1.txt
file2.txt
```

---

## Exercise 3

Create a hidden file named:

```text
.secret
```

Display it using the appropriate command.

---

## Exercise 4

Identify which of the following are hidden files:

```text
.bashrc
notes.txt
.profile
report.pdf
.gitconfig
```

---

## Exercise 5

Explain why the following are considered different files:

```text
Linux.txt
linux.txt
LINUX.txt
```

---

# Summary

After completing this section, you should be able to:

- Follow good Linux file naming conventions.
- Understand Linux's case-sensitive filenames.
- Use wildcards to match multiple files efficiently.
- Identify and manage hidden files.
- Understand the purpose of configuration files that begin with a dot (`.`).