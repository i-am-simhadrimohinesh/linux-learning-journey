# Linux Permissions (Part 6)

> **Level:** Intermediate  
> **Topic:** Advanced Linux Permissions (SUID, SGID, Sticky Bit)
> **Goal:** Understand Linux special permissions, learn how SUID, SGID, and Sticky Bit work, know when they should be used, and understand their security implications.

---

# 1. Introduction

So far, you've learned about the standard Linux permissions:

- Read (`r`)
- Write (`w`)
- Execute (`x`)

These permissions are sufficient for most files and directories.

However, Linux also provides **special permissions** for advanced administration and security.

These are:

- **SUID (Set User ID)**
- **SGID (Set Group ID)**
- **Sticky Bit**

These permissions modify the normal behavior of executable files and directories.

---

# 2. What are Special Permissions?

Normally, a program runs with the permissions of the user executing it.

Example:

```text
User

↓

Runs script.sh

↓

Program executes with that user's permissions
```

Special permissions can change this behavior.

For example:

- Run a program with the owner's privileges.
- Run with the group's privileges.
- Protect files inside shared directories.

---

# 3. Why are Special Permissions Needed?

Consider the `passwd` command.

Every user can change their own password.

```bash
passwd
```

However, user passwords are stored in:

```text
/etc/shadow
```

Only the **root** user can modify this file.

So how can a normal user change their password?

Linux solves this using **SUID**.

The `passwd` program runs with the permissions of its owner (**root**), allowing it to update `/etc/shadow` securely.

---

# Part 1 – SUID (Set User ID)

---

# 4. What is SUID?

**SUID (Set User ID)** is a special permission applied to executable files.

When an executable has the SUID bit set:

- The program runs with the permissions of the **file owner**, not the user who started it.

---

# 5. Normal Execution vs SUID Execution

### Normal Execution

```text
Alice

↓

Runs program

↓

Program runs as Alice
```

---

### SUID Execution

```text
Alice

↓

Runs program

↓

Program runs as File Owner
```

---

# 6. Viewing SUID

Use:

```bash
ls -l
```

Example:

```text
-rwsr-xr-x
```

Notice:

```text
s
```

replaces the owner's execute (`x`) permission.

---

# 7. Example

Locate the `passwd` command.

```bash
ls -l /usr/bin/passwd
```

Possible output:

```text
-rwsr-xr-x 1 root root 68248 Jul 15 /usr/bin/passwd
```

Interpretation:

- Owner: `root`
- SUID: Enabled
- Any user executing `passwd` temporarily runs it with root privileges.

---

# 8. Setting the SUID Bit

Use:

```bash
chmod u+s filename
```

Example:

```bash
chmod u+s program
```

Verify:

```bash
ls -l program
```

Output:

```text
-rwsr-xr-x
```

---

# 9. Removing the SUID Bit

```bash
chmod u-s filename
```

Example:

```bash
chmod u-s program
```

---

# 10. Security Considerations for SUID

SUID programs run with elevated privileges.

If they contain vulnerabilities, attackers may exploit them to gain unauthorized access.

Best practices:

- Apply SUID only when necessary.
- Avoid creating custom SUID programs unless required.
- Regularly audit SUID executables.

---

# Part 2 – SGID (Set Group ID)

---

# 11. What is SGID?

**SGID (Set Group ID)** is another special permission.

It has **two different behaviors**:

- On executable files
- On directories

---

# 12. SGID on Executable Files

When SGID is set on an executable:

The program runs with the permissions of the file's **group**.

Example:

```text
User

↓

Runs program

↓

Program executes using Group privileges
```

---

# 13. Viewing SGID

Example:

```text
-rwxr-sr-x
```

Notice:

```text
s
```

appears in the **group** execute position.

---

# 14. Setting SGID

```bash
chmod g+s program
```

Verify:

```bash
ls -l program
```

---

# 15. Removing SGID

```bash
chmod g-s program
```

---

# Part 3 – SGID on Directories

---

# 16. Why SGID on Directories?

Normally:

New files inherit the creator's primary group.

Example:

```text
Project/

Owner:

alice

Group:

developers
```

Bob creates:

```text
notes.txt
```

Without SGID:

```text
Group:

bob
```

This can make collaboration difficult.

---

# 17. Directory with SGID

When SGID is applied to a directory:

Every newly created file inherits the **directory's group**, not the creator's primary group.

Example:

```text
Project/

Group:

developers

↓

Bob creates file

↓

Group:

developers
```

This is extremely useful for shared project directories.

---

# 18. Setting SGID on a Directory

```bash
chmod g+s Project/
```

Verify:

```bash
ls -ld Project/
```

Output:

```text
drwxr-sr-x
```

---

# 19. Real-World Example

Software development team:

```text
Project/

↓

developers
```

All new files automatically belong to:

```text
developers
```

No manual group changes are required.

---

# Part 4 – Sticky Bit

---

# 20. What is the Sticky Bit?

The Sticky Bit is used primarily on **directories**.

It prevents users from deleting files owned by other users within a shared directory.

---

# 21. Why is Sticky Bit Needed?

Suppose several users share:

```text
/shared
```

Without the Sticky Bit:

Alice can delete Bob's files.

Bob can delete Charlie's files.

This is undesirable in shared environments.

---

# 22. Sticky Bit Behavior

With the Sticky Bit enabled:

Users can:

- Read files (if permitted)
- Create files (if permitted)

But they **cannot delete or rename files they do not own**, even if the directory is writable.

Only:

- File owner
- Directory owner
- Root

can delete those files.

---

# 23. Viewing the Sticky Bit

Example:

```text
drwxrwxrwt
```

Notice:

```text
t
```

appears in the **others execute** position.

---

# 24. Setting the Sticky Bit

```bash
chmod +t Shared/
```

Verify:

```bash
ls -ld Shared/
```

Output:

```text
drwxrwxrwt
```

---

# 25. Removing the Sticky Bit

```bash
chmod -t Shared/
```

---

# 26. Real-World Example

The `/tmp` directory is one of the most common examples.

View its permissions:

```bash
ls -ld /tmp
```

Typical output:

```text
drwxrwxrwt
```

Explanation:

- Everyone can create temporary files.
- Users cannot delete each other's files.

---

# Part 5 – Summary of Special Permissions

---

# 27. Comparison Table

| Permission | Applies To | Purpose |
|------------|------------|---------|
| **SUID** | Executable files | Run with owner's privileges |
| **SGID** | Executable files | Run with group's privileges |
| **SGID** | Directories | New files inherit directory group |
| **Sticky Bit** | Directories | Prevent users from deleting others' files |

---

# 28. Symbol Representation

| Permission | Symbol in `ls -l` |
|------------|-------------------|
| SUID | `s` in owner's execute position |
| SGID | `s` in group's execute position |
| Sticky Bit | `t` in others' execute position |

---

# 29. Common Commands

| Command | Purpose |
|----------|---------|
| `chmod u+s file` | Enable SUID |
| `chmod u-s file` | Disable SUID |
| `chmod g+s file` | Enable SGID |
| `chmod g-s file` | Disable SGID |
| `chmod g+s dir` | Enable SGID on a directory |
| `chmod +t dir` | Enable Sticky Bit |
| `chmod -t dir` | Disable Sticky Bit |

---

# Part 6 – Common Mistakes

---

# 30. Setting SUID on Non-Executable Files

SUID is meaningful only for executable files.

Applying it to regular text files has no practical effect.

---

# 31. Forgetting SGID on Shared Directories

Without SGID, files created by different users may belong to different groups, complicating collaboration.

---

# 32. Assuming Sticky Bit Prevents Reading

The Sticky Bit **does not** control who can read or write files.

It only restricts **deletion and renaming** within a directory.

---

# 33. Using Special Permissions Unnecessarily

Granting SUID or SGID without a valid reason can introduce security risks.

Only enable these permissions when required.

---

# Quick Reference

| Special Permission | Symbol | Typical Use |
|--------------------|--------|-------------|
| SUID | `s` | `passwd` command |
| SGID | `s` | Shared project directories |
| Sticky Bit | `t` | `/tmp` directory |

---

# Practice Exercises

## Exercise 1

Use `ls -l` to identify a program with the SUID bit set on your system.

---

## Exercise 2

Enable and then remove the SUID bit on a test executable.

---

## Exercise 3

Create a shared directory and enable the SGID bit. Verify that new files inherit the directory's group.

---

## Exercise 4

Enable the Sticky Bit on a test directory and observe its permission string using `ls -ld`.

---

## Exercise 5

Compare the purposes of SUID, SGID, and the Sticky Bit.

---

## Exercise 6

Explain why the `passwd` command requires the SUID bit.

---

## Exercise 7

Describe a real-world scenario where using the Sticky Bit is essential.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of Linux special permissions.
- Explain how **SUID**, **SGID**, and the **Sticky Bit** work.
- Enable and disable these permissions using `chmod`.
- Interpret special permission symbols in `ls -l` output.
- Apply these permissions appropriately in real-world Linux administration while understanding their security implications.