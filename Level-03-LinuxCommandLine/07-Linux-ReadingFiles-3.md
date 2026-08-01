# Linux Reading Files Commands (Part 3)

> **Level:** Beginner  
> **Topic:** File Information Commands  
> **Goal:** Learn how to identify file types and view detailed file metadata using the `file` and `stat` commands.

---

# 1. Introduction

When working with files in Linux, it is often important to know more than just the file name.

You may need to determine:

- What type of file it is
- Its actual format
- File size
- Permissions
- Owner
- Inode number
- Access, modification, and change timestamps

Linux provides two commands for this purpose:

- `file`
- `stat`

These commands are commonly used by system administrators, developers, and security professionals.

---

# 2. file

The **`file`** command identifies the type of a file.

Unlike Windows, Linux does **not** rely solely on file extensions such as `.txt` or `.pdf`.

Instead, it examines the file's contents and metadata to determine its actual type.

---

## Syntax

```bash
file filename
```

---

## Example

```bash
file notes.txt
```

Output:

```text
notes.txt: ASCII text
```

---

## Identify a Shell Script

```bash
file backup.sh
```

Output:

```text
backup.sh: Bourne-Again shell script, ASCII text executable
```

---

## Identify an Image

```bash
file image.png
```

Output:

```text
image.png: PNG image data
```

---

## Identify a PDF

```bash
file report.pdf
```

Output:

```text
report.pdf: PDF document
```

---

## Identify a Directory

```bash
file Documents
```

Output:

```text
Documents: directory
```

---

## Identify Multiple Files

```bash
file notes.txt report.pdf image.png
```

Example output:

```text
notes.txt : ASCII text
report.pdf: PDF document
image.png : PNG image data
```

---

## Why is `file` Useful?

Suppose someone renames:

```text
photo.jpg
```

to

```text
photo.txt
```

Running:

```bash
file photo.txt
```

may still produce:

```text
photo.txt: JPEG image data
```

This shows the file is actually an image, regardless of its extension.

---

## Common Options

### `-b`

Display only the file type without the filename.

```bash
file -b notes.txt
```

Output:

```text
ASCII text
```

---

### `-i`

Display the MIME type.

```bash
file -i report.pdf
```

Output:

```text
report.pdf: application/pdf
```

---

# 3. stat

The **`stat`** command displays detailed information about a file or directory.

It provides metadata such as:

- File size
- Permissions
- Owner
- Group
- Inode number
- Timestamps
- Number of links

---

## Syntax

```bash
stat filename
```

---

## Example

```bash
stat notes.txt
```

Example output:

```text
File: notes.txt
Size: 256
Blocks: 8
IO Block: 4096
regular file
Device: 802h
Inode: 145672
Links: 1
Access: (0644/-rw-r--r--)
Uid: (1000/student)
Gid: (1000/student)

Access: 2026-07-29
Modify: 2026-07-28
Change: 2026-07-29
```

---

# Understanding the Output

## File

```text
File: notes.txt
```

The file being examined.

---

## Size

```text
Size: 256
```

The file size in bytes.

---

## Inode

```text
Inode: 145672
```

The unique identifier used by the Linux filesystem.

---

## Links

```text
Links: 1
```

The number of hard links pointing to the file.

---

## Permissions

```text
-rw-r--r--
```

This represents:

- Owner permissions
- Group permissions
- Others permissions

---

## Owner and Group

```text
Uid: student
Gid: student
```

Shows who owns the file and which group it belongs to.

---

# File Timestamps

Every Linux file has three important timestamps.

---

## Access Time (atime)

The last time the file was read.

Example:

```bash
cat notes.txt
```

Updates the access time.

---

## Modification Time (mtime)

The last time the file contents changed.

Example:

```bash
echo "Linux" >> notes.txt
```

Updates the modification time.

---

## Change Time (ctime)

The last time the file's metadata changed.

Examples:

```bash
chmod 755 notes.txt
```

or

```bash
chown user notes.txt
```

update the change time.

---

# Display Information About a Directory

```bash
stat Documents
```

Example output:

```text
File: Documents
Size: 4096
directory
```

---

# Common Options

## `-c`

Display selected information using a custom format.

Example:

```bash
stat -c "%n %s" notes.txt
```

Output:

```text
notes.txt 256
```

Where:

- `%n` → File name
- `%s` → File size

---

## Display Only File Size

```bash
stat -c "%s" notes.txt
```

---

## Display Only Permissions

```bash
stat -c "%A" notes.txt
```

Output:

```text
-rw-r--r--
```

---

# 4. file vs stat

| Feature | `file` | `stat` |
|----------|---------|---------|
| Identify file type | ✅ | ❌ |
| Display file size | Limited | ✅ |
| Display permissions | ❌ | ✅ |
| Display owner | ❌ | ✅ |
| Display timestamps | ❌ | ✅ |
| Display inode | ❌ | ✅ |
| Display MIME type | ✅ | ❌ |

---

# 5. Real-World Examples

## Example 1

Determine the type of a downloaded file.

```bash
file download
```

---

## Example 2

Verify whether a file is actually a PDF.

```bash
file report.pdf
```

---

## Example 3

Display complete information about a configuration file.

```bash
stat /etc/passwd
```

---

## Example 4

Display only the file size.

```bash
stat -c "%s" backup.tar
```

---

## Example 5

Display file permissions.

```bash
stat -c "%A" script.sh
```

---

# 6. Common Mistakes

## Assuming File Extensions Determine Type

Incorrect assumption:

```text
virus.txt
```

must be a text file.

Instead, verify:

```bash
file virus.txt
```

---

## Confusing `file` with `ls`

```bash
ls
```

Lists filenames.

```bash
file
```

Identifies the file type.

---

## Confusing `stat` with `ls -l`

`ls -l` provides a summary.

`stat` provides detailed metadata.

---

## Misinterpreting Timestamps

Remember:

- **Access** → File was read.
- **Modify** → File contents changed.
- **Change** → File metadata changed.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `file file.txt` | Identify file type |
| `file -b file.txt` | Display only file type |
| `file -i file.txt` | Display MIME type |
| `stat file.txt` | Display detailed metadata |
| `stat -c "%s"` | Display file size |
| `stat -c "%A"` | Display file permissions |
| `stat -c "%n %s"` | Display file name and size |

---

# Practice Exercises

## Exercise 1

Create the following files:

```text
notes.txt
script.sh
image.png
```

Use:

```bash
file
```

to identify their file types.

---

## Exercise 2

Display the MIME type of:

```text
report.pdf
```

using:

```bash
file -i
```

---

## Exercise 3

Use:

```bash
stat notes.txt
```

Identify:

- File size
- Owner
- Permissions
- Inode number

---

## Exercise 4

Modify the file:

```bash
echo "Linux" >> notes.txt
```

Run:

```bash
stat notes.txt
```

Observe which timestamp changes.

---

## Exercise 5

Display only:

- File size
- Permissions

using the `-c` option.

---

# Summary

After completing this section, you should be able to:

- Identify file types using the `file` command.
- Understand how Linux determines file types independently of file extensions.
- Display detailed file metadata using `stat`.
- Interpret file size, permissions, ownership, inode numbers, and timestamps.
- Use common options for both `file` and `stat`.
- Choose between `file` and `stat` based on the information you need.