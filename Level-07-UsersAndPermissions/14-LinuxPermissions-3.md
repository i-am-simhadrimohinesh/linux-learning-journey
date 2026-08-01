# Linux Permissions (Part 3)

> **Level:** Beginner  
> **Topic:** Changing Permissions with `chmod`
> **Goal:** Learn how to modify Linux file and directory permissions using the `chmod` command, understand symbolic and numeric modes, recursive permission changes, and common permission sets.

---

# 1. Introduction

Viewing permissions is important, but Linux administrators frequently need to **change** them.

The primary command used for changing permissions is:

```text
chmod
```

`chmod` stands for:

```text
Change Mode
```

It allows you to:

- Grant permissions
- Remove permissions
- Set exact permissions
- Modify permissions recursively

---

# Part 1 – Understanding `chmod`

---

# 2. What is `chmod`?

`chmod` changes the permission bits of files and directories.

Syntax:

```bash
chmod [options] mode file
```

Example:

```bash
chmod 755 script.sh
```

---

# 3. Two Ways to Use `chmod`

Linux supports two methods.

| Method | Example |
|----------|----------|
| Symbolic Mode | `chmod u+x file` |
| Numeric (Octal) Mode | `chmod 755 file` |

Both methods achieve the same goal but use different notation.

---

# 4. When Should You Use Each?

Use **symbolic mode** when you want to:

- Add permissions
- Remove permissions
- Modify specific permission classes

Use **numeric mode** when you want to:

- Set an exact permission value

---

# Part 2 – Symbolic Mode

---

# 5. Symbolic Notation

Symbolic mode uses letters to represent users and permissions.

### User Classes

| Symbol | Meaning |
|---------|----------|
| `u` | User (Owner) |
| `g` | Group |
| `o` | Others |
| `a` | All users |

---

### Operators

| Symbol | Meaning |
|---------|----------|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

---

### Permissions

| Symbol | Meaning |
|---------|----------|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

---

# 6. Add Execute Permission

Make a script executable.

```bash
chmod u+x script.sh
```

Meaning:

```text
Owner gains Execute permission.
```

---

# 7. Remove Write Permission

Remove write access for the group.

```bash
chmod g-w report.txt
```

---

# 8. Add Read Permission for Others

```bash
chmod o+r notes.txt
```

---

# 9. Grant Execute Permission to Everyone

```bash
chmod a+x script.sh
```

Equivalent to:

```text
Owner

Group

Others

↓

All receive Execute permission
```

---

# 10. Set Exact Permissions Symbolically

Instead of adding or removing permissions, replace them completely.

Example:

```bash
chmod u=rw,g=r,o= report.txt
```

Result:

Owner:

```text
rw-
```

Group:

```text
r--
```

Others:

```text
---
```

---

# Part 3 – Numeric (Octal) Mode

---

# 11. Numeric Permission Values

Each permission has a numeric value.

| Permission | Value |
|-------------|-------|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

---

# 12. Calculating Permission Values

| Symbolic | Calculation | Numeric |
|-----------|-------------|---------|
| `rwx` | 4+2+1 | 7 |
| `rw-` | 4+2 | 6 |
| `r-x` | 4+1 | 5 |
| `r--` | 4 | 4 |
| `---` | 0 | 0 |

---

# 13. Setting Permissions

Example:

```bash
chmod 755 script.sh
```

Calculation:

```text
Owner

7

↓

rwx

Group

5

↓

r-x

Others

5

↓

r-x
```

Result:

```text
rwxr-xr-x
```

---

# 14. Another Example

```bash
chmod 644 report.txt
```

Result:

```text
rw-r--r--
```

Owner:

```text
Read

Write
```

Group:

```text
Read
```

Others:

```text
Read
```

---

# 15. Example

```bash
chmod 600 secrets.txt
```

Result:

```text
rw-------
```

Only the owner can read and write the file.

---

# Part 4 – Common Permission Sets

---

# 16. Permission 777

```bash
chmod 777 file
```

Permissions:

```text
rwxrwxrwx
```

Everyone can:

- Read
- Write
- Execute

⚠ **Avoid using `777`** unless absolutely necessary, as it grants full access to everyone.

---

# 17. Permission 755

```bash
chmod 755 script.sh
```

Permissions:

```text
rwxr-xr-x
```

Owner:

- Read
- Write
- Execute

Group:

- Read
- Execute

Others:

- Read
- Execute

This is commonly used for executable scripts and directories.

---

# 18. Permission 700

```bash
chmod 700 private.sh
```

Permissions:

```text
rwx------
```

Only the owner has access.

---

# 19. Permission 644

```bash
chmod 644 document.txt
```

Permissions:

```text
rw-r--r--
```

Common for text files and configuration files.

---

# 20. Permission 600

```bash
chmod 600 id_rsa
```

Permissions:

```text
rw-------
```

Often used for:

- SSH private keys
- Password files
- Sensitive configuration files

---

# Part 5 – Recursive Permission Changes

---

# 21. The `-R` Option

Apply permission changes recursively.

Syntax:

```bash
chmod -R mode directory
```

---

# 22. Example

```bash
chmod -R 755 Projects/
```

Every file and subdirectory inside `Projects` receives the new permissions.

---

# 23. Use with Caution

Recursive changes affect **all** nested files and directories.

Always verify the target before running:

```bash
chmod -R
```

---

# Part 6 – Real-World Examples

---

# 24. Make a Script Executable

```bash
chmod +x backup.sh
```

Verify:

```bash
ls -l backup.sh
```

Output:

```text
-rwxr-xr-x
```

---

# 25. Protect a Private File

```bash
chmod 600 secrets.txt
```

Only the owner can access it.

---

# 26. Share a Project Directory

```bash
chmod 775 project/
```

Owner and group can modify files.

Others have read and execute permissions.

---

# 27. Remove Write Access

```bash
chmod go-w report.txt
```

This removes write permission from both:

- Group
- Others

---

# Part 7 – Common Mistakes

---

# 28. Using `777` Everywhere

Incorrect:

```bash
chmod 777 important_file
```

This allows any user to modify or delete the file.

Prefer the least permissive setting required.

---

# 29. Forgetting Execute Permission

A shell script without execute permission cannot be run directly.

Incorrect:

```bash
./script.sh
```

Output:

```text
Permission denied
```

Correct:

```bash
chmod +x script.sh
```

---

# 30. Applying Recursive Changes Unintentionally

Running:

```bash
chmod -R 777 /
```

would be catastrophic.

Always confirm the directory before using the `-R` option.

---

# 31. Mixing Symbolic and Numeric Modes

Remember:

```bash
chmod u+x file
```

adds execute permission.

```bash
chmod 755 file
```

sets the complete permission set.

The second command replaces the previous permissions entirely.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `chmod 755 file` | Set permissions to `rwxr-xr-x` |
| `chmod 644 file` | Set permissions to `rw-r--r--` |
| `chmod 600 file` | Owner read/write only |
| `chmod 700 file` | Owner full access only |
| `chmod u+x file` | Add execute permission to owner |
| `chmod g-w file` | Remove write permission from group |
| `chmod o+r file` | Add read permission to others |
| `chmod a+x file` | Add execute permission for everyone |
| `chmod -R 755 dir` | Recursively change permissions |

---

# Practice Exercises

## Exercise 1

Use symbolic mode to add execute permission for the owner of a script.

---

## Exercise 2

Remove write permission from the group for a file.

---

## Exercise 3

Set the permissions of a file to:

```text
rw-r-----
```

using numeric mode.

---

## Exercise 4

Assign `755` permissions to a directory and explain what each permission means.

---

## Exercise 5

Use the `-R` option to change the permissions of a test directory and verify the results with `ls -l`.

---

## Exercise 6

Compare symbolic mode and numeric mode. When would you use each?

---

## Exercise 7

Explain why using `chmod 777` on important files is considered a security risk.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of the `chmod` command.
- Use both symbolic and numeric modes to modify permissions.
- Calculate octal permission values.
- Apply common permission sets such as `755`, `644`, `700`, and `600`.
- Change permissions recursively using the `-R` option.
- Follow best practices for securely managing Linux file permissions.