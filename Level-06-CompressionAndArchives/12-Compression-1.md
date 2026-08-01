# Linux Compression (Part 1)

> **Level:** Beginner  
> **Topic:** `tar` (Tape Archive)
> **Goal:** Learn how to create, inspect, extract, and manage archive files using the `tar` command, and understand the difference between archiving and compression.

---

# 1. Introduction

When working with Linux systems, it is common to combine multiple files and directories into a **single archive**.

An archive is useful for:

- Creating backups
- Transferring multiple files
- Packaging software
- Sharing project directories
- Preparing files for compression

The most widely used archiving utility in Linux is **`tar`**.

> **Important:** By itself, `tar` **does not compress files**. It only combines multiple files into a single archive.

Compression can be applied later using tools such as:

- `gzip`
- `bzip2`
- `xz`

---

# 2. What is Archiving?

**Archiving** means combining multiple files and directories into a single file while preserving:

- Directory structure
- File names
- Permissions
- Ownership
- Timestamps

Example:

Before archiving:

```text
Project/
├── main.c
├── README.md
├── docs/
│   └── guide.pdf
└── images/
    └── logo.png
```

After archiving:

```text
project_backup.tar
```

Everything is stored inside one archive.

---

# 3. What is `tar`?

`tar` stands for:

```text
Tape Archive
```

Originally, it was designed to store files on magnetic tapes.

Today it is used to:

- Create archives
- Extract archives
- View archive contents
- Backup directories
- Package software

Common archive extension:

```text
.tar
```

---

# 4. Archiving vs Compression

These two concepts are often confused.

| Archiving | Compression |
|-----------|-------------|
| Combines files | Reduces file size |
| Preserves directory structure | Saves storage space |
| Does not reduce size | May significantly reduce size |
| Uses `tar` | Uses `gzip`, `bzip2`, `xz` |

Example:

```text
Documents/
```

↓

Archive

```text
documents.tar
```

↓

Compress

```text
documents.tar.gz
```

---

# 5. How `tar` Works

```text
Files
     │
     ▼
+------------+
|    tar     |
+------------+
     │
     ▼
archive.tar
```

The archive contains every file in one package.

---

# 6. Basic Syntax

```bash
tar [OPTIONS] ARCHIVE FILES
```

Example:

```bash
tar -cvf backup.tar Documents/
```

---

# 7. Understanding Common Options

| Option | Meaning |
|----------|----------|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-t` | List archive contents |
| `-v` | Verbose output |
| `-f` | Archive filename |

These options are usually combined.

Example:

```bash
tar -cvf backup.tar folder/
```

---

# 8. Creating an Archive (`-c`)

Suppose we have:

```text
Project/
├── file1.txt
├── file2.txt
└── notes.pdf
```

Create an archive.

```bash
tar -cvf project.tar Project/
```

Output:

```text
Project/
Project/file1.txt
Project/file2.txt
Project/notes.pdf
```

A new archive appears:

```text
project.tar
```

---

# 9. Verbose Mode (`-v`)

The `-v` option shows every file processed.

Without verbose:

```bash
tar -cf backup.tar Project/
```

No output appears.

---

With verbose:

```bash
tar -cvf backup.tar Project/
```

Output:

```text
Project/
Project/main.c
Project/readme.md
Project/docs/
```

Verbose mode is useful for:

- Monitoring progress
- Debugging archives
- Verifying included files

---

# 10. Archive Filename (`-f`)

The `-f` option specifies the archive file.

Example:

```bash
tar -cvf backup.tar Project/
```

Here:

```text
backup.tar
```

is the archive being created.

Without `-f`, `tar` does not know which archive file to use.

---

# 11. Creating Archives of Multiple Files

Archive several files.

```bash
tar -cvf files.tar file1.txt file2.txt file3.txt
```

Output:

```text
file1.txt

file2.txt

file3.txt
```

---

Archive multiple directories.

```bash
tar -cvf backup.tar Documents Pictures Videos
```

---

# 12. Archiving an Entire Directory

Example:

```bash
tar -cvf home_backup.tar /home/student
```

Output:

```text
/home/student/

/home/student/Documents/

/home/student/Pictures/
```

Everything inside the directory is archived.

---

# 13. Listing Archive Contents (`-t`)

Sometimes you only want to see what is inside an archive.

Use:

```bash
tar -tvf backup.tar
```

Output:

```text
drwxr-xr-x Project/

-rw-r--r-- Project/file1.txt

-rw-r--r-- Project/file2.txt
```

No files are extracted.

---

# 14. Viewing Specific Files

List a specific file.

```bash
tar -tvf backup.tar file1.txt
```

---

List an entire directory.

```bash
tar -tvf backup.tar Project/docs
```

---

# 15. Extracting Archives (`-x`)

Extract an archive.

```bash
tar -xvf backup.tar
```

Output:

```text
Project/

Project/file1.txt

Project/file2.txt
```

The original directory is restored.

---

# 16. Extract to Another Directory

Extract into:

```text
/tmp
```

Use:

```bash
tar -xvf backup.tar -C /tmp
```

Output:

```text
/tmp/Project
```

The archive itself is not modified.

---

# 17. Extract Specific Files

Extract only one file.

```bash
tar -xvf backup.tar Project/file1.txt
```

---

Extract only a directory.

```bash
tar -xvf backup.tar Project/docs
```

---

# 18. Excluding Files

Sometimes backups should ignore certain files.

Example:

```bash
tar --exclude="*.log" -cvf backup.tar Project/
```

All log files are skipped.

---

Exclude directories.

```bash
tar --exclude="cache" -cvf backup.tar Project/
```

---

Multiple exclusions.

```bash
tar \
--exclude="*.log" \
--exclude="cache" \
-cvf backup.tar Project/
```

---

# 19. Real-World Examples

## Example 1

Backup your Documents folder.

```bash
tar -cvf documents.tar Documents/
```

---

## Example 2

Archive multiple project folders.

```bash
tar -cvf projects.tar Project1 Project2 Project3
```

---

## Example 3

View archive contents.

```bash
tar -tvf documents.tar
```

---

## Example 4

Extract a backup.

```bash
tar -xvf documents.tar
```

---

## Example 5

Extract into another location.

```bash
tar -xvf documents.tar -C /backup
```

---

## Example 6

Create a backup excluding log files.

```bash
tar --exclude="*.log" -cvf backup.tar Project/
```

---

# 20. Common Mistakes

## Confusing Archiving with Compression

Creating:

```bash
backup.tar
```

does **not** compress files.

Compression is covered later using:

- `gzip`
- `bzip2`
- `xz`

---

## Forgetting the Archive Name

Incorrect:

```bash
tar -cvf
```

Correct:

```bash
tar -cvf backup.tar folder/
```

---

## Extracting into the Wrong Directory

Always check your current location.

```bash
pwd
```

before extracting.

Or specify a destination.

```bash
tar -xvf backup.tar -C /tmp
```

---

## Forgetting `-f`

Incorrect:

```bash
tar -cv backup.tar folder
```

Correct:

```bash
tar -cvf backup.tar folder
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `tar -cvf archive.tar folder/` | Create an archive |
| `tar -xvf archive.tar` | Extract an archive |
| `tar -tvf archive.tar` | List archive contents |
| `tar -xvf archive.tar -C /tmp` | Extract to another directory |
| `tar --exclude="*.log"` | Exclude matching files |
| `tar -cvf archive.tar file1 file2` | Archive multiple files |

---

# Practice Exercises

## Exercise 1

Create a directory named `project` and add a few files.

Create an archive named:

```text
project.tar
```

---

## Exercise 2

Display the contents of the archive without extracting it.

---

## Exercise 3

Extract the archive into another directory using:

```bash
-C
```

---

## Exercise 4

Create an archive containing multiple directories.

---

## Exercise 5

Create an archive that excludes all `.log` files.

---

## Exercise 6

Extract only a single file from an archive.

---

## Exercise 7

Compare the sizes of:

- Original directory
- `.tar` archive

Observe that archiving alone does **not** reduce file size.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of archiving.
- Explain the difference between archiving and compression.
- Create archives using `tar`.
- Archive files and directories.
- List archive contents without extracting them.
- Extract complete archives or specific files.
- Extract archives to custom locations.
- Exclude unwanted files while creating archives.
- Use `tar` for backups and software packaging.