# Linux Permissions (Part 2)

> **Level:** Beginner  
> **Topic:** Viewing Linux File Permissions
> **Goal:** Learn how to view file permissions using `ls -l` and `stat`, understand the permission string, identify file types, ownership, numeric permissions, and calculate permission values.

---

# 1. Introduction

Before changing permissions, you must first know how to **view** them.

Linux provides several commands for viewing permission information.

The most commonly used commands are:

- `ls -l`
- `stat`

These commands display:

- File type
- Permissions
- Owner
- Group
- Size
- Modification time
- Other metadata

---

# Part 1 – Viewing Permissions with `ls -l`

---

# 2. The `ls -l` Command

The `-l` (long listing) option displays detailed information about files and directories.

Syntax:

```bash
ls -l
```

Example:

```bash
ls -l
```

Output:

```text
-rwxr-xr-- 1 alice developers 2048 Aug 2 09:15 script.sh
```

---

# 3. Understanding the Output

Example:

```text
-rwxr-xr-- 1 alice developers 2048 Aug 2 09:15 script.sh
```

Each field has a specific meaning.

| Field | Description |
|---------|-------------|
| `-rwxr-xr--` | File type and permissions |
| `1` | Number of hard links |
| `alice` | Owner |
| `developers` | Group |
| `2048` | File size (bytes) |
| `Aug 2 09:15` | Last modification time |
| `script.sh` | File name |

---

# 4. Long Listing Multiple Files

Example:

```bash
ls -l
```

Output:

```text
-rw-r--r-- 1 alice developers 350 report.txt

drwxr-xr-x 2 alice developers 4096 Projects

-rwxr-xr-x 1 alice developers 210 script.sh
```

Notice that directories begin with:

```text
d
```

while regular files begin with:

```text
-
```

---

# Part 2 – Understanding the Permission String

---

# 5. Permission String Layout

Consider:

```text
-rwxr-xr--
```

It can be divided into sections.

```text
- rwx r-x r--

│ │ │ │ │ │ │ │ │ │

│ └────── Owner ──────┘

│        Group

│               Others
```

---

# 6. Breaking It Down

Example:

```text
-rwxr-xr--
```

| Section | Meaning |
|----------|----------|
| `-` | Regular file |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r--` | Others permissions |

---

# 7. Permission Meaning

Owner:

```text
rwx
```

Can:

- Read ✔
- Write ✔
- Execute ✔

---

Group:

```text
r-x
```

Can:

- Read ✔
- Execute ✔
- Write ✖

---

Others:

```text
r--
```

Can:

- Read ✔
- Write ✖
- Execute ✖

---

# Part 3 – File Type Indicators

---

# 8. First Character

The first character indicates the file type.

Example:

```text
-rwxr-xr-x
```

First character:

```text
-
```

means:

```text
Regular file
```

---

# 9. Common File Type Symbols

| Symbol | File Type |
|----------|-----------|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Socket |

---

# 10. Examples

Regular file:

```text
-rw-r--r--
```

Directory:

```text
drwxr-xr-x
```

Symbolic link:

```text
lrwxrwxrwx
```

---

# Part 4 – Numeric (Octal) Permissions

---

# 11. Permission Values

Each permission has a numeric value.

| Permission | Value |
|-------------|-------|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

---

# 12. Calculating Permissions

Example:

```text
rwx
```

Calculation:

```text
4 + 2 + 1 = 7
```

---

Example:

```text
rw-
```

Calculation:

```text
4 + 2 = 6
```

---

Example:

```text
r-x
```

Calculation:

```text
4 + 1 = 5
```

---

Example:

```text
r--
```

Calculation:

```text
4
```

---

# 13. Common Numeric Permissions

| Symbolic | Numeric |
|-----------|---------|
| `rwx` | 7 |
| `rw-` | 6 |
| `r-x` | 5 |
| `r--` | 4 |
| `-wx` | 3 |
| `-w-` | 2 |
| `--x` | 1 |
| `---` | 0 |

---

# 14. Full Permission Example

Permission string:

```text
rwxr-xr--
```

Calculation:

Owner:

```text
rwx = 7
```

Group:

```text
r-x = 5
```

Others:

```text
r-- = 4
```

Numeric form:

```text
754
```

---

# Part 5 – Viewing Detailed Information with `stat`

---

# 15. The `stat` Command

The `stat` command displays detailed information about a file or directory.

Syntax:

```bash
stat filename
```

Example:

```bash
stat script.sh
```

---

# 16. Sample Output

```text
File: script.sh
Size: 210
Blocks: 8
IO Block: 4096
regular file
Device: 803h/2051d
Inode: 524392
Links: 1
Access: (0755/-rwxr-xr-x)
Uid: (1000/alice)
Gid: (1000/developers)
Access: 2026-08-02 09:10:22
Modify: 2026-08-02 09:15:18
Change: 2026-08-02 09:15:18
Birth: 2026-08-02 09:10:00
```

---

# 17. Important Fields

| Field | Description |
|---------|-------------|
| File | File name |
| Size | File size |
| Inode | Unique inode number |
| Links | Number of hard links |
| Access | Permission string and numeric value |
| UID | Owner |
| GID | Group |
| Access Time | Last read |
| Modify Time | Last content modification |
| Change Time | Last metadata change |

---

# 18. `ls -l` vs `stat`

| Command | Best Used For |
|----------|---------------|
| `ls -l` | Quick permission overview |
| `stat` | Detailed file metadata |

---

# Part 6 – Real-World Examples

---

# 19. Example 1

View permissions for a script.

```bash
ls -l script.sh
```

Output:

```text
-rwxr-xr-x
```

Meaning:

- Owner can read, write, execute.
- Group can read and execute.
- Others can read and execute.

---

# 20. Example 2

View detailed metadata.

```bash
stat report.txt
```

Check:

- Owner
- Group
- Permission bits
- Inode
- Timestamps

---

# 21. Example 3

Determine if an entry is a directory.

```bash
ls -l
```

Output:

```text
drwxr-xr-x
```

The leading `d` confirms it is a directory.

---

# Part 7 – Common Mistakes

---

# 22. Ignoring the First Character

Many beginners focus only on the permission bits.

Always check the **first character** to identify the file type.

---

# 23. Confusing Numeric and Symbolic Permissions

Remember:

```text
rwxr-xr-x
```

is equivalent to:

```text
755
```

---

# 24. Assuming `ls -l` Shows Everything

`ls -l` provides a summary.

For detailed metadata such as inode numbers and timestamps, use:

```bash
stat
```

---

# 25. Misreading Permission Groups

The permission string is divided into three groups of three characters.

Incorrect:

```text
rwxr-xr--
```

Viewed as a single block.

Correct:

```text
rwx | r-x | r--
```

representing:

- Owner
- Group
- Others

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `ls -l` | Display detailed file listing |
| `stat file` | Display detailed file metadata |
| `r` | Read (4) |
| `w` | Write (2) |
| `x` | Execute (1) |
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `600` | `rw-------` |
| `700` | `rwx------` |

---

# Practice Exercises

## Exercise 1

Use `ls -l` to display the permissions of files in your current directory.

---

## Exercise 2

Identify the owner, group, and permission string for a file.

---

## Exercise 3

Convert the following symbolic permissions to numeric form:

- `rw-r--r--`
- `rwxr-x---`
- `rwxrwxr-x`

---

## Exercise 4

Use the `stat` command to display the metadata of a file and identify its inode number.

---

## Exercise 5

Explain the difference between the output of `ls -l` and `stat`.

---

## Exercise 6

List the common file type indicators (`-`, `d`, `l`, etc.) and describe what each represents.

---

## Exercise 7

Interpret the following permission string:

```text
-rwxr----- 1 alice developers 512 Aug 2 script.sh
```

Explain:

- File type
- Owner permissions
- Group permissions
- Others permissions
- Numeric equivalent

---

# Summary

After completing this section, you should be able to:

- View file permissions using `ls -l`.
- Interpret every field in a long directory listing.
- Identify different Linux file types.
- Convert between symbolic and numeric permissions.
- Use `stat` to examine detailed file metadata.
- Read and analyze Linux permission information confidently.