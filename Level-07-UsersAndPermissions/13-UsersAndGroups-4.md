# Linux Users & Groups (Part 4)

> **Level:** Beginner  
> **Topic:** Password Management (`passwd`) and the `/etc/shadow` File
> **Goal:** Learn how Linux manages user passwords, understand password hashing, manage user passwords using the `passwd` command, and explore the `/etc/shadow` file and password security.

---

# 1. Introduction

Creating a user account is only the first step.

To allow a user to log in, Linux requires:

- A username
- A password
- A valid authentication method

Linux stores passwords securely using **password hashes**, not plain text.

The primary command used to manage passwords is:

```text
passwd
```

---

# Part 1 – The `passwd` Command

---

# 2. What is `passwd`?

The `passwd` command is used to:

- Set a password
- Change a password
- Lock a password
- Unlock a password
- Expire a password
- View password status

Basic syntax:

```bash
passwd [options] username
```

---

# 3. Setting a Password

Suppose a new user was created.

```bash
sudo useradd -m john
```

Assign a password.

```bash
sudo passwd john
```

Output:

```text
New password:

Retype new password:

passwd: password updated successfully
```

---

# 4. Changing Your Own Password

A normal user can change only their own password.

```bash
passwd
```

Example:

```text
Current password:

New password:

Retype new password:
```

---

# 5. Changing Another User's Password

Only the root user (or a user with `sudo` privileges) can change another user's password.

Example:

```bash
sudo passwd alice
```

---

# 6. Password Requirements

Many Linux systems enforce password policies such as:

- Minimum length
- Uppercase letters
- Lowercase letters
- Numbers
- Special characters

Example of a strong password:

```text
L1nux@2026_Admin
```

Weak password:

```text
123456
```

---

# Part 2 – Viewing Password Status

---

# 7. Display Password Information

Use:

```bash
sudo passwd -S john
```

Example output:

```text
john P 08/01/2026 0 99999 7 -1
```

---

# 8. Understanding the Output

Example:

```text
john P 08/01/2026 0 99999 7 -1
```

| Field | Meaning |
|---------|---------|
| john | Username |
| P | Password exists |
| Date | Last password change |
| 0 | Minimum password age |
| 99999 | Maximum password age |
| 7 | Warning period |
| -1 | Inactive period |

---

# Part 3 – Locking and Unlocking Passwords

---

# 9. Lock a Password

Prevent password-based login.

```bash
sudo passwd -l john
```

Output:

```text
Locking password for user john.
```

---

Verify:

```bash
sudo passwd -S john
```

Output:

```text
john L ...
```

`L` means:

```text
Locked
```

---

# 10. Unlock a Password

Restore password login.

```bash
sudo passwd -u john
```

Output:

```text
Unlocking password for user john.
```

---

# 11. Expire a Password

Force a user to change their password at the next login.

```bash
sudo passwd -e john
```

At the next login:

```text
You are required to change your password immediately.
```

---

# 12. Delete a Password

Remove a user's password.

```bash
sudo passwd -d john
```

This removes the password hash.

⚠ **Note:** On many systems, this may allow passwordless login depending on the authentication configuration. Use this option with caution.

---

# Part 4 – Password Storage

---

# 13. Where are Passwords Stored?

Linux does **not** store passwords in:

```text
/etc/passwd
```

Instead,

they are stored in:

```text
/etc/shadow
```

---

# 14. Why `/etc/shadow` Exists

Older UNIX systems stored encrypted passwords inside:

```text
/etc/passwd
```

Since every user can read `/etc/passwd`,

Linux moved password hashes into:

```text
/etc/shadow
```

Only the root user can read this file.

---

# 15. Viewing `/etc/shadow`

Display the file.

```bash
sudo cat /etc/shadow
```

Example:

```text
john:$6$abc123xyz$K3fd9....:20301:0:99999:7:::
```

---

# 16. Understanding a Shadow Entry

Example:

```text
john:$6$abc123xyz$K3fd9....:20301:0:99999:7:::
```

Fields:

| Field | Description |
|---------|-------------|
| john | Username |
| Password Hash | Encrypted password |
| Last Change | Days since Jan 1, 1970 |
| Minimum Age | Minimum days before password change |
| Maximum Age | Maximum password lifetime |
| Warning | Warning days before expiration |
| Inactive | Days before account becomes inactive |
| Expire | Account expiration |
| Reserved | Future use |

---

# Part 5 – Password Hashing

---

# 17. What is Password Hashing?

Linux never stores passwords as plain text.

Instead:

```text
Password

↓

Hash Function

↓

Password Hash
```

Only the hash is stored.

---

# 18. Why Hash Passwords?

If someone gains access to:

```text
/etc/shadow
```

they cannot immediately see the original passwords.

For example:

Password:

```text
Linux123
```

Stored value:

```text
$6$abc$LwK0o7...
```

The original password cannot be easily determined from the hash.

---

# 19. Common Hash Algorithms

Different Linux systems may use different algorithms.

Common examples include:

| Prefix | Algorithm |
|---------|-----------|
| `$1$` | MD5 |
| `$5$` | SHA-256 |
| `$6$` | SHA-512 |
| `$y$` | yescrypt (used by many modern distributions) |

The hash prefix identifies the algorithm used.

---

# Part 6 – Real-World Examples

---

# 20. Example 1

Create a user.

```bash
sudo useradd -m alice
```

Assign a password.

```bash
sudo passwd alice
```

---

# 21. Example 2

Force a password change at next login.

```bash
sudo passwd -e alice
```

---

# 22. Example 3

Lock a former employee's account.

```bash
sudo passwd -l employee1
```

---

# 23. Example 4

Unlock the account.

```bash
sudo passwd -u employee1
```

---

# 24. Example 5

Check password status.

```bash
sudo passwd -S employee1
```

---

# Part 7 – Common Mistakes

---

# 25. Using Weak Passwords

Incorrect:

```text
password

123456

admin
```

Use strong passwords instead.

---

# 26. Editing `/etc/shadow` Directly

Never manually edit:

```text
/etc/shadow
```

unless absolutely necessary.

Use:

```bash
passwd
```

or

```bash
chage
```

---

# 27. Forgetting to Set a Password

Creating a user does not automatically assign a password.

Always run:

```bash
sudo passwd username
```

---

# 28. Unlocking Accounts Without Verifying Identity

Before unlocking a user's account, verify that the request is legitimate.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `passwd` | Change your own password |
| `passwd username` | Set another user's password |
| `passwd -S username` | View password status |
| `passwd -l username` | Lock password |
| `passwd -u username` | Unlock password |
| `passwd -e username` | Expire password |
| `passwd -d username` | Delete password |
| `cat /etc/shadow` | View password database (root only) |

---

# Practice Exercises

## Exercise 1

Create a new user and assign a password.

---

## Exercise 2

Change your own password using the `passwd` command.

---

## Exercise 3

Lock and unlock a user's password.

---

## Exercise 4

Display the password status of a user using `passwd -S`.

---

## Exercise 5

View the contents of `/etc/shadow` (using `sudo`) and identify the purpose of each field.

---

## Exercise 6

Explain why Linux stores password hashes instead of plain-text passwords.

---

## Exercise 7

Compare the roles of `/etc/passwd` and `/etc/shadow` in user authentication.

---

# Summary

After completing this section, you should be able to:

- Set and manage user passwords using the `passwd` command.
- Lock, unlock, expire, and remove passwords when required.
- Understand how Linux securely stores password hashes in `/etc/shadow`.
- Explain the purpose of password hashing and common hash algorithms.
- Interpret the fields in the `/etc/shadow` file.
- Follow best practices for secure password management on Linux systems.