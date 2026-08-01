# Linux Permissions (Part 4)

> **Level:** Beginner  
> **Topic:** File Ownership (`chown` and `chgrp`)
> **Goal:** Learn how Linux file ownership works, understand user and group ownership, and manage ownership using the `chown` and `chgrp` commands.

---

# 1. Introduction

Linux permissions determine **what actions** users can perform on files and directories.

Ownership determines **who those permissions apply to**.

Every file and directory in Linux has:

- One **Owner**
- One **Group**

Ownership is one of the core components of Linux security.

Administrators frequently change ownership when:

- Creating user accounts
- Sharing project directories
- Restoring backups
- Managing web servers
- Transferring files between users

Linux provides two commands for ownership management:

- `chown`
- `chgrp`

---

# Part 1 – Understanding Ownership

---

# 2. File Ownership

Every file belongs to exactly one user.

Example:

```text
report.txt

↓

Owner:

alice
```

The owner is usually the user who created the file.

---

# 3. Group Ownership

Every file also belongs to one group.

Example:

```text
report.txt

↓

Group:

developers
```

Members of the group receive permissions based on the file's group permissions.

---

# 4. Viewing Ownership

Use:

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 alice developers 850 report.txt
```

Owner:

```text
alice
```

Group:

```text
developers
```

---

# 5. Why Ownership Matters

Suppose Alice creates:

```text
project.docx
```

Ownership:

```text
Owner

↓

alice

Group

↓

developers
```

If Bob joins the `developers` group, he receives the permissions assigned to that group.

---

# Part 2 – The `chown` Command

---

# 6. What is `chown`?

`chown` stands for:

```text
Change Owner
```

It changes:

- File owner
- File owner and group together

Syntax:

```bash
chown [options] owner file
```

Only the **root user** (or users with `sudo` privileges) can change the owner of a file.

---

# 7. Change File Owner

Suppose:

```text
report.txt
```

belongs to:

```text
alice
```

Transfer ownership to John.

```bash
sudo chown john report.txt
```

Verify:

```bash
ls -l report.txt
```

Output:

```text
-rw-r--r-- 1 john developers 850 report.txt
```

---

# 8. Change Owner of Multiple Files

Example:

```bash
sudo chown john file1 file2 file3
```

All listed files now belong to:

```text
john
```

---

# 9. Change Owner Recursively

Use:

```bash
sudo chown -R john Projects/
```

Every file and directory inside `Projects/` becomes owned by `john`.

---

# Part 3 – Changing Owner and Group Together

---

# 10. Change Owner and Group

Syntax:

```bash
sudo chown owner:group file
```

Example:

```bash
sudo chown alice:developers report.txt
```

Result:

Owner:

```text
alice
```

Group:

```text
developers
```

---

# 11. Recursive Owner and Group Change

```bash
sudo chown -R alice:developers Project/
```

Everything inside the directory inherits the new owner and group.

---

# 12. Change Only the Group Using `chown`

You can leave the owner unchanged.

Example:

```bash
sudo chown :developers report.txt
```

Only the group changes.

---

# Part 4 – The `chgrp` Command

---

# 13. What is `chgrp`?

`chgrp` stands for:

```text
Change Group
```

It changes only the group ownership of a file or directory.

Syntax:

```bash
chgrp [options] group file
```

---

# 14. Change File Group

Example:

```bash
sudo chgrp developers report.txt
```

Verify:

```bash
ls -l report.txt
```

Output:

```text
-rw-r--r-- 1 alice developers 850 report.txt
```

---

# 15. Change Group Recursively

```bash
sudo chgrp -R developers Project/
```

All files and directories inside `Project/` are assigned to the `developers` group.

---

# 16. `chown` vs `chgrp`

| Command | Purpose |
|----------|---------|
| `chown` | Change owner or owner and group |
| `chgrp` | Change only the group |

---

# Part 5 – Ownership Verification

---

# 17. Verify Ownership

Display ownership using:

```bash
ls -l
```

Example:

```text
-rwxr-xr-x 1 alice developers 450 script.sh
```

---

# 18. Verify Using `stat`

```bash
stat script.sh
```

Example:

```text
Uid: (1000/alice)

Gid: (1001/developers)
```

This provides detailed ownership information.

---

# Part 6 – Real-World Examples

---

# 19. Example 1 – Web Server Files

A web server expects website files to be owned by:

```text
www-data
```

Assign ownership.

```bash
sudo chown -R www-data:www-data /var/www/html
```

---

# 20. Example 2 – Shared Development Directory

Create a shared project directory.

Assign ownership.

```bash
sudo chown -R alice:developers Project/
```

Developers in the `developers` group can now collaborate according to the assigned permissions.

---

# 21. Example 3 – Restore Ownership

Suppose backup files were restored as:

```text
root
```

Transfer ownership back.

```bash
sudo chown -R john:developers Backup/
```

---

# Part 7 – Common Mistakes

---

# 22. Forgetting `sudo`

Incorrect:

```bash
chown john report.txt
```

Output:

```text
Operation not permitted
```

Correct:

```bash
sudo chown john report.txt
```

---

# 23. Using `chgrp` to Change the Owner

Incorrect:

```bash
chgrp john report.txt
```

`chgrp` changes only the group.

Use:

```bash
sudo chown john report.txt
```

to change the owner.

---

# 24. Applying Recursive Changes Incorrectly

Be careful when using:

```bash
sudo chown -R
```

or

```bash
sudo chgrp -R
```

Changing ownership recursively in the wrong directory can affect thousands of files.

Always verify the path before executing the command.

---

# 25. Assigning Incorrect Ownership

Some applications require files to be owned by a specific user.

Changing ownership incorrectly may prevent the application from functioning properly.

Always verify the required owner before making changes.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `chown user file` | Change file owner |
| `chown user:group file` | Change owner and group |
| `chown :group file` | Change only the group |
| `chown -R user dir` | Change owner recursively |
| `chown -R user:group dir` | Change owner and group recursively |
| `chgrp group file` | Change group |
| `chgrp -R group dir` | Change group recursively |
| `ls -l` | View ownership |
| `stat file` | View detailed ownership information |

---

# Practice Exercises

## Exercise 1

Create a file and identify its owner and group using `ls -l`.

---

## Exercise 2

Change the owner of a file to another user using `chown`.

---

## Exercise 3

Assign a file to a different group using `chgrp`.

---

## Exercise 4

Change both the owner and group of a file using a single `chown` command.

---

## Exercise 5

Recursively change the ownership of a test directory and verify the changes.

---

## Exercise 6

Compare the purposes of `chown` and `chgrp`.

---

## Exercise 7

Explain why changing ownership recursively should be performed carefully on production systems.

---

# Summary

After completing this section, you should be able to:

- Understand Linux file and group ownership.
- View ownership information using `ls -l` and `stat`.
- Change file owners with `chown`.
- Change group ownership with `chgrp`.
- Modify ownership recursively for directories.
- Apply ownership changes safely in real-world Linux administration.