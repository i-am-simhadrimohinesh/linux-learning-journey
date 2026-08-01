# Linux Users & Groups (Part 6)

> **Level:** Beginner  
> **Topic:** Password Aging Policies (`chage`) and Account Management
> **Goal:** Learn how Linux manages password aging, account expiration, login policies, and how administrators enforce password security using the `chage` command.

---

# 1. Introduction

Creating users and setting passwords are only part of user management.

In a production Linux system, administrators must also ensure that:

- Passwords expire periodically.
- Users change passwords regularly.
- Inactive accounts are disabled.
- Accounts expire after a specific date.
- Password policies meet organizational security standards.

Linux provides the **`chage`** command for managing password aging and account expiration.

---

# Part 1 – Password Aging

---

# 2. What is Password Aging?

Password aging is the process of limiting how long a password remains valid.

Instead of allowing users to keep the same password forever,

Linux can require them to change it periodically.

Example:

```text
Password created

↓

90 days pass

↓

Password expires

↓

User must choose a new password
```

---

# 3. Why Password Aging is Important

Without password aging:

- Passwords may never change.
- Stolen passwords remain usable indefinitely.
- Weak passwords remain active for years.

Password aging improves:

- Security
- Compliance
- Account management

---

# Part 2 – The `chage` Command

---

# 4. What is `chage`?

`chage` stands for:

```text
Change Age
```

It manages:

- Password expiration
- Password aging
- Account expiration
- Warning periods
- Password inactivity

Syntax:

```bash
chage [options] username
```

---

# 5. Display Password Aging Information

View password aging settings.

```bash
sudo chage -l john
```

Example output:

```text
Last password change : Aug 01, 2026

Password expires : Oct 30, 2026

Password inactive : never

Account expires : never

Minimum number of days between password change : 0

Maximum number of days between password change : 90

Number of days of warning before password expires : 7
```

---

# 6. Understanding the Output

| Field | Meaning |
|---------|----------|
| Last password change | When the password was last updated |
| Password expires | Expiration date |
| Password inactive | When login becomes inactive after expiration |
| Account expires | User account expiration |
| Minimum days | Minimum wait before changing password again |
| Maximum days | Maximum password lifetime |
| Warning days | Advance warning before expiration |

---

# Part 3 – Password Expiration

---

# 7. Set Maximum Password Age

Require password changes every 90 days.

```bash
sudo chage -M 90 john
```

Verify:

```bash
sudo chage -l john
```

---

# 8. Set Minimum Password Age

Prevent users from changing passwords repeatedly.

Example:

```bash
sudo chage -m 7 john
```

Meaning:

The password cannot be changed again for:

```text
7 days
```

---

# 9. Why Minimum Password Age Exists

Without a minimum age,

a user could immediately change the password multiple times and eventually reuse the original password.

Minimum password age helps enforce password history policies.

---

# Part 4 – Warning Period

---

# 10. Set Password Warning Days

Warn users before password expiration.

Example:

```bash
sudo chage -W 7 john
```

The user receives warnings beginning:

```text
7 days before expiration
```

---

# 11. Example Timeline

```text
Day 1

↓

Password created

↓

Day 83

↓

Warning starts

↓

Day 90

↓

Password expires
```

---

# Part 5 – Password Inactivity

---

# 12. What is Password Inactivity?

After a password expires,

Linux can allow a grace period before disabling the account.

Example:

```bash
sudo chage -I 10 john
```

Meaning:

```text
Password expires

↓

10-day grace period

↓

Account becomes inactive
```

---

# 13. Disable Inactivity Period

Allow unlimited inactivity.

```bash
sudo chage -I -1 john
```

---

# Part 6 – Account Expiration

---

# 14. Account Expiration

Sometimes an account should expire completely.

Examples:

- Temporary employee
- Contractor
- Student
- Internship account

---

# 15. Set an Expiration Date

Expire an account on:

```text
December 31, 2026
```

Command:

```bash
sudo chage -E 2026-12-31 john
```

---

# 16. Remove Account Expiration

Disable expiration.

```bash
sudo chage -E -1 john
```

---

# Part 7 – Interactive Mode

---

# 17. Interactive Password Aging Configuration

Instead of remembering options,

run:

```bash
sudo chage john
```

Linux prompts for:

```text
Minimum Password Age

Maximum Password Age

Warning Days

Account Expiration

Inactive Days
```

---

# Part 8 – Real-World Examples

---

# 18. Example 1 – Company Policy

Require password changes every 90 days.

```bash
sudo chage -M 90 employee1
```

---

# 19. Example 2 – Contractor Account

Create a contractor account that expires automatically.

```bash
sudo chage -E 2026-09-30 contractor1
```

---

# 20. Example 3 – Warning Users

Notify users one week before password expiration.

```bash
sudo chage -W 7 employee1
```

---

# 21. Example 4 – Prevent Immediate Password Changes

```bash
sudo chage -m 5 employee1
```

---

# Part 9 – Common Mistakes

---

# 22. Forgetting Password Expiration

If passwords never expire,

accounts may remain vulnerable.

---

# 23. Setting Very Short Expiration Periods

Incorrect:

```text
Maximum Password Age:

5 days
```

Users become frustrated and often choose weaker passwords.

---

# 24. Forgetting Warning Days

Without warning,

users may suddenly lose access when their password expires.

---

# 25. Confusing Password Expiration with Account Expiration

Password expiration:

```text
User changes password.
```

Account expiration:

```text
User account becomes unusable.
```

These are different settings.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `chage -l user` | Display password aging information |
| `chage -M 90 user` | Set maximum password age |
| `chage -m 7 user` | Set minimum password age |
| `chage -W 7 user` | Set warning period |
| `chage -I 10 user` | Set inactivity period |
| `chage -E YYYY-MM-DD user` | Set account expiration |
| `chage -E -1 user` | Remove account expiration |
| `chage user` | Interactive configuration |

---

# Practice Exercises

## Exercise 1

Display the password aging information for your user account.

---

## Exercise 2

Configure a user so the password expires after **60 days**.

---

## Exercise 3

Set a **minimum password age of 7 days**.

---

## Exercise 4

Configure a **10-day warning period** before password expiration.

---

## Exercise 5

Create a temporary user account that expires on a specific date.

---

## Exercise 6

Explain the difference between:

- Password expiration
- Password inactivity
- Account expiration

---

## Exercise 7

Design a password policy for a small company including:

- Maximum password age
- Minimum password age
- Warning period
- Account expiration policy

---

# Summary

After completing this section, you should be able to:

- Understand the concept of password aging.
- Display password aging information using `chage`.
- Configure minimum and maximum password ages.
- Set password warning and inactivity periods.
- Configure account expiration dates.
- Apply password aging policies that improve Linux system security.