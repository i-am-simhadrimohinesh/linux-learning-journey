# Linux Navigation Commands

> **Level:** Beginner  
> **Topic:** Navigation Commands  
> **Goal:** Learn how to navigate the Linux filesystem using essential navigation commands.

---

# 1. Introduction

Navigating the Linux filesystem is one of the most important skills for every Linux user.

Linux provides several commands that allow you to:

- Know your current location
- View files and directories
- Move between directories
- Visualize the directory structure

The four most commonly used navigation commands are:

- `pwd`
- `ls`
- `cd`
- `tree`

---

# 2. pwd

The **`pwd`** (Print Working Directory) command displays the full path of the current directory.

Whenever you are unsure where you are in the filesystem, use `pwd`.

---

## Syntax

```bash
pwd
```

---

## Example

```bash
pwd
```

Output:

```text
/home/student/Documents
```

This tells you that your current working directory is:

```text
/home/student/Documents
```

---

## Why Use `pwd`?

- Verify your current location.
- Avoid creating files in the wrong directory.
- Useful while writing shell scripts.
- Helps when working on remote servers.

---

# 3. ls

The **`ls`** command lists the contents of a directory.

It is one of the most frequently used Linux commands.

---

## Syntax

```bash
ls
```

---

## Example

```bash
ls
```

Output:

```text
Documents
Downloads
Music
Pictures
Videos
```

---

## Listing Another Directory

```bash
ls /etc
```

Output:

```text
passwd
shadow
hosts
hostname
...
```

---

# Common Options

## Long Listing (`-l`)

Displays detailed information.

```bash
ls -l
```

Example output:

```text
drwxr-xr-x 2 student student 4096 Jul 28 Documents
-rw-r--r-- 1 student student  850 Jul 28 notes.txt
```

---

## Show Hidden Files (`-a`)

Linux hides files beginning with a dot (`.`).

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
```

---

## Human Readable Sizes (`-h`)

Used together with `-l`.

```bash
ls -lh
```

Output:

```text
-rw-r--r-- 1 student student 12K report.pdf
```

---

## Combine Options

```bash
ls -lah
```

This is one of the most commonly used combinations.

It displays:

- Long listing
- Hidden files
- Human-readable file sizes

---

# 4. cd

The **`cd`** (Change Directory) command changes the current working directory.

---

## Syntax

```bash
cd directory_name
```

---

## Move into a Directory

```bash
cd Documents
```

Current directory changes from:

```text
/home/student
```

to:

```text
/home/student/Documents
```

---

## Move to Parent Directory

```bash
cd ..
```

If you are in:

```text
/home/student/Documents
```

you move to:

```text
/home/student
```

---

## Move to Home Directory

```bash
cd
```

or

```bash
cd ~
```

Both commands return you to your home directory.

Example:

```text
/home/student
```

---

## Move Using an Absolute Path

```bash
cd /etc
```

Current directory becomes:

```text
/etc
```

---

## Move Using a Relative Path

Suppose you are in:

```text
/home/student
```

Move to Documents:

```bash
cd Documents
```

---

## Return to Previous Directory

```bash
cd -
```

Example:

```bash
cd /etc
cd /home/student
cd -
```

Output:

```text
/etc
```

This quickly switches back to the previously visited directory.

---

# 5. tree

The **`tree`** command displays directories and files in a tree-like format.

It provides a visual representation of the filesystem.

> **Note:** The `tree` command may not be installed by default on every Linux distribution.

---

## Syntax

```bash
tree
```

---

## Example

```bash
tree
```

Output:

```text
.
├── Documents
│   ├── notes.txt
│   └── report.pdf
├── Downloads
├── Music
└── Pictures
```

---

## Display Another Directory

```bash
tree /etc
```

---

## Show Only Directories

```bash
tree -d
```

Example:

```text
.
├── Documents
├── Downloads
├── Music
└── Pictures
```

---

## Limit Tree Depth

```bash
tree -L 2
```

Example:

```text
.
├── Documents
│   ├── Linux
│   └── Projects
├── Downloads
└── Pictures
```

---

# 6. Typical Navigation Workflow

Suppose you have just opened a terminal.

### Step 1

Check your current directory.

```bash
pwd
```

Output:

```text
/home/student
```

---

### Step 2

View files.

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

### Step 3

Move into Documents.

```bash
cd Documents
```

---

### Step 4

Verify your location.

```bash
pwd
```

Output:

```text
/home/student/Documents
```

---

### Step 5

View the directory structure.

```bash
tree
```

---

### Step 6

Return to the home directory.

```bash
cd ~
```

---

# 7. Common Navigation Shortcuts

| Shortcut | Meaning |
|----------|---------|
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Home directory |
| `/` | Root directory |
| `-` | Previous directory |

---

# 8. Common Mistakes

## Forgetting Spaces

Incorrect:

```bash
cdDocuments
```

Correct:

```bash
cd Documents
```

---

## Wrong Directory Name

Linux filenames are case-sensitive.

Incorrect:

```bash
cd documents
```

Correct:

```bash
cd Documents
```

---

## Using Relative Paths Incorrectly

Current directory:

```text
/home/student
```

Incorrect:

```bash
cd Downloads/file.txt
```

A file is not a directory.

Correct:

```bash
cd Downloads
```

---

## Running `tree` Without Installing It

Some Linux distributions do not install `tree` by default.

Ubuntu/Debian:

```bash
sudo apt install tree
```

Fedora:

```bash
sudo dnf install tree
```

RHEL (with EPEL):

```bash
sudo dnf install tree
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `pwd` | Display current working directory |
| `ls` | List files and directories |
| `ls -l` | Long listing format |
| `ls -a` | Show hidden files |
| `ls -h` | Human-readable file sizes |
| `ls -lah` | Long listing with hidden files and readable sizes |
| `cd directory` | Change directory |
| `cd ..` | Move to parent directory |
| `cd ~` | Go to home directory |
| `cd /path` | Go to an absolute path |
| `cd -` | Return to previous directory |
| `tree` | Display directory structure |
| `tree -d` | Show only directories |
| `tree -L 2` | Limit tree depth |

---

# Practice Exercises

## Exercise 1

Display your current working directory.

---

## Exercise 2

List all files and hidden files in your home directory.

---

## Exercise 3

Navigate to your **Documents** directory and verify your location.

---

## Exercise 4

Move to the parent directory using a command.

---

## Exercise 5

Navigate directly to:

```text
/etc
```

using an absolute path.

---

## Exercise 6

Return to your home directory using both:

```bash
cd
```

and

```bash
cd ~
```

---

## Exercise 7

Install the `tree` command (if necessary) and display your home directory as a tree.

---

## Exercise 8

Use `tree -L 2` to display only two levels of your home directory.

---

# Summary

After completing this section, you should be able to:

- Display your current working directory using `pwd`.
- List files and directories using `ls`.
- Use common `ls` options such as `-l`, `-a`, `-h`, and `-lah`.
- Change directories using `cd`.
- Navigate using absolute and relative paths.
- Move to the parent, home, and previous directories.
- Visualize directory structures using `tree`.
- Confidently navigate the Linux filesystem from the terminal.