# Linux Compression (Part 4)

> **Level:** Beginner  
> **Topic:** `zip` and `unzip`
> **Goal:** Learn how to create, manage, and extract ZIP archives in Linux, understand recursive compression, password protection, updating archives, and compare ZIP with `tar`.

---

# 1. Introduction

The **ZIP** format is one of the most widely used archive formats across different operating systems.

Unlike `tar`, which only archives files unless combined with a compression utility, **ZIP performs both archiving and compression simultaneously**.

ZIP files are commonly used for:

- Sharing files over email
- Downloadable software packages
- Cross-platform compatibility
- Backups
- Cloud storage

ZIP archives use the extension:

```text
.zip
```

---

# 2. What is ZIP?

ZIP is a file format that:

- Combines multiple files
- Compresses them
- Preserves directory structure
- Can optionally encrypt archives

Example:

Before:

```text
Project/
├── main.c
├── README.md
├── docs/
└── images/
```

After:

```text
Project.zip
```

---

# 3. ZIP vs TAR

| Feature | zip | tar |
|---------|-----|-----|
| Creates archive | ✅ | ✅ |
| Compresses data | ✅ | ❌ (unless combined with gzip, bzip2, xz) |
| Windows compatible | ✅ | Limited |
| Password protection | ✅ | No |
| Preserve permissions | Partial | Excellent |

---

# 4. Basic Syntax

Create archive

```bash
zip archive.zip files
```

Extract archive

```bash
unzip archive.zip
```

---

# Part 1 – Creating ZIP Archives

---

# 5. Compressing a Single File

Suppose:

```text
report.txt
```

Compress it.

```bash
zip report.zip report.txt
```

Output:

```text
adding: report.txt (deflated 67%)
```

Result:

```text
report.zip
```

---

# 6. Compressing Multiple Files

```bash
zip documents.zip file1.txt file2.txt file3.txt
```

Output:

```text
adding: file1.txt

adding: file2.txt

adding: file3.txt
```

---

# 7. Compressing an Entire Directory

Directories require the recursive option:

```bash
zip -r project.zip Project/
```

Output:

```text
adding: Project/

adding: Project/main.c

adding: Project/docs/

adding: Project/images/
```

The `-r` option means:

```text
Recursive
```

Without it, directories are ignored.

---

# 8. Viewing ZIP File Size

Before compression:

```text
Project/
150 MB
```

After:

```text
project.zip
48 MB
```

The actual compression depends on file contents.

---

# Part 2 – Viewing ZIP Archives

---

# 9. Listing Archive Contents

View contents without extracting.

```bash
unzip -l project.zip
```

Example:

```text
Length Name

1250 Project/main.c

950 README.md

4020 docs/manual.pdf
```

No files are extracted.

---

# 10. Testing Archive Integrity

Verify that a ZIP archive is not corrupted.

```bash
unzip -t project.zip
```

Output:

```text
testing: Project/main.c OK

testing: README.md OK

No errors detected.
```

---

# Part 3 – Extracting ZIP Archives

---

# 11. Extract Everything

```bash
unzip project.zip
```

Output:

```text
inflating: Project/main.c

inflating: README.md

inflating: docs/manual.pdf
```

---

# 12. Extract to Another Directory

```bash
unzip project.zip -d /backup
```

Files are restored inside:

```text
/backup/
```

---

# 13. Extract Specific Files

Extract only one file.

```bash
unzip project.zip README.md
```

---

Extract an entire directory.

```bash
unzip project.zip "docs/*"
```

---

# Part 4 – Updating ZIP Archives

---

# 14. Add New Files

Suppose:

```text
notes.txt
```

Add it.

```bash
zip project.zip notes.txt
```

Only the new file is added.

---

# 15. Update Existing Files

Update files that have changed.

```bash
zip -u project.zip *.txt
```

Only modified files are updated.

---

# 16. Delete Files from an Archive

Remove:

```text
notes.txt
```

```bash
zip -d project.zip notes.txt
```

---

# Part 5 – Password Protection

---

# 17. Creating Password-Protected Archives

```bash
zip -e secret.zip confidential.txt
```

The terminal asks:

```text
Enter password:
```

Then:

```text
Verify password:
```

The archive is encrypted.

---

# 18. Extracting Encrypted Archives

```bash
unzip secret.zip
```

The password is requested before extraction.

---

# Part 6 – Compression Levels

---

# 19. Maximum Compression

```bash
zip -9 backup.zip backup.sql
```

---

# 20. Fast Compression

```bash
zip -1 backup.zip backup.sql
```

---

# 21. No Compression

Store files without compression.

```bash
zip -0 backup.zip backup.sql
```

Useful when files are already compressed.

---

# Part 7 – Real-World Examples

---

# 22. Backup Documents

```bash
zip -r documents.zip Documents/
```

---

# 23. Package a Software Project

```bash
zip -r project.zip Project/
```

---

# 24. Share Photos

```bash
zip -r vacation.zip Pictures/
```

---

# 25. Password-Protect Financial Files

```bash
zip -er finance.zip Finance/
```

---

# 26. Verify Archive

```bash
unzip -t finance.zip
```

---

# 27. Extract to USB Drive

```bash
unzip project.zip -d /media/usb
```

---

# Part 8 – ZIP vs TAR

---

# 28. Comparison

| Feature | ZIP | TAR |
|----------|-----|-----|
| Archive files | ✅ | ✅ |
| Compress files | ✅ | ❌ |
| Password support | ✅ | ❌ |
| Linux native | Partial | ✅ |
| Windows support | Excellent | Limited |
| Preserve permissions | Limited | Excellent |
| Common for backups | Sometimes | Yes |

---

# 29. When to Use ZIP

Choose ZIP when:

- Sharing files with Windows users
- Sending email attachments
- Uploading documents
- Password protection is required
- Cross-platform compatibility matters

---

Choose TAR when:

- Backing up Linux systems
- Preserving permissions and ownership
- Archiving system files
- Creating software packages

---

# 30. Common Mistakes

## Forgetting Recursive Mode

Incorrect:

```bash
zip project.zip Project/
```

Correct:

```bash
zip -r project.zip Project/
```

---

## Assuming ZIP Preserves Linux Permissions Perfectly

ZIP is designed primarily for portability.

For Linux system backups, prefer:

```bash
tar
```

---

## Forgetting Destination Directory

Instead of:

```bash
unzip project.zip
```

Use:

```bash
unzip project.zip -d /backup
```

when extracting elsewhere.

---

## Using ZIP for Large Linux Backups

Better approach:

```bash
tar -czvf backup.tar.gz /
```

rather than:

```bash
zip -r backup.zip /
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `zip archive.zip file` | Compress one file |
| `zip -r archive.zip dir/` | Compress directory |
| `zip -9 archive.zip file` | Maximum compression |
| `zip -1 archive.zip file` | Fast compression |
| `zip -0 archive.zip file` | No compression |
| `zip -u archive.zip file` | Update archive |
| `zip -d archive.zip file` | Delete file from archive |
| `zip -e archive.zip file` | Encrypt archive |
| `unzip archive.zip` | Extract archive |
| `unzip archive.zip -d dir` | Extract to directory |
| `unzip -l archive.zip` | List archive contents |
| `unzip -t archive.zip` | Test archive integrity |

---

# Practice Exercises

## Exercise 1

Compress a text file into a ZIP archive.

---

## Exercise 2

Compress an entire directory using recursive mode.

---

## Exercise 3

List the contents of a ZIP archive without extracting it.

---

## Exercise 4

Extract a ZIP archive into a new directory.

---

## Exercise 5

Create a password-protected ZIP archive.

---

## Exercise 6

Update an existing ZIP archive with a modified file.

---

## Exercise 7

Delete a file from a ZIP archive and verify that it has been removed.

---

# Summary

After completing this section, you should be able to:

- Create ZIP archives containing files and directories.
- Extract ZIP archives to the current or a custom directory.
- List archive contents without extraction.
- Update and delete files inside ZIP archives.
- Create password-protected ZIP files.
- Choose appropriate compression levels.
- Verify ZIP archive integrity.
- Understand when to use ZIP instead of TAR for file sharing and backups.