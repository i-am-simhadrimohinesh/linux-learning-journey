# Linux Permissions (Part 5)

> **Level:** Beginner  
> **Topic:** Default File Permissions with `umask`
> **Goal:** Understand how Linux assigns default permissions to newly created files and directories, learn how `umask` works, calculate effective permissions, and configure default permission settings.

---

# 1. Introduction

Whenever you create a new file or directory in Linux, it automatically receives a set of permissions.

For example:

```bash
touch notes.txt
mkdir Projects
```

Even though you didn't specify any permissions, Linux assigned them automatically.

This happens because of a setting called the **umask**.

The **umask** determines which permissions are **removed** from the default permissions when new files and directories are created.

---

# Part 1 – What is `umask`?

---

# 2. Understanding `umask`

`umask` stands for:

```text
User File Creation Mask
```

It specifies which permission bits should **not** be granted to newly created files and directories.

Think of it as a filter.

```text
Default Permissions

↓

umask removes permissions

↓

Final Permissions
```

---

# 3. Why Does Linux Use `umask`?

If Linux gave every new file full permissions, it would create serious security risks.

For example:

```text
New File

↓

rwxrwxrwx
```

Anyone could:

- Read it
- Modify it
- Execute it

Instead, Linux removes unnecessary permissions using the umask.

---

# Part 2 – Default Permissions

---

# 4. Default File Permissions

Linux starts with these default permissions for **regular files**:

```text
666

↓

rw-rw-rw-
```

Notice:

Files do **not** receive execute (`x`) permission by default.

---

# 5. Why Not 777 for Files?

Regular files are assumed to contain data, not executable programs.

Therefore:

```text
666

↓

rw-rw-rw-
```

instead of:

```text
777

↓

rwxrwxrwx
```

If a file should be executable, you must grant execute permission manually using `chmod`.

---

# 6. Default Directory Permissions

Directories begin with:

```text
777

↓

rwxrwxrwx
```

Directories need execute permission to allow users to enter and access them.

---

# Part 3 – Viewing the Current `umask`

---

# 7. Display the Current `umask`

Use:

```bash
umask
```

Example output:

```text
0022
```

The leading zero is optional.

You may also see:

```text
022
```

Both represent the same value.

---

# 8. Display in Symbolic Form

Use:

```bash
umask -S
```

Example:

```text
u=rwx,g=rx,o=rx
```

This shows the resulting permissions more clearly.

---

# Part 4 – Calculating Effective Permissions

---

# 9. How `umask` Works

The umask removes permissions from the default values.

Formula:

```text
Default Permissions

−

umask

=

Effective Permissions
```

---

# 10. Example – `umask 022`

For files:

```text
666

-

022

=

644
```

Result:

```text
rw-r--r--
```

For directories:

```text
777

-

022

=

755
```

Result:

```text
rwxr-xr-x
```

---

# 11. Example – `umask 027`

Files:

```text
666

-

027

=

640
```

Permissions:

```text
rw-r-----
```

Directories:

```text
777

-

027

=

750
```

Permissions:

```text
rwxr-x---
```

---

# 12. Example – `umask 077`

Files:

```text
666

-

077

=

600
```

Directories:

```text
777

-

077

=

700
```

Only the owner has access.

This is commonly used for sensitive environments.

---

# Part 5 – Setting the `umask`

---

# 13. Temporarily Change the `umask`

Set the umask for the current shell session.

Example:

```bash
umask 027
```

Verify:

```bash
umask
```

Output:

```text
027
```

This change lasts only for the current session.

---

# 14. Test the New `umask`

Create a file.

```bash
touch test.txt
```

Check its permissions.

```bash
ls -l test.txt
```

Output:

```text
-rw-r-----
```

Create a directory.

```bash
mkdir TestDir
```

Check:

```bash
ls -ld TestDir
```

Output:

```text
drwxr-x---
```

---

# Part 6 – Permanent `umask`

---

# 15. Configure `umask` Permanently

To make the umask persistent, add it to your shell's startup file.

For Bash users:

```bash
~/.bashrc
```

or

```bash
~/.profile
```

Example entry:

```bash
umask 027
```

Reload the configuration.

```bash
source ~/.bashrc
```

---

# 16. System-Wide `umask`

Administrators can configure a default umask for all users.

Common configuration files include:

```text
/etc/profile
```

or

```text
/etc/login.defs
```

The exact location may vary depending on the Linux distribution.

---

# Part 7 – Common `umask` Values

---

# 17. `umask 022`

Result:

Files:

```text
644
```

Directories:

```text
755
```

Most common default for personal systems.

---

# 18. `umask 027`

Result:

Files:

```text
640
```

Directories:

```text
750
```

Suitable for shared organizational environments.

---

# 19. `umask 077`

Result:

Files:

```text
600
```

Directories:

```text
700
```

Used for highly confidential data.

---

# 20. Comparison Table

| Umask | Files | Directories | Typical Use |
|--------|-------|-------------|-------------|
| `022` | `644` | `755` | General-purpose systems |
| `027` | `640` | `750` | Team environments |
| `077` | `600` | `700` | High-security systems |

---

# Part 8 – Real-World Examples

---

# 21. Example 1 – Personal Laptop

```bash
umask 022
```

Allows others to read your files but not modify them.

---

# 22. Example 2 – Company Server

```bash
umask 027
```

Only the owner and group can access newly created files.

---

# 23. Example 3 – Confidential Data

```bash
umask 077
```

Only the file owner has access.

Suitable for:

- SSH keys
- Financial records
- Backup encryption keys

---

# Part 9 – Common Mistakes

---

# 24. Thinking `umask` Adds Permissions

Incorrect:

```text
umask grants permissions.
```

Correct:

`umask` **removes** permissions from the default values.

---

# 25. Forgetting That Files Start with 666

Regular files start with:

```text
666
```

Directories start with:

```text
777
```

This difference is important when calculating effective permissions.

---

# 26. Assuming `umask` Changes Existing Files

Changing the umask does **not** affect files that already exist.

It only applies to **newly created** files and directories.

---

# 27. Using an Overly Restrictive `umask`

For example:

```bash
umask 077
```

This may prevent other users or applications from accessing files that need to be shared.

Choose a umask appropriate for your environment.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `umask` | Display current umask |
| `umask -S` | Display symbolic umask |
| `umask 022` | Set umask for current session |
| `touch file` | Create a new file |
| `mkdir dir` | Create a new directory |
| `source ~/.bashrc` | Reload shell configuration |

---

# Practice Exercises

## Exercise 1

Display your current umask using both numeric and symbolic formats.

---

## Exercise 2

Set the umask to `027` and create a new file and directory.

Verify their permissions using `ls -l` and `ls -ld`.

---

## Exercise 3

Calculate the resulting permissions for:

- Files with `umask 022`
- Directories with `umask 022`

---

## Exercise 4

Repeat the calculation for:

- `umask 027`
- `umask 077`

---

## Exercise 5

Configure a permanent umask in your shell configuration file and verify that it is applied in a new terminal session.

---

## Exercise 6

Explain why regular files start with `666` while directories start with `777`.

---

## Exercise 7

Compare the security implications of using:

- `umask 022`
- `umask 027`
- `umask 077`

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of the `umask` command.
- Explain how Linux assigns default permissions to new files and directories.
- Calculate effective permissions using different umask values.
- View and modify the current umask.
- Configure temporary and permanent umask settings.
- Choose an appropriate umask based on security and collaboration requirements.