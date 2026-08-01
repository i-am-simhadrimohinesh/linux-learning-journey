# Linux Compression (Part 3)

> **Level:** Beginner  
> **Topic:** `bzip2`, `bunzip2`, `bzcat`, `xz`, `unxz`, and `xzcat`
> **Goal:** Learn alternative Linux compression utilities, compare their compression ratios and speeds, and understand when to use each format.

---

# 1. Introduction

Although **gzip** is the most commonly used compression utility in Linux, it is **not the only one**.

Linux also provides other compression programs that offer:

- Better compression ratios
- Different compression speeds
- Better storage efficiency
- Improved handling of large files

The two most common alternatives are:

- **bzip2**
- **xz**

Each utility has its own strengths and trade-offs.

---

# 2. Why Multiple Compression Utilities?

No single compression algorithm is best for every situation.

Some prioritize:

- Speed

Others prioritize:

- Smaller file size

Some balance both.

Choosing the right compression utility depends on:

- File size
- Available CPU resources
- Storage requirements
- Transfer speed

---

# 3. Compression Comparison

| Utility | Extension | Speed | Compression Ratio |
|----------|-----------|-------|-------------------|
| `gzip` | `.gz` | Fast | Good |
| `bzip2` | `.bz2` | Medium | Better |
| `xz` | `.xz` | Slow | Excellent |

Generally,

```text
Compression Ratio

gzip
   ↓

bzip2
   ↓

xz
```

gets better,

while

```text
Compression Speed

gzip
   ↓

bzip2
   ↓

xz
```

gets slower.

---

# Part 1 – The `bzip2` Command

---

# 4. What is `bzip2`?

`bzip2` is a lossless compression utility that usually produces **smaller files than gzip**, but takes longer to compress and decompress.

Compressed files use the extension:

```text
.bz2
```

---

# 5. Basic Syntax

Compress:

```bash
bzip2 FILE
```

Decompress:

```bash
bunzip2 FILE.bz2
```

---

# 6. Compressing Files

Suppose we have:

```text
report.txt
```

Compress it.

```bash
bzip2 report.txt
```

Result:

```text
report.txt.bz2
```

The original file is removed.

---

# 7. Decompressing Files

Restore the original.

```bash
bunzip2 report.txt.bz2
```

Result:

```text
report.txt
```

---

You can also use:

```bash
bzip2 -d report.txt.bz2
```

Both commands perform the same task.

---

# 8. Keeping the Original File

Keep the original while compressing.

```bash
bzip2 -k report.txt
```

Result:

```text
report.txt

report.txt.bz2
```

---

Keep the compressed file during extraction.

```bash
bunzip2 -k report.txt.bz2
```

---

# 9. Reading Compressed Files

Display the contents without extracting.

```bash
bzcat report.txt.bz2
```

---

View the first few lines.

```bash
bzcat report.txt.bz2 | head
```

---

Count lines.

```bash
bzcat report.txt.bz2 | wc -l
```

---

Search inside.

```bash
bzcat report.txt.bz2 | grep ERROR
```

---

# 10. Using `tar` with `bzip2`

Instead of:

```bash
tar -cvf archive.tar Project/

bzip2 archive.tar
```

Use:

```bash
tar -cjvf archive.tar.bz2 Project/
```

Options:

| Option | Meaning |
|----------|----------|
| `-c` | Create archive |
| `-j` | Compress using bzip2 |
| `-v` | Verbose |
| `-f` | Archive name |

---

Extract.

```bash
tar -xjvf archive.tar.bz2
```

---

# Part 2 – The `xz` Command

---

# 11. What is `xz`?

`xz` is a modern compression utility designed to provide **very high compression ratios**.

It often creates significantly smaller files than:

- gzip
- bzip2

Compressed files use:

```text
.xz
```

---

# 12. Basic Syntax

Compress.

```bash
xz FILE
```

Decompress.

```bash
unxz FILE.xz
```

---

# 13. Compressing Files

Compress:

```bash
xz backup.log
```

Result:

```text
backup.log.xz
```

---

# 14. Decompressing Files

Restore the original.

```bash
unxz backup.log.xz
```

---

Alternative.

```bash
xz -d backup.log.xz
```

---

# 15. Keeping Original Files

Keep both versions.

```bash
xz -k backup.log
```

---

Restore while keeping the compressed version.

```bash
unxz -k backup.log.xz
```

---

# 16. Reading `.xz` Files

Display contents.

```bash
xzcat backup.log.xz
```

---

Display first lines.

```bash
xzcat backup.log.xz | head
```

---

Count lines.

```bash
xzcat backup.log.xz | wc -l
```

---

Search.

```bash
xzcat backup.log.xz | grep ERROR
```

---

# 17. Using `tar` with `xz`

Create a compressed archive.

```bash
tar -cJvf backup.tar.xz Project/
```

Options:

| Option | Meaning |
|----------|----------|
| `-c` | Create archive |
| `-J` | Compress with xz |
| `-v` | Verbose |
| `-f` | Archive name |

---

Extract.

```bash
tar -xJvf backup.tar.xz
```

---

# Part 3 – Compression Comparison

---

# 18. Example Comparison

Suppose we have:

```text
database.sql
500 MB
```

Approximate results:

| Utility | Output Size |
|----------|-------------|
| gzip | 170 MB |
| bzip2 | 150 MB |
| xz | 120 MB |

These values vary depending on file content.

---

# 19. Speed Comparison

| Utility | Compression | Decompression |
|----------|-------------|---------------|
| gzip | Fast | Fast |
| bzip2 | Medium | Medium |
| xz | Slow | Slow |

---

# 20. Which Should You Use?

Use **gzip** when:

- Speed is important
- Daily backups
- Log compression

---

Use **bzip2** when:

- Better compression is needed
- Speed is less important

---

Use **xz** when:

- Maximum compression is required
- Archiving large datasets
- Long-term storage

---

# 21. Real-World Examples

## Example 1

Compress a report.

```bash
bzip2 report.txt
```

---

## Example 2

Read the compressed report.

```bash
bzcat report.txt.bz2
```

---

## Example 3

Compress a large backup.

```bash
xz backup.tar
```

---

## Example 4

Read the backup.

```bash
xzcat backup.tar.xz
```

---

## Example 5

Create a bzip2 archive.

```bash
tar -cjvf project.tar.bz2 Project/
```

---

## Example 6

Create an xz archive.

```bash
tar -cJvf project.tar.xz Project/
```

---

## Example 7

Extract both archives.

```bash
tar -xjvf project.tar.bz2

tar -xJvf project.tar.xz
```

---

# 22. Common Mistakes

## Compressing Directories Directly

Incorrect:

```bash
bzip2 Project/
```

Correct:

```bash
tar -cjvf Project.tar.bz2 Project/
```

---

Incorrect:

```bash
xz Project/
```

Correct:

```bash
tar -cJvf Project.tar.xz Project/
```

---

## Using `cat` on Compressed Files

Incorrect:

```bash
cat backup.xz
```

Correct:

```bash
xzcat backup.xz
```

---

Incorrect:

```bash
cat backup.bz2
```

Correct:

```bash
bzcat backup.bz2
```

---

## Forgetting That Compression Removes Originals

Unless you specify:

```bash
-k
```

the original file is replaced by the compressed version.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `bzip2 file` | Compress using bzip2 |
| `bunzip2 file.bz2` | Decompress |
| `bzcat file.bz2` | View compressed file |
| `xz file` | Compress using xz |
| `unxz file.xz` | Decompress |
| `xzcat file.xz` | View compressed file |
| `tar -cjvf archive.tar.bz2 dir/` | Create bzip2 archive |
| `tar -xjvf archive.tar.bz2` | Extract bzip2 archive |
| `tar -cJvf archive.tar.xz dir/` | Create xz archive |
| `tar -xJvf archive.tar.xz` | Extract xz archive |

---

# Practice Exercises

## Exercise 1

Compress a text file using `bzip2`.

---

## Exercise 2

Restore the file using `bunzip2`.

---

## Exercise 3

Read a `.bz2` file without extracting it.

---

## Exercise 4

Compress a file using `xz`.

---

## Exercise 5

Read an `.xz` file using `xzcat`.

---

## Exercise 6

Create both:

- `project.tar.bz2`
- `project.tar.xz`

Compare their sizes.

---

## Exercise 7

Extract both archives into separate directories and verify that all files are restored correctly.

---

# Summary

After completing this section, you should be able to:

- Understand the differences between `gzip`, `bzip2`, and `xz`.
- Compress and decompress files using `bzip2` and `xz`.
- Read `.bz2` and `.xz` files without extracting them using `bzcat` and `xzcat`.
- Create and extract `.tar.bz2` and `.tar.xz` archives using `tar`.
- Compare compression ratio versus compression speed.
- Choose the appropriate compression utility based on performance and storage requirements.