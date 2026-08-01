# Linux Compression (Part 2)

> **Level:** Beginner  
> **Topic:** `gzip` and `gunzip`
> **Goal:** Learn how to compress and decompress files using `gzip` and `gunzip`, understand compression levels, work with `.gz` files, and combine `tar` with `gzip` to create compressed archives.

---

# 1. Introduction

While `tar` combines multiple files into a single archive, it **does not reduce the file size**.

To save disk space and reduce transfer time, Linux uses **compression utilities**.

One of the most popular compression programs is:

```text
gzip
```

It is:

- Fast
- Efficient
- Available on almost every Linux distribution
- Commonly used for backups and log files

Compressed files created by `gzip` have the extension:

```text
.gz
```

---

# 2. What is Compression?

Compression is the process of reducing the size of a file without losing its data.

Example:

Before compression:

```text
backup.tar
500 MB
```

↓

After compression:

```text
backup.tar.gz
120 MB
```

The data remains the same after decompression.

---

# 3. Why Use Compression?

Compression provides several benefits.

- Saves disk space
- Speeds up file transfers
- Reduces backup storage requirements
- Makes large files easier to share
- Commonly used for log rotation

---

# 4. How `gzip` Works

```text
Original File
       │
       ▼
+-------------+
|    gzip     |
+-------------+
       │
       ▼
file.gz
```

Unlike `tar`, `gzip` compresses **one file at a time**.

---

# 5. Basic Syntax

Compress a file:

```bash
gzip FILE
```

Decompress a file:

```bash
gunzip FILE.gz
```

---

# 6. Compressing a File

Suppose we have:

```text
report.txt
```

Compress it.

```bash
gzip report.txt
```

The original file is replaced with:

```text
report.txt.gz
```

---

Check the directory.

Before:

```text
report.txt
```

After:

```text
report.txt.gz
```

---

# 7. Viewing File Size

Before compression:

```bash
ls -lh report.txt
```

Output:

```text
-rw-r--r-- 2.5M report.txt
```

After compression:

```bash
gzip report.txt
```

Check again.

```bash
ls -lh
```

Output:

```text
-rw-r--r-- 620K report.txt.gz
```

---

# 8. Decompressing Files

Restore the original file.

```bash
gunzip report.txt.gz
```

Output:

```text
report.txt
```

The `.gz` file is removed after decompression.

---

# 9. Using `gzip -d`

Instead of `gunzip`, you can use:

```bash
gzip -d report.txt.gz
```

Both commands perform the same operation.

---

# 10. Keeping the Original File (`-k`)

By default, `gzip` deletes the original file after compression.

To keep both files:

```bash
gzip -k report.txt
```

Result:

```text
report.txt

report.txt.gz
```

---

Decompress while keeping the compressed file.

```bash
gunzip -k report.txt.gz
```

Result:

```text
report.txt

report.txt.gz
```

---

# 11. Compression Levels

`gzip` supports compression levels from **1** to **9**.

| Level | Speed | Compression |
|--------|-------|-------------|
| `-1` | Fastest | Lowest |
| `-5` | Balanced | Medium |
| `-9` | Slowest | Best |

---

Fast compression:

```bash
gzip -1 largefile.log
```

Maximum compression:

```bash
gzip -9 largefile.log
```

---

# 12. Reading Compressed Files

Instead of decompressing a file, read it directly using:

```bash
zcat
```

Example:

```bash
zcat report.txt.gz
```

Display only the first few lines.

```bash
zcat report.txt.gz | head
```

Display the last few lines.

```bash
zcat report.txt.gz | tail
```

Search inside the compressed file.

```bash
zgrep ERROR report.log.gz
```

---

# 13. Compressing Multiple Files

`gzip` compresses each file individually.

Example:

```bash
gzip file1.txt file2.txt file3.txt
```

Result:

```text
file1.txt.gz

file2.txt.gz

file3.txt.gz
```

Each file is compressed separately.

---

# 14. Compressing Directories

`gzip` cannot compress directories directly.

Incorrect:

```bash
gzip Documents/
```

Output:

```text
gzip: Documents is a directory -- ignored
```

Correct approach:

First create an archive.

```bash
tar -cvf documents.tar Documents/
```

Then compress it.

```bash
gzip documents.tar
```

Result:

```text
documents.tar.gz
```

---

# 15. Combining `tar` and `gzip`

Since archiving and compression are separate tasks, they are often combined.

Traditional method:

Create archive.

```bash
tar -cvf backup.tar Project/
```

Compress it.

```bash
gzip backup.tar
```

Result:

```text
backup.tar.gz
```

---

# 16. Using `tar` with `gzip` Directly (`-z`)

`tar` can automatically call `gzip`.

Syntax:

```bash
tar -czvf archive.tar.gz folder/
```

Options:

| Option | Meaning |
|----------|----------|
| `-c` | Create archive |
| `-z` | Compress using gzip |
| `-v` | Verbose output |
| `-f` | Archive filename |

Example:

```bash
tar -czvf project.tar.gz Project/
```

Output:

```text
Project/

Project/main.c

Project/docs/
```

---

# 17. Extracting `.tar.gz` Files

Extract using:

```bash
tar -xzvf project.tar.gz
```

Options:

| Option | Meaning |
|----------|----------|
| `-x` | Extract |
| `-z` | Decompress using gzip |
| `-v` | Verbose |
| `-f` | Archive filename |

---

Extract into another directory.

```bash
tar -xzvf project.tar.gz -C /backup
```

---

# 18. Real-World Examples

## Example 1

Compress a report.

```bash
gzip report.txt
```

---

## Example 2

Restore the report.

```bash
gunzip report.txt.gz
```

---

## Example 3

Keep both versions.

```bash
gzip -k report.txt
```

---

## Example 4

Create a compressed backup.

```bash
tar -czvf backup.tar.gz Documents/
```

---

## Example 5

Extract a compressed backup.

```bash
tar -xzvf backup.tar.gz
```

---

## Example 6

Read a compressed log.

```bash
zcat syslog.gz
```

---

## Example 7

Search inside a compressed log.

```bash
zgrep ERROR syslog.gz
```

---

# 19. Common Mistakes

## Compressing a Directory with `gzip`

Incorrect:

```bash
gzip Project/
```

Correct:

```bash
tar -czvf project.tar.gz Project/
```

---

## Forgetting That `gzip` Removes the Original

After:

```bash
gzip file.txt
```

`file.txt` is replaced by:

```text
file.txt.gz
```

Use:

```bash
gzip -k file.txt
```

if you want to keep the original.

---

## Trying to Compress an Already Compressed File

Running:

```bash
gzip archive.tar.gz
```

provides little or no additional compression.

---

## Using `cat` on a `.gz` File

Incorrect:

```bash
cat report.txt.gz
```

Correct:

```bash
zcat report.txt.gz
```

---

# 20. `gzip` vs `tar`

| Feature | `gzip` | `tar` |
|----------|---------|--------|
| Compress files | ✅ | ❌ |
| Archive files | ❌ | ✅ |
| Compress directories | ❌ | Indirectly (with `-z`) |
| Preserve directory structure | ❌ | ✅ |
| Create single archive | ❌ | ✅ |

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `gzip file.txt` | Compress a file |
| `gunzip file.txt.gz` | Decompress a file |
| `gzip -d file.gz` | Decompress using `gzip` |
| `gzip -k file.txt` | Keep original file |
| `gzip -1 file` | Fast compression |
| `gzip -9 file` | Maximum compression |
| `zcat file.gz` | View compressed file |
| `zgrep pattern file.gz` | Search compressed file |
| `tar -czvf archive.tar.gz folder/` | Create compressed archive |
| `tar -xzvf archive.tar.gz` | Extract compressed archive |

---

# Practice Exercises

## Exercise 1

Compress a text file using `gzip`.

---

## Exercise 2

Restore the compressed file using `gunzip`.

---

## Exercise 3

Compress a file while keeping the original.

---

## Exercise 4

Compress a large file using the maximum compression level.

---

## Exercise 5

Create a `.tar.gz` archive of your home directory.

---

## Exercise 6

Extract a `.tar.gz` archive into a new directory.

---

## Exercise 7

Read a compressed log file using `zcat` and search for the word **ERROR** using `zgrep`.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of file compression.
- Compress and decompress files using `gzip` and `gunzip`.
- Use different compression levels for speed or compression ratio.
- Keep original files during compression or decompression.
- Read and search compressed files using `zcat` and `zgrep`.
- Combine `tar` and `gzip` to create compressed backup archives.
- Extract `.tar.gz` archives efficiently.
- Choose when to use `gzip` alone and when to combine it with `tar`.