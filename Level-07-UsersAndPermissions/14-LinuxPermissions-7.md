# Linux Permissions (Part 7)

> **Level:** Intermediate  
> **Topic:** Access Control Lists (ACL)
> **Goal:** Understand why Access Control Lists (ACLs) are used, learn how to view, add, modify, and remove ACL entries using `getfacl` and `setfacl`, and understand default ACLs.

---

# 1. Introduction

So far, you've learned about the standard Linux permission model.

Every file has permissions for:

- Owner
- Group
- Others

This model is simple and effective for most situations.

However, sometimes you need to give permissions to **specific users** without changing the file owner or group.

Linux solves this problem using **Access Control Lists (ACLs)**.

---

# 2. What is an ACL?

An **Access Control List (ACL)** is an extension of the standard Linux permission model.

It allows administrators to assign permissions to **individual users and groups** beyond the traditional:

- Owner
- Group
- Others

Think of ACLs as **extra permission rules** attached to a file or directory.

---

# 3. Why Do We Need ACLs?

Suppose a file has:

```text
Owner:

alice

Group:

developers

Others:

No Access
```

Now imagine that **Bob** (who is not part of the `developers` group) also needs access.

Without ACLs, your options are limited:

- Change the owner ❌
- Change the group ❌
- Give permissions to everyone ❌

ACLs provide a better solution.

You can simply grant permissions directly to Bob.

---

# 4. Standard Permissions vs ACL

### Standard Permissions

```text
report.txt

↓

Owner

↓

alice

Group

↓

developers

Others
```

---

### With ACL

```text
report.txt

↓

Owner

↓

alice

Group

↓

developers

↓

Additional User

↓

bob

↓

Additional Group

↓

qa-team
```

ACLs allow multiple permission entries.

---

# Part 1 – Viewing ACLs

---

# 5. The `getfacl` Command

The `getfacl` command displays the ACL entries of a file or directory.

Syntax:

```bash
getfacl file
```

Example:

```bash
getfacl report.txt
```

---

# 6. Sample Output

```text
# file: report.txt
# owner: alice
# group: developers

user::rw-
user:bob:r--

group::r--

mask::r--

other::---
```

---

# 7. Understanding the Output

| Entry | Meaning |
|--------|---------|
| `user::` | Owner permissions |
| `user:bob:` | Permissions for Bob |
| `group::` | Group permissions |
| `mask::` | Maximum ACL permissions |
| `other::` | Others permissions |

---

# Part 2 – Adding ACL Entries

---

# 8. The `setfacl` Command

The `setfacl` command creates or modifies ACL entries.

Syntax:

```bash
setfacl [options] file
```

---

# 9. Grant Read Permission

Grant Bob read access.

```bash
setfacl -m u:bob:r report.txt
```

Meaning:

- `-m` → Modify ACL
- `u` → User
- `bob` → Username
- `r` → Read permission

---

# 10. Grant Read and Write Permission

```bash
setfacl -m u:bob:rw report.txt
```

Bob can now:

- Read
- Modify

the file.

---

# 11. Grant Execute Permission

```bash
setfacl -m u:bob:rwx script.sh
```

---

# 12. Verify the ACL

```bash
getfacl report.txt
```

Output:

```text
user:bob:rw-
```

---

# Part 3 – ACLs for Groups

---

# 13. Assign ACL to a Group

Grant permissions to an entire group.

```bash
setfacl -m g:qa:r report.txt
```

Now every member of the `qa` group has read access.

---

# 14. Multiple ACL Entries

A file can have several ACL entries.

Example:

```text
Owner

↓

alice

Group

↓

developers

Additional Users

↓

bob

↓

charlie

Additional Group

↓

qa
```

---

# Part 4 – Removing ACL Entries

---

# 15. Remove One ACL Entry

Remove Bob's ACL.

```bash
setfacl -x u:bob report.txt
```

Verify:

```bash
getfacl report.txt
```

Bob's entry disappears.

---

# 16. Remove Group ACL

```bash
setfacl -x g:qa report.txt
```

---

# 17. Remove All ACL Entries

```bash
setfacl -b report.txt
```

The file returns to the standard permission model.

---

# Part 5 – Default ACLs

---

# 18. What are Default ACLs?

Directories can automatically assign ACLs to newly created files.

Example:

```text
Project/

↓

Every new file

↓

Automatically inherits ACL entries
```

---

# 19. Set a Default ACL

```bash
setfacl -d -m u:bob:rwx Project/
```

Meaning:

Every new file inside `Project/` automatically grants Bob:

- Read
- Write
- Execute

---

# 20. View Default ACLs

```bash
getfacl Project/
```

Example:

```text
default:user:bob:rwx
```

---

# Part 6 – Real-World Examples

---

# 21. Shared Project Folder

A project directory contains developers from multiple teams.

Instead of changing the group repeatedly:

```bash
setfacl -m u:john:rwx Project/
```

John receives full access.

---

# 22. Temporary File Sharing

Alice owns:

```text
budget.xlsx
```

Only Bob needs read access.

Instead of changing ownership:

```bash
setfacl -m u:bob:r budget.xlsx
```

---

# 23. Team Collaboration

Assign read permission to the QA team.

```bash
setfacl -m g:qa:r Reports/
```

All QA members can review reports without modifying standard permissions.

---

# Part 7 – ACL Mask

---

# 24. What is the ACL Mask?

The **mask** defines the **maximum effective permissions** for all named users and groups in the ACL.

Example:

```text
mask::r--
```

Even if Bob has:

```text
rw-
```

the mask limits him to:

```text
r--
```

---

# 25. Viewing the Mask

Example:

```text
user:bob:rw-

mask:r--

Effective Permission:

r--
```

The mask acts as a permission ceiling.

---

# Part 8 – Common Mistakes

---

# 26. Forgetting to Verify ACLs

After modifying ACLs, always check the result.

```bash
getfacl file
```

---

# 27. Assuming `ls -l` Shows ACL Details

Example:

```text
-rw-rw-r--+
```

Notice the **`+`** at the end.

The `+` indicates that the file has ACL entries.

Use:

```bash
getfacl
```

to view the complete ACL.

---

# 28. Ignoring Default ACLs

If a directory has default ACLs, every new file inherits them.

Always verify default ACLs when troubleshooting permission issues.

---

# 29. Forgetting the Mask

Many beginners wonder why a user isn't receiving the expected permissions.

Always check:

```text
mask::
```

It may be restricting effective access.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `getfacl file` | View ACL entries |
| `setfacl -m u:user:rwx file` | Add or modify a user ACL |
| `setfacl -m g:group:r file` | Add or modify a group ACL |
| `setfacl -x u:user file` | Remove a user ACL |
| `setfacl -x g:group file` | Remove a group ACL |
| `setfacl -b file` | Remove all ACL entries |
| `setfacl -d -m u:user:rwx dir` | Create a default ACL |

---

# Practice Exercises

## Exercise 1

Use `getfacl` to display the ACL of a file.

---

## Exercise 2

Grant read permission to a specific user using `setfacl`.

---

## Exercise 3

Grant read and write permissions to another user and verify the result.

---

## Exercise 4

Assign read permission to a group using ACLs.

---

## Exercise 5

Create a default ACL on a directory and verify that newly created files inherit the permissions.

---

## Exercise 6

Remove an ACL entry for a user and verify the changes.

---

## Exercise 7

Explain the purpose of the ACL mask and how it affects effective permissions.

---

# Summary

After completing this section, you should be able to:

- Understand why Access Control Lists (ACLs) are used.
- View ACL information using `getfacl`.
- Add, modify, and remove ACL entries using `setfacl`.
- Configure ACLs for individual users and groups.
- Create default ACLs for directories.
- Understand the purpose of the ACL mask.
- Troubleshoot ACL-related permission issues effectively.