# Linux Users & Groups (Part 3)

> **Level:** Beginner  
> **Topic:** User Management Commands (`useradd`, `usermod`, `userdel`)
> **Goal:** Learn how to create, modify, and remove user accounts in Linux, understand user account properties, default settings, and safely manage users in real-world environments.

---

# 1. Introduction

Linux provides several commands for managing user accounts.

The three primary commands are:

- `useradd`
- `usermod`
- `userdel`

These commands allow system administrators to:

- Create new users
- Modify existing users
- Delete users
- Manage home directories
- Change login shells
- Assign groups
- Lock and unlock accounts

---

# Part 1 – Creating Users

---

# 2. The `useradd` Command

The `useradd` command creates a new user account.

Basic syntax:

```bash
useradd [options] username
```

Example:

```bash
sudo useradd john
```

This creates a new user named:

```text
john
```

---

# 3. What Happens When a User is Created?

When a new user is added, Linux creates several account entries.

Depending on the distribution and options used, it may:

- Assign a UID
- Assign a primary group
- Create a home directory
- Set the default shell
- Add entries to system files

---

# 4. Creating a User with a Home Directory

Many Linux distributions automatically create a home directory.

If not, use:

```bash
sudo useradd -m john
```

The `-m` option creates:

```text
/home/john
```

---

Verify:

```bash
ls /home
```

Output:

```text
john
```

---

# 5. Setting the Login Shell

Specify the user's login shell.

Example:

```bash
sudo useradd -m -s /bin/bash john
```

Here:

- `-m` → Create home directory
- `-s` → Login shell

---

Example:

```bash
sudo useradd -m -s /bin/zsh alice
```

---

# 6. Setting a Custom Home Directory

Instead of:

```text
/home/john
```

Create:

```text
/data/users/john
```

Command:

```bash
sudo useradd -m -d /data/users/john john
```

Option:

```text
-d
```

means:

```text
Home Directory
```

---

# 7. Assigning a Specific UID

Linux usually assigns UIDs automatically.

You can specify one manually.

```bash
sudo useradd -u 2001 john
```

Verify:

```bash
id john
```

Output:

```text
uid=2001(john)
```

---

# 8. Creating a User with a Specific Primary Group

Create a user whose primary group is:

```text
developers
```

Command:

```bash
sudo useradd -g developers john
```

---

# 9. Adding Supplementary Groups During Creation

Suppose John belongs to:

- developers
- docker
- sudo

Create the user.

```bash
sudo useradd -G developers,docker,sudo john
```

Option:

```text
-G
```

adds supplementary groups.

---

# 10. Common `useradd` Options

| Option | Purpose |
|----------|---------|
| `-m` | Create home directory |
| `-d` | Specify home directory |
| `-s` | Login shell |
| `-u` | Specify UID |
| `-g` | Primary group |
| `-G` | Supplementary groups |
| `-c` | Comment (full name) |
| `-e` | Account expiration date |

---

# Part 2 – Viewing User Information

---

# 11. User Information in `/etc/passwd`

Linux stores user account information in:

```text
/etc/passwd
```

View:

```bash
cat /etc/passwd
```

Example entry:

```text
john:x:1001:1001:John Doe:/home/john:/bin/bash
```

---

# 12. Understanding `/etc/passwd`

Example:

```text
john:x:1001:1001:John Doe:/home/john:/bin/bash
```

Fields:

| Field | Description |
|---------|-------------|
| john | Username |
| x | Password placeholder |
| 1001 | UID |
| 1001 | Primary GID |
| John Doe | Comment |
| /home/john | Home directory |
| /bin/bash | Login shell |

---

# 13. Viewing One User

Search for:

```text
john
```

using:

```bash
grep "^john:" /etc/passwd
```

---

# Part 3 – Modifying Users

---

# 14. The `usermod` Command

Modify existing user accounts.

Syntax:

```bash
usermod [options] username
```

Example:

```bash
sudo usermod john
```

The command requires options to make changes.

---

# 15. Changing the Login Name

Rename:

```text
john
```

to

```text
johnsmith
```

Command:

```bash
sudo usermod -l johnsmith john
```

Option:

```text
-l
```

means:

```text
Login Name
```

---

# 16. Changing the Home Directory

Move home directory.

```bash
sudo usermod -d /home/johnsmith johnsmith
```

Move the existing files too.

```bash
sudo usermod -m -d /home/johnsmith johnsmith
```

Option:

```text
-m
```

moves the contents of the old home directory.

---

# 17. Changing the Login Shell

Example:

```bash
sudo usermod -s /bin/zsh john
```

Verify:

```bash
grep "^john:" /etc/passwd
```

---

# 18. Changing the Primary Group

Assign:

```text
developers
```

as the primary group.

```bash
sudo usermod -g developers john
```

---

# 19. Adding Supplementary Groups

Append groups without removing existing ones.

```bash
sudo usermod -aG docker john
```

Explanation:

| Option | Meaning |
|----------|----------|
| `-a` | Append |
| `-G` | Supplementary groups |

---

# 20. Why `-aG` is Important

Incorrect:

```bash
sudo usermod -G docker john
```

This **replaces** all supplementary groups.

Correct:

```bash
sudo usermod -aG docker john
```

This **adds** the new group while keeping existing memberships.

---

# 21. Locking a User Account

Disable login.

```bash
sudo usermod -L john
```

The account remains on the system,

but login is blocked.

---

# 22. Unlocking a User Account

Restore access.

```bash
sudo usermod -U john
```

---

# Part 4 – Deleting Users

---

# 23. The `userdel` Command

Delete a user.

Syntax:

```bash
userdel username
```

Example:

```bash
sudo userdel john
```

The account is removed,

but the home directory may remain.

---

# 24. Removing the Home Directory

Delete both the account and home directory.

```bash
sudo userdel -r john
```

Option:

```text
-r
```

removes:

- Home directory
- Mail spool

---

# 25. Verify User Removal

Search:

```bash
grep "^john:" /etc/passwd
```

No output means the account has been removed.

---

# Part 5 – Real-World Examples

---

# 26. Example 1

Create a developer account.

```bash
sudo useradd -m -G developers alice
```

---

# 27. Example 2

Assign Docker access.

```bash
sudo usermod -aG docker alice
```

---

# 28. Example 3

Change the default shell.

```bash
sudo usermod -s /bin/zsh alice
```

---

# 29. Example 4

Disable a temporary employee's account.

```bash
sudo usermod -L tempuser
```

---

# 30. Example 5

Remove an employee and delete their home directory.

```bash
sudo userdel -r tempuser
```

---

# Part 6 – Common Mistakes

---

# 31. Forgetting `-m`

```bash
sudo useradd john
```

may not create a home directory on some distributions.

Prefer:

```bash
sudo useradd -m john
```

---

# 32. Forgetting `-a` with `-G`

Incorrect:

```bash
sudo usermod -G docker john
```

Existing supplementary groups are replaced.

Correct:

```bash
sudo usermod -aG docker john
```

---

# 33. Deleting a User Without Checking Ownership

Before removing a user,

check whether they own important files.

Example:

```bash
find / -user john
```

---

# 34. Deleting Home Directory Accidentally

Be careful with:

```bash
sudo userdel -r john
```

The home directory is permanently deleted.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `useradd username` | Create user |
| `useradd -m username` | Create user with home directory |
| `useradd -s /bin/bash username` | Set login shell |
| `useradd -G group1,group2 username` | Add supplementary groups |
| `usermod -aG group username` | Append user to group |
| `usermod -L username` | Lock account |
| `usermod -U username` | Unlock account |
| `usermod -l new old` | Rename user |
| `userdel username` | Delete user |
| `userdel -r username` | Delete user and home directory |

---

# Practice Exercises

## Exercise 1

Create a user named `student` with a home directory.

---

## Exercise 2

Create a user with `/bin/bash` as the login shell.

---

## Exercise 3

Add a user to the `developers` and `docker` groups during account creation.

---

## Exercise 4

Rename a user account and move its home directory.

---

## Exercise 5

Lock a user account and then unlock it.

---

## Exercise 6

Delete a user while keeping the home directory, then delete another user along with the home directory.

---

## Exercise 7

Display the `/etc/passwd` entry for a user and explain the meaning of each field.

---

# Summary

After completing this section, you should be able to:

- Create user accounts using `useradd`.
- Configure home directories, login shells, UIDs, and groups during user creation.
- Understand how user information is stored in `/etc/passwd`.
- Modify user accounts using `usermod`.
- Safely add users to supplementary groups.
- Lock and unlock user accounts.
- Remove user accounts using `userdel` while understanding the impact of the `-r` option.