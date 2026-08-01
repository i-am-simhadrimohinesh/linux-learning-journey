# Linux Users & Groups (Part 1)

> **Level:** Beginner  
> **Topic:** User & Group Fundamentals  
> **Goal:** Understand how Linux manages users and groups, learn the difference between various user types, understand User IDs (UIDs), Group IDs (GIDs), primary and secondary groups, and why Linux is designed as a multi-user operating system.

---

# 1. Introduction

Linux is designed as a **multi-user operating system**.

Unlike many desktop operating systems, Linux allows multiple users to use the same system securely and independently.

Every person who logs into a Linux system does so through a **user account**.

Each user belongs to one or more **groups**, which help manage permissions and access to files and resources.

Understanding users and groups is essential for:

- System administration
- File permissions
- Security
- Process ownership
- Resource management

---

# 2. What is a Multi-User Operating System?

A multi-user operating system allows multiple users to access the same computer, either:

- At different times
- Simultaneously through remote connections
- Using multiple terminals

Example:

```text
                Linux Server
                     │
      ┌──────────────┼──────────────┐
      │              │              │
   Alice          Bob           Charlie
   (SSH)         (SSH)          (Console)
```

Each user has:

- Their own username
- Password
- Home directory
- Files
- Settings
- Permissions

Users cannot normally access each other's private files.

---

# 3. Why Does Linux Use Multiple Users?

Imagine a company server.

Employees:

- Developer
- Database Administrator
- HR
- Manager

Each person requires:

- Different files
- Different software
- Different permissions

Instead of sharing one account,

Linux creates separate user accounts.

Benefits include:

- Better security
- Accountability
- Privacy
- Easier administration
- Permission control

---

# 4. What is a User?

A **user** is an account that allows someone (or a program) to access the Linux system.

Each user has:

- Username
- Password
- User ID (UID)
- Primary group
- Home directory
- Login shell

Example:

```text
Username : john

UID      : 1001

Home     : /home/john

Shell    : /bin/bash
```

---

# 5. Types of Users in Linux

Linux generally has three types of users.

```text
Users

├── Root User
├── Regular Users
└── System Users
```

Each serves a different purpose.

---

# 6. Root User

The **root** user is the administrator of the Linux system.

It has unrestricted access to:

- Files
- Directories
- Processes
- Devices
- User accounts
- Software installation
- System configuration

The root user can perform almost any operation.

Example:

```bash
sudo useradd alice
```

or

```bash
su -
```

to switch to the root account (if permitted).

---

# 7. Characteristics of the Root User

The root account:

- Can read any file
- Can modify any file
- Can delete any file
- Can stop any process
- Can create users
- Can install software
- Can change system settings

Because of these privileges, use the root account carefully.

---

# 8. Root User UID

The root user always has the same User ID:

```text
UID = 0
```

Linux recognizes **UID 0** as the superuser.

You can verify this with:

```bash
id root
```

Example output:

```text
uid=0(root) gid=0(root) groups=0(root)
```

---

# 9. Why Avoid Logging in as Root?

Although root has complete control, using it for everyday tasks is discouraged.

Reasons:

- Accidental deletion of important files
- System-wide damage
- Security risks
- Malware running with full privileges

Instead, Linux recommends using:

```bash
sudo
```

only when administrative privileges are needed.

---

# 10. Regular Users

Regular users are accounts created for people who use the system.

Examples:

```text
alice

john

developer

student
```

A regular user:

- Has a home directory
- Owns personal files
- Cannot modify critical system files
- Has limited permissions

Example:

```text
/home/alice
```

---

# 11. Characteristics of Regular Users

Regular users can:

- Create files
- Edit their own files
- Run applications
- Install software (if permitted)
- Change their own password

Regular users cannot normally:

- Modify `/etc`
- Delete system files
- Create users
- Change kernel settings

---

# 12. System Users

Not all user accounts belong to humans.

Linux creates special accounts for services.

Examples:

```text
www-data

mysql

nginx

postfix

daemon
```

These are called **system users**.

---

# 13. Why System Users Exist

Instead of running every service as root,

Linux creates dedicated service accounts.

Example:

```text
Apache

↓

www-data
```

MySQL:

```text
↓

mysql
```

This improves security because each service has only the permissions it requires.

---

# 14. Comparing User Types

| Feature | Root User | Regular User | System User |
|----------|-----------|--------------|-------------|
| Intended for humans | Yes | Yes | No |
| Administrative privileges | Yes | No | Limited |
| Home directory | Usually `/root` | `/home/username` | Usually none or service-specific |
| Login allowed | Yes | Yes | Usually disabled |
| UID | 0 | Typically ≥1000 | Typically <1000 (distribution dependent) |

---

# 15. What is a Username?

A username is the name used to identify a user.

Examples:

```text
john

alice

admin

developer
```

Users log in using their username and password.

Example:

```text
Login:

Username: alice

Password: ********
```

---

# 16. Usernames vs Display Names

A username is different from a person's real name.

Example:

```text
Username:

jdoe

Display Name:

John Doe
```

Linux identifies users by their username and UID, not by a display name.

---

# 17. Real-World Examples

## Example 1

A university server:

```text
student01

student02

student03
```

Each student has a separate account.

---

## Example 2

A company server:

```text
developer

tester

manager
```

Each employee logs in using their own credentials.

---

## Example 3

A web server:

```text
nginx
```

The web server process runs as the `nginx` system user instead of `root`.

---

# 18. Common Mistakes

## Using Root for Everyday Tasks

Incorrect:

```text
Log in as root

Browse files

Edit documents

Download software
```

Correct:

```text
Use a regular user account

Use sudo only when necessary
```

---

## Sharing One User Account

Incorrect:

```text
Everyone logs in as:

admin
```

Correct:

```text
alice

bob

charlie
```

Each user should have a separate account for accountability and security.

---

## Confusing System Users with Human Users

System users exist to run services.

They are generally **not** intended for interactive login.

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| User | A Linux account |
| Multi-user system | Supports multiple users securely |
| Root user | Administrator account |
| Regular user | Standard user account |
| System user | Account used by services |
| Username | Human-readable account name |
| Root UID | `0` |
| Home directory | User's personal workspace |

---

# Practice Exercises

## Exercise 1

Explain why Linux is called a multi-user operating system.

---

## Exercise 2

List the three types of users in Linux and describe the purpose of each.

---

## Exercise 3

What is the UID of the root user? Why is it special?

---

## Exercise 4

List three reasons why using the root account for everyday work is discouraged.

---

## Exercise 5

Give three examples of system users commonly found on Linux systems.

---

## Exercise 6

Compare a regular user and the root user in terms of permissions and responsibilities.

---

## Exercise 7

Describe a real-world scenario where multiple user accounts improve security and management.

---

# Summary

After completing this section, you should be able to:

- Understand Linux as a multi-user operating system.
- Explain what a user account is and why it exists.
- Differentiate between root, regular, and system users.
- Understand the role and privileges of the root user.
- Recognize the purpose of usernames and home directories.
- Explain why separate user accounts improve security and administration.