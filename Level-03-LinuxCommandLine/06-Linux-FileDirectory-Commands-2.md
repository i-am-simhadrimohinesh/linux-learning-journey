# Linux File & Directory Management Commands (Part 2)

> **Level:** Beginner  
> **Topic:** File & Directory Management Commands (Part 2)  
> **Goal:** Learn how to copy, move, rename, and delete files and directories using Linux file management commands.

---

# 1. Introduction

Once files and directories are created, you often need to:

- Copy them
- Move them
- Rename them
- Delete them

Linux provides the following commands for these operations:

- `cp`
- `mv`
- `rm`
- `rmdir`

These are some of the most frequently used commands in Linux administration.

---

# 2. cp

The **`cp`** (Copy) command creates a duplicate of a file or directory.

The original file remains unchanged.

---

## Syntax

```bash
cp source destination
```

---

## Copy a File

Example:

```bash
cp notes.txt backup.txt
```

Result:

```text
notes.txt
backup.txt
```

Both files contain the same data.

---

## Copy Multiple Files

```bash
cp file1.txt file2.txt Documents/
```

Copies both files into the `Documents` directory.

---

## Copy a Directory

Directories require the **`-r`** (recursive) option.

```bash
cp -r Projects Backup/
```

Result:

```text
Backup/
└── Projects
```

---

## Copy Using Absolute Path

```bash
cp /home/student/report.txt /tmp/
```

---

## Copy Using Relative Path

```bash
cp Documents/report.txt Downloads/
```

---

## Common Options

### `-r`

Copy directories recursively.

```bash
cp -r Project Backup
```

---

### `-i`

Ask before overwriting.

```bash
cp -i report.txt Backup/
```

Example:

```text
cp: overwrite 'Backup/report.txt'?
```

---

### `-v`

Verbose output.

```bash
cp -v notes.txt Backup/
```

Output:

```text
'notes.txt' -> 'Backup/notes.txt'
```

---

### `-u`

Copy only if the source is newer.

```bash
cp -u report.txt Backup/
```

---

# 3. mv

The **`mv`** (Move) command moves files or directories.

It is also used to **rename** files and directories.

---

## Syntax

```bash
mv source destination
```

---

## Move a File

```bash
mv report.txt Documents/
```

Result:

```text
Documents/report.txt
```

The original location no longer contains the file.

---

## Rename a File

```bash
mv report.txt final_report.txt
```

Before:

```text
report.txt
```

After:

```text
final_report.txt
```

---

## Rename a Directory

```bash
mv Project LinuxProject
```

---

## Move Multiple Files

```bash
mv file1.txt file2.txt Downloads/
```

---

## Common Options

### `-i`

Prompt before overwrite.

```bash
mv -i report.txt Backup/
```

---

### `-v`

Verbose output.

```bash
mv -v report.txt Documents/
```

Output:

```text
renamed 'report.txt' -> 'Documents/report.txt'
```

---

### `-n`

Never overwrite existing files.

```bash
mv -n report.txt Backup/
```

---

# 4. rm

The **`rm`** (Remove) command deletes files.

Unlike Windows, deleted files do **not** go to the Recycle Bin.

Deletion is generally permanent.

> **Warning:** Use `rm` carefully. Once a file is removed, recovering it may be difficult or impossible.

---

## Syntax

```bash
rm filename
```

---

## Delete a File

```bash
rm notes.txt
```

---

## Delete Multiple Files

```bash
rm file1.txt file2.txt file3.txt
```

---

## Delete Using Wildcards

```bash
rm *.log
```

Deletes all `.log` files in the current directory.

---

## Delete a Directory Recursively

```bash
rm -r Project
```

Deletes:

- Directory
- Subdirectories
- Files

---

## Force Delete

```bash
rm -f notes.txt
```

Deletes without asking for confirmation.

---

## Recursive Force Delete

```bash
rm -rf Project
```

> **Warning:** `rm -rf` is one of the most dangerous Linux commands. Always double-check the path before pressing **Enter**.

---

## Interactive Delete

```bash
rm -i report.txt
```

Output:

```text
rm: remove regular file 'report.txt'?
```

---

# 5. rmdir

The **`rmdir`** command removes **empty directories only**.

---

## Syntax

```bash
rmdir directory
```

---

## Example

```bash
rmdir EmptyFolder
```

If the directory is empty, it is removed.

---

## Non-Empty Directory

```bash
rmdir Project
```

Output:

```text
rmdir: failed to remove 'Project': Directory not empty
```

Use:

```bash
rm -r Project
```

instead.

---

# 6. Real-World Examples

## Example 1

Create a backup.

```bash
cp report.pdf Backup/
```

---

## Example 2

Organize downloads.

```bash
mv *.pdf Documents/
```

---

## Example 3

Delete temporary files.

```bash
rm *.tmp
```

---

## Example 4

Rename a script.

```bash
mv install.sh setup.sh
```

---

## Example 5

Delete an empty folder.

```bash
rmdir Test
```

---

# 7. Common Mistakes

## Forgetting `-r`

Incorrect:

```bash
cp Project Backup
```

Output:

```text
cp: omitting directory 'Project'
```

Correct:

```bash
cp -r Project Backup
```

---

## Using `rm -rf` Carelessly

Incorrect:

```bash
rm -rf /
```

This can destroy an entire Linux system.

Always verify the target before executing recursive deletion.

---

## Confusing `mv` and `cp`

```bash
cp report.txt Backup/
```

Copies the file.

```bash
mv report.txt Backup/
```

Moves the file.

---

## Using `rmdir` on Non-Empty Directories

Incorrect:

```bash
rmdir Project
```

If files exist inside:

```text
Directory not empty
```

Use:

```bash
rm -r Project
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `cp file dest` | Copy a file |
| `cp -r dir dest` | Copy a directory |
| `cp -i` | Prompt before overwrite |
| `cp -v` | Verbose copy |
| `mv file dest` | Move a file |
| `mv old new` | Rename a file or directory |
| `mv -i` | Prompt before overwrite |
| `mv -v` | Verbose move |
| `rm file` | Delete a file |
| `rm -i file` | Interactive delete |
| `rm -r dir` | Delete a directory recursively |
| `rm -f file` | Force delete |
| `rm -rf dir` | Force delete recursively |
| `rmdir dir` | Remove an empty directory |

---

# Practice Exercises

## Exercise 1

Create a file:

```text
notes.txt
```

Copy it to:

```text
backup.txt
```

---

## Exercise 2

Create a directory:

```text
Projects
```

Copy it into another directory named:

```text
Backup
```

---

## Exercise 3

Rename:

```text
notes.txt
```

to:

```text
linux_notes.txt
```

---

## Exercise 4

Move:

```text
linux_notes.txt
```

into the `Documents` directory.

---

## Exercise 5

Delete a file using:

```bash
rm
```

---

## Exercise 6

Create an empty directory and remove it using:

```bash
rmdir
```

---

## Exercise 7

Create a directory containing files and delete it recursively.

---

# Summary

After completing this section, you should be able to:

- Copy files and directories using `cp`.
- Move and rename files using `mv`.
- Delete files safely using `rm`.
- Understand the risks of `rm -rf`.
- Remove empty directories using `rmdir`.
- Use common command options such as `-r`, `-i`, `-v`, and `-f`.
- Confidently manage files and directories in Linux.