# Linux Permissions (Part 1)

> **Level:** Beginner  
> **Topic:** Linux Permission Fundamentals  
> **Goal:** Understand the Linux permission model, learn how file ownership works, understand read, write, and execute permissions, and learn how Linux decides whether a user can access a file or directory.

---

# 1. Introduction

One of Linux's greatest strengths is its **security model**.

Every file and directory in Linux has permissions that determine:

- Who can access it
- Who can modify it
- Who can execute it
- Who is denied access

Without permissions:

- Anyone could delete important files.
- Any user could modify system configurations.
- Private files would not remain private.

Linux protects resources through a permission-based access control system.

---

# 2. Why Permissions Matter

Imagine a Linux server used by several employees.

```text
Alice

Bob

Charlie
```

Alice owns a confidential document.

```text
salary.xlsx
```

Bob should not be able to:

- Read it
- Edit it
- Delete it

Linux permissions enforce these restrictions.

---

# 3. Real-World Example

Consider a company web server.

```text
Server

├── Website Files
├── Database Files
├── Employee Data
└── System Configuration
```

Different users require different levels of access.

| User | Required Access |
|------|-----------------|
| Web Administrator | Full access |
| Developer | Modify website files |
| Tester | Read-only access |
| Guest | No access |

Linux permissions make this possible.

---

# 4. The Linux Permission Model

Every file and directory belongs to three permission categories.

```text
            File

              │

      ┌───────┼────────┐

      │       │        │

    Owner    Group   Others
```

Linux checks permissions in this order.

---

# 5. The Three Permission Classes

Every file has:

| Class | Description |
|---------|-------------|
| Owner | User who owns the file |
| Group | Users belonging to the file's group |
| Others | Everyone else |

Example:

```text
report.txt

Owner:

alice

Group:

developers

Others:

All remaining users
```

---

# Part 1 – Owner

---

# 6. Who is the Owner?

The **owner** is the user who created the file or was assigned ownership.

Example:

```bash
touch report.txt
```

If Alice creates the file:

```text
Owner

↓

alice
```

Only one user can be the owner at a time.

---

# 7. What Can the Owner Do?

Depending on the assigned permissions, the owner may:

- Read the file
- Modify the file
- Execute the file
- Change permissions (if permitted)
- Change ownership (typically as root)

Example:

```text
Owner:

alice

Permissions:

Read

Write

Execute
```

---

# 8. Viewing File Ownership

Use:

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 alice developers 1250 Aug 2 report.txt
```

Owner:

```text
alice
```

---

# Part 2 – Group

---

# 9. What is the Group?

Every file also belongs to a group.

Example:

```text
Owner:

alice

Group:

developers
```

Members of the `developers` group may receive permissions independent of the owner.

---

# 10. Why Groups Exist

Instead of assigning permissions individually:

```text
Alice

Bob

David

Emma
```

Linux groups them.

```text
developers
```

Now permissions are managed once for the entire team.

---

# 11. Viewing Group Ownership

Example:

```bash
ls -l
```

Output:

```text
-rw-r----- 1 alice developers 920 report.txt
```

Group:

```text
developers
```

---

# Part 3 – Others

---

# 12. Who are Others?

"Others" refers to everyone who is:

- Not the owner
- Not a member of the file's group

Example:

```text
Owner:

alice

Group:

developers

Others:

bob

charlie

guest

student
```

---

# 13. Why Others Matter

Some files should be accessible to everyone.

Example:

```text
README.txt
```

Other files should remain private.

Example:

```text
salary.xlsx
```

Linux permissions determine what "others" are allowed to do.

---

# Part 4 – Permission Types

---

# 14. Three Basic Permissions

Linux defines three permission types.

| Permission | Symbol | Meaning |
|------------|--------|----------|
| Read | `r` | View file contents |
| Write | `w` | Modify file contents |
| Execute | `x` | Run the file as a program |

---

# 15. Permission Layout

Each permission class receives three permission bits.

```text
Owner

rwx

Group

rwx

Others

rwx
```

Combined:

```text
rwxrwxrwx
```

This represents the complete permission set for a file.

---

# Part 5 – Read Permission

---

# 16. What is Read Permission?

Read permission allows viewing the contents of a file.

Example:

```bash
cat report.txt
```

If read permission exists:

```text
Report Content...
```

Otherwise:

```text
Permission denied
```

---

# 17. Read Permission on Directories

For directories,

read permission allows listing the directory contents.

Example:

```bash
ls Documents
```

Without read permission:

```text
ls: cannot open directory
Permission denied
```

---

# Part 6 – Write Permission

---

# 18. What is Write Permission?

Write permission allows modification of a file.

Examples:

- Edit
- Append
- Delete content
- Save changes

Example:

```bash
nano report.txt
```

---

# 19. Write Permission on Directories

For directories,

write permission allows:

- Creating files
- Deleting files
- Renaming files

Example:

```bash
touch notes.txt
```

Without directory write permission:

```text
Permission denied
```

---

# Part 7 – Execute Permission

---

# 20. What is Execute Permission?

Execute permission allows Linux to run a file as a program or script.

Example:

```bash
./script.sh
```

If execute permission exists:

```text
Script executed successfully.
```

Otherwise:

```text
Permission denied
```

---

# 21. Execute Permission on Directories

For directories,

execute permission means:

- Enter the directory.
- Access files inside it (subject to other permissions).

Example:

```bash
cd Projects
```

Without execute permission:

```text
Permission denied
```

---

# Part 8 – Files vs Directories

---

# 22. Permission Differences

The meaning of permissions changes depending on whether the object is a **file** or a **directory**.

| Permission | File | Directory |
|------------|------|-----------|
| Read (`r`) | View file contents | List directory contents |
| Write (`w`) | Modify file | Create, delete, or rename files in the directory |
| Execute (`x`) | Run the file | Enter/access the directory |

---

# 23. Example

File:

```text
notes.txt

Permissions:

rw-
```

Meaning:

- Read ✔
- Write ✔
- Execute ✖

---

Directory:

```text
Documents/

Permissions:

rwx
```

Meaning:

- List files ✔
- Create/Delete files ✔
- Enter directory ✔

---

# Part 9 – How Linux Checks Permissions

---

# 24. Permission Checking Order

Whenever a user accesses a file,

Linux checks permissions in this order:

```text
User

↓

Is user the Owner?

↓

Yes

↓

Use Owner permissions

↓

No

↓

Is user in the Group?

↓

Yes

↓

Use Group permissions

↓

No

↓

Use Others permissions
```

Only one permission class is applied.

---

# 25. Example

Suppose:

```text
Owner:

alice

Group:

developers
```

Permissions:

```text
rw-r-----
```

If:

```text
Alice
```

opens the file,

Linux checks:

```text
Owner
```

If:

```text
John
```

belongs to `developers`,

Linux checks:

```text
Group
```

If:

```text
Charlie
```

is neither,

Linux checks:

```text
Others
```

---

# Part 10 – Common Mistakes

---

# 26. Confusing Owner with Group

Incorrect:

```text
The owner and group are the same thing.
```

Correct:

The owner is a **single user**.

The group can contain **many users**.

---

# 27. Thinking Execute Means "Open"

Execute means:

```text
Run a program or script.
```

It does **not** mean:

```text
Open a text file.
```

---

# 28. Assuming Read Permission Allows Editing

Read permission allows viewing only.

Editing requires:

```text
Write permission
```

---

# 29. Forgetting Directory Permissions

Many beginners focus only on file permissions.

Directory permissions are equally important because they control:

- Listing contents
- Entering directories
- Creating and deleting files

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| Owner | User who owns the file |
| Group | Group associated with the file |
| Others | Everyone else |
| Read (`r`) | View file or list directory |
| Write (`w`) | Modify file or create/delete files in a directory |
| Execute (`x`) | Run file or enter directory |
| `ls -l` | Display ownership and permissions |

---

# Practice Exercises

## Exercise 1

Explain the three permission classes in Linux.

---

## Exercise 2

Describe the difference between file ownership and group ownership.

---

## Exercise 3

Explain the meaning of Read, Write, and Execute permissions for both files and directories.

---

## Exercise 4

Use the `ls -l` command to identify the owner and group of several files.

---

## Exercise 5

Draw the Linux permission model showing **Owner**, **Group**, and **Others**.

---

## Exercise 6

Describe the order Linux follows when checking permissions for a user attempting to access a file.

---

## Exercise 7

Give three real-world examples where Linux permissions help improve system security.

---

# Summary

After completing this section, you should be able to:

- Understand the Linux permission model.
- Explain the roles of **Owner**, **Group**, and **Others**.
- Differentiate between Read, Write, and Execute permissions.
- Understand how permissions differ for files and directories.
- Explain how Linux determines which permission set to apply.
- Recognize the importance of permissions in maintaining Linux system security.