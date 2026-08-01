# Linux Users & Groups (Part 5)

> **Level:** Beginner  
> **Topic:** Group Management (`groupadd`, `groupmod`, `groupdel`, `groups`, `id`, `whoami`)
> **Goal:** Learn how Linux groups work, create and manage groups, understand primary and supplementary groups, and use group management commands in real-world administration.

---

# 1. Introduction

Groups are one of the most important security features in Linux.

Instead of assigning permissions to every user individually, Linux allows administrators to assign permissions to **groups**.

Users can then be added or removed from groups as needed.

Benefits include:

- Easier permission management
- Better collaboration
- Improved security
- Simplified administration

---

# Part 1 – Linux Groups

---

# 2. What is a Group?

A **group** is a collection of users.

Instead of granting permissions to individual users, permissions can be granted to an entire group.

Example:

```text
developers

├── alice
├── john
├── emma
└── david
```

If the `developers` group has access to a project directory, every member automatically receives those permissions.

---

# 3. Why Groups are Important

Imagine a company with:

- 20 Developers
- 10 Testers
- 5 Database Administrators

Without groups:

```text
Assign permissions individually
```

With groups:

```text
developers

testers

dbadmins
```

Permission management becomes much easier.

---

# 4. Primary vs Secondary Groups

Every Linux user has:

- One **Primary Group**
- Zero or more **Secondary (Supplementary) Groups**

Example:

```text
User:

alice

Primary Group:

alice

Secondary Groups:

developers

docker

sudo
```

---

# Part 2 – Creating Groups

---

# 5. The `groupadd` Command

Create a new group.

Syntax:

```bash
groupadd groupname
```

Example:

```bash
sudo groupadd developers
```

Verify:

```bash
grep "^developers:" /etc/group
```

Example output:

```text
developers:x:1002:
```

---

# 6. Assigning a Specific GID

Normally Linux assigns a Group ID automatically.

Specify one manually.

```bash
sudo groupadd -g 2000 developers
```

Verify:

```bash
grep "^developers:" /etc/group
```

Output:

```text
developers:x:2000:
```

---

# Part 3 – Viewing Group Information

---

# 7. The `/etc/group` File

Linux stores group information in:

```text
/etc/group
```

Display:

```bash
cat /etc/group
```

Example:

```text
developers:x:1002:alice,john
```

---

# 8. Understanding `/etc/group`

Example:

```text
developers:x:1002:alice,john
```

Fields:

| Field | Description |
|---------|-------------|
| developers | Group name |
| x | Password placeholder |
| 1002 | GID |
| alice,john | Members |

---

# 9. Search for One Group

```bash
grep "^developers:" /etc/group
```

---

# Part 4 – Modifying Groups

---

# 10. The `groupmod` Command

Modify an existing group.

Syntax:

```bash
groupmod [options] groupname
```

---

# 11. Rename a Group

Rename:

```text
developers
```

to

```text
backend
```

Command:

```bash
sudo groupmod -n backend developers
```

Verify:

```bash
grep "^backend:" /etc/group
```

---

# 12. Change Group ID

Assign a new GID.

```bash
sudo groupmod -g 3000 backend
```

Verify:

```bash
grep "^backend:" /etc/group
```

---

# Part 5 – Deleting Groups

---

# 13. The `groupdel` Command

Delete a group.

Syntax:

```bash
groupdel groupname
```

Example:

```bash
sudo groupdel backend
```

---

# 14. Verify Group Removal

Search:

```bash
grep "^backend:" /etc/group
```

No output indicates the group has been removed.

---

# 15. Important Note

Linux will not allow deletion of a group if it is the **primary group** of an existing user.

Example:

```text
Primary Group:

developers
```

Before deleting it, assign those users a different primary group.

---

# Part 6 – Displaying User and Group Information

---

# 16. The `whoami` Command

Display the current logged-in user.

```bash
whoami
```

Example output:

```text
alice
```

---

# 17. When is `whoami` Useful?

Suppose you switch users.

```bash
sudo su
```

Check your identity.

```bash
whoami
```

Output:

```text
root
```

---

# 18. The `id` Command

Display detailed user information.

```bash
id
```

Example:

```text
uid=1000(alice)

gid=1000(alice)

groups=1000(alice),27(sudo),1002(developers)
```

---

# 19. Display Another User's Information

```bash
id john
```

Example:

```text
uid=1001(john)

gid=1001(john)

groups=1001(john),1002(developers)
```

---

# 20. Useful `id` Options

Display only UID.

```bash
id -u
```

Display only GID.

```bash
id -g
```

Display all groups.

```bash
id -G
```

Display group names.

```bash
id -Gn
```

---

# 21. The `groups` Command

Display all groups of the current user.

```bash
groups
```

Example:

```text
alice sudo developers docker
```

Display another user's groups.

```bash
groups john
```

Output:

```text
john : john developers docker
```

---

# Part 7 – Real-World Examples

---

# 22. Example 1 – Development Team

Create a developers group.

```bash
sudo groupadd developers
```

Add users.

```bash
sudo usermod -aG developers alice
```

```bash
sudo usermod -aG developers john
```

---

# 23. Example 2 – Docker Users

Grant Docker access.

```bash
sudo groupadd docker
```

```bash
sudo usermod -aG docker alice
```

Users in the `docker` group can use Docker without becoming the root user.

---

# 24. Example 3 – Verify Membership

Check Alice's groups.

```bash
groups alice
```

Example:

```text
alice : alice developers docker
```

---

# Part 8 – Common Mistakes

---

# 25. Forgetting `-a` with `usermod`

Incorrect:

```bash
sudo usermod -G developers alice
```

This replaces all supplementary groups.

Correct:

```bash
sudo usermod -aG developers alice
```

---

# 26. Deleting an Active Group

Before deleting a group:

- Check its members.
- Check whether it is anyone's primary group.

---

# 27. Confusing GID with UID

Remember:

| ID | Purpose |
|----|----------|
| UID | Identifies a user |
| GID | Identifies a group |

---

# 28. Using `whoami` Instead of `id`

`whoami`

Shows:

```text
Current username
```

`id`

Shows:

- Username
- UID
- GID
- Group memberships

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `groupadd group` | Create a group |
| `groupadd -g 2000 group` | Create group with specific GID |
| `groupmod -n new old` | Rename a group |
| `groupmod -g GID group` | Change group ID |
| `groupdel group` | Delete a group |
| `groups` | Show current user's groups |
| `groups username` | Show another user's groups |
| `whoami` | Show current username |
| `id` | Display UID, GID, and groups |
| `id -u` | Show UID |
| `id -g` | Show primary GID |
| `id -G` | Show all GIDs |
| `id -Gn` | Show all group names |

---

# Practice Exercises

## Exercise 1

Create a group named `developers`.

---

## Exercise 2

Assign a custom GID to a new group.

---

## Exercise 3

Rename an existing group and verify the change.

---

## Exercise 4

Display the members and GID of a group using `/etc/group`.

---

## Exercise 5

Use the `id` command to display your UID, GID, and supplementary groups.

---

## Exercise 6

Use the `groups` command to list the groups for your account and another user.

---

## Exercise 7

Explain the difference between the `whoami`, `groups`, and `id` commands.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of Linux groups.
- Create, modify, and delete groups using `groupadd`, `groupmod`, and `groupdel`.
- Interpret entries in the `/etc/group` file.
- Display user and group information using `whoami`, `groups`, and `id`.
- Distinguish between primary and supplementary groups.
- Manage group memberships for collaborative and secure access control.