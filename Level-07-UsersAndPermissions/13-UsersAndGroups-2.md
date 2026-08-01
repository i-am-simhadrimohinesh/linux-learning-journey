# Linux Users & Groups (Part 2)

> **Level:** Beginner  
> **Topic:** User IDs (UID), Group IDs (GID), Primary Groups, Secondary Groups, and User-Group Relationships
> **Goal:** Understand how Linux identifies users and groups internally using numeric IDs, learn the purpose of primary and supplementary groups, and understand how permissions are assigned through group membership.

---

# 1. Introduction

Although we identify users by their **usernames**, Linux internally identifies every user and group using **numbers**.

These numbers are called:

- User IDs (UID)
- Group IDs (GID)

Linux uses these IDs—not usernames—to determine file ownership and permissions.

Understanding UID and GID is essential for:

- User management
- File permissions
- Process ownership
- Access control
- System administration

---

# Part 1 – User ID (UID)

---

# 2. What is a UID?

A **UID (User ID)** is a unique numerical identifier assigned to every user account.

Instead of using the username internally, Linux uses the UID.

Example:

```text
Username : alice

UID      : 1001
```

Even if the username changes,

the UID can remain the same.

---

# 3. Why Does Linux Use UIDs?

Numbers are:

- Faster to process
- Unique
- Easier for the kernel to manage

When you create a file:

```text
report.txt
```

Linux stores:

```text
Owner UID = 1001
```

not:

```text
Owner = alice
```

When displaying the file,

Linux converts:

```text
1001
```

into

```text
alice
```

using its user database.

---

# 4. Viewing Your UID

Use:

```bash
id
```

Example:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo)
```

---

Display only the UID.

```bash
id -u
```

Output:

```text
1000
```

---

Display another user's UID.

```bash
id john
```

Example:

```text
uid=1001(john)
```

---

# 5. Typical UID Ranges

Different Linux distributions may vary slightly, but the common ranges are:

| UID Range | Purpose |
|-----------|----------|
| `0` | Root user |
| `1–999` | System users and service accounts |
| `1000+` | Regular users |

Example:

```text
root

↓

UID 0
```

```text
mysql

↓

UID 999
```

```text
alice

↓

UID 1000
```

---

# 6. Why UID 0 is Special

Linux treats **UID 0** as the superuser.

It does not matter what the username is.

Example:

```text
Username:

administrator

UID:

0
```

This account has root privileges because of the UID.

---

# Part 2 – Group ID (GID)

---

# 7. What is a GID?

A **GID (Group ID)** is the numerical identifier assigned to a group.

Every group has:

- Group name
- Group ID

Example:

```text
Group:

developers

GID:

1050
```

---

# 8. Why Linux Uses GIDs

Just as Linux identifies users using UIDs,

it identifies groups using GIDs.

When checking permissions,

Linux compares:

```text
User UID

↓

Group GID

↓

File Ownership
```

to determine access rights.

---

# 9. Viewing GIDs

Display your group information.

```bash
id
```

Example:

```text
uid=1000(alice)

gid=1000(alice)
```

Display only the primary group ID.

```bash
id -g
```

Output:

```text
1000
```

---

Display all group IDs.

```bash
id -G
```

Example:

```text
1000 27 1002
```

---

# Part 3 – Primary Group

---

# 10. What is a Primary Group?

Every Linux user belongs to **one primary group**.

When the user creates a new file,

the file normally inherits this group.

Example:

```text
User:

alice

↓

Primary Group:

alice
```

---

# 11. Example

Suppose:

```text
alice
```

creates:

```text
notes.txt
```

Ownership becomes:

```text
Owner:

alice

Group:

alice
```

Verify:

```bash
ls -l notes.txt
```

Output:

```text
-rw-r--r-- 1 alice alice 520 notes.txt
```

The first `alice` is the file owner.

The second `alice` is the primary group.

---

# 12. Why Primary Groups Matter

Primary groups help determine:

- Default group ownership
- Shared file permissions
- Collaboration within teams

---

# Part 4 – Secondary (Supplementary) Groups

---

# 13. What are Secondary Groups?

A user can belong to **multiple additional groups**.

These are called:

- Secondary groups
- Supplementary groups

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

# 14. Why Secondary Groups Exist

Imagine a developer who needs access to:

- Docker
- Git repositories
- Administrative commands

Instead of changing the primary group,

Linux adds the user to multiple groups.

Example:

```text
alice

↓

developers

↓

docker

↓

sudo
```

---

# 15. Viewing Group Membership

Display all groups.

```bash
groups
```

Example:

```text
alice sudo developers docker
```

---

Another method:

```bash
id
```

Output:

```text
uid=1000(alice)

gid=1000(alice)

groups=1000(alice),27(sudo),1002(developers)
```

---

# Part 5 – Relationship Between Users and Groups

---

# 16. User-Group Relationship

One group can contain many users.

Example:

```text
developers

├── alice
├── john
├── david
└── emma
```

---

One user can also belong to many groups.

Example:

```text
alice

├── developers
├── docker
├── sudo
└── git
```

---

# 17. Why Groups are Useful

Without groups,

permissions would need to be assigned individually.

Example:

Instead of:

```text
Allow:

Alice

Bob

Charlie
```

Create:

```text
developers
```

and add everyone to it.

Now permissions are managed once.

---

# 18. Visual Representation

```text
             developers
          ┌─────┼─────┐
          │     │     │
       Alice   Bob   David

             docker
          ┌─────┴─────┐
          │           │
       Alice       Charlie

              sudo
          ┌─────┐
          │     │
       Alice  Admin
```

Users may belong to multiple groups simultaneously.

---

# Part 6 – Real-World Examples

---

# 19. Example 1 – Development Team

```text
Group:

developers

Members:

alice

john

emma
```

All members can access the project directory.

---

# 20. Example 2 – Database Administrators

```text
Group:

dbadmins

Members:

mike

sarah
```

Only database administrators can manage database files.

---

# 21. Example 3 – Docker Users

```text
Group:

docker
```

Members can execute Docker commands without logging in as root.

---

# Part 7 – Common Mistakes

---

# 22. Confusing Username with UID

Incorrect:

```text
Linux stores usernames internally.
```

Correct:

Linux stores the **UID** internally and maps it to the username.

---

# 23. Assuming One User Can Belong to Only One Group

Incorrect.

A user can belong to many supplementary groups.

---

# 24. Confusing Primary and Secondary Groups

Primary group:

- Used as the default group for new files.

Secondary groups:

- Provide additional permissions.

---

# 25. Thinking Two Users with the Same Name Can Exist

Linux requires each username to be unique.

Similarly, each UID should be unique for proper user identification.

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| UID | User ID |
| GID | Group ID |
| Root UID | `0` |
| Primary Group | Default group assigned to a user |
| Secondary Group | Additional group memberships |
| `id` | Display UID, GID, and groups |
| `id -u` | Display UID |
| `id -g` | Display primary GID |
| `id -G` | Display all GIDs |
| `groups` | Show user's group memberships |

---

# Practice Exercises

## Exercise 1

Use the `id` command to display your UID, GID, and all group memberships.

---

## Exercise 2

Display only your UID using the appropriate command.

---

## Exercise 3

Explain the difference between a UID and a username.

---

## Exercise 4

Describe the difference between a primary group and a secondary group.

---

## Exercise 5

Explain why Linux uses numeric IDs instead of usernames internally.

---

## Exercise 6

Draw a simple diagram showing one user belonging to multiple groups.

---

## Exercise 7

List three real-world scenarios where group membership simplifies permission management.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of User IDs (UIDs) and Group IDs (GIDs).
- Explain why Linux identifies users and groups using numeric IDs.
- Distinguish between primary and supplementary groups.
- View user and group information using `id` and `groups`.
- Understand the many-to-many relationship between users and groups.
- Explain how groups simplify permission management and collaboration.