# Linux Users & Groups (Part 7)

> **Level:** Beginner  
> **Topic:** Linux Authentication and PAM (Pluggable Authentication Modules)
> **Goal:** Understand how Linux authentication works, learn the authentication process, explore PAM architecture, and understand how applications securely authenticate users.

---

# 1. Introduction

Every time you log into a Linux system, several security checks occur before access is granted.

For example, when you log in using:

- SSH
- Console
- GUI Login
- `su`
- `sudo`

Linux must answer two important questions:

1. **Who are you?**
2. **Are you allowed to do this?**

These checks are handled by the Linux authentication system.

Most modern Linux distributions use **PAM (Pluggable Authentication Modules)** to manage authentication.

---

# Part 1 – Authentication Basics

---

# 2. What is Authentication?

**Authentication** is the process of verifying a user's identity.

It answers the question:

```text
"Who are you?"
```

Example:

```text
Username:

john

Password:

********
```

Linux verifies the credentials before allowing access.

---

# 3. Authentication vs Authorization

Many beginners confuse these two concepts.

| Authentication | Authorization |
|----------------|---------------|
| Verifies identity | Determines permissions |
| "Who are you?" | "What are you allowed to do?" |
| Happens first | Happens after authentication |

Example:

```text
Login

↓

Authentication

↓

Successful Login

↓

Authorization

↓

Access Granted
```

---

# 4. Real-World Example

Imagine entering an office building.

Step 1:

Security guard checks your ID card.

```text
Authentication
```

Step 2:

The guard checks which rooms you're allowed to enter.

```text
Authorization
```

Linux follows the same principle.

---

# Part 2 – Linux Login Process

---

# 5. What Happens During Login?

When a user logs in, Linux performs several steps.

```text
User enters:

Username

↓

Password

↓

Linux checks user account

↓

Password hash verified

↓

Authentication successful

↓

User session starts
```

---

# 6. Authentication Flow

A simplified authentication flow looks like this:

```text
User

↓

Login Program

↓

PAM

↓

/etc/shadow

↓

Password Verified

↓

Access Granted
```

If the password is incorrect:

```text
Access Denied
```

---

# 7. Where Does Linux Verify Passwords?

Linux checks:

```text
/etc/shadow
```

The entered password is hashed.

Linux compares the generated hash with the stored hash.

If both hashes match:

```text
Authentication Successful
```

---

# Part 3 – What is PAM?

---

# 8. What is PAM?

PAM stands for:

```text
Pluggable Authentication Modules
```

It is a framework that allows Linux applications to use a common authentication system.

Instead of every application implementing its own authentication logic,

they all rely on PAM.

---

# 9. Why PAM Exists

Without PAM:

Every application would need to implement:

- Password verification
- Authentication rules
- Security policies

Example:

```text
SSH

↓

Own authentication

Login

↓

Own authentication

sudo

↓

Own authentication
```

This would be difficult to maintain.

With PAM:

```text
SSH

↓

PAM

Login

↓

PAM

sudo

↓

PAM
```

All applications use the same authentication framework.

---

# 10. Benefits of PAM

PAM provides:

- Centralized authentication
- Consistent security policies
- Flexible configuration
- Easy integration with different authentication methods
- Improved maintainability

---

# Part 4 – PAM Architecture

---

# 11. PAM Components

The authentication process involves several components.

```text
User

↓

Application

↓

PAM

↓

Authentication Modules

↓

System Databases
```

---

# 12. PAM Configuration Files

PAM configuration files are typically stored in:

```text
/etc/pam.d/
```

List them:

```bash
ls /etc/pam.d
```

Example:

```text
login

sshd

sudo

passwd

su
```

Each application has its own PAM configuration file.

---

# 13. Example

Display the configuration for SSH.

```bash
cat /etc/pam.d/sshd
```

Or view the configuration for `sudo`.

```bash
cat /etc/pam.d/sudo
```

---

# Part 5 – PAM Module Types

---

# 14. PAM Module Categories

PAM modules are grouped into four management types.

| Module Type | Purpose |
|--------------|----------|
| `auth` | Verify identity |
| `account` | Check account restrictions |
| `password` | Manage password changes |
| `session` | Configure user sessions |

---

# 15. Authentication (`auth`)

Responsible for:

- Password verification
- Biometric authentication
- Smart card authentication

Example:

```text
User enters password

↓

auth module verifies it
```

---

# 16. Account Management (`account`)

Checks:

- Is the account expired?
- Is login permitted?
- Is the account locked?

Example:

```text
Account expired

↓

Login denied
```

---

# 17. Password Management (`password`)

Used when passwords are changed.

Example:

```bash
passwd
```

PAM enforces password policies during the change.

---

# 18. Session Management (`session`)

Runs after successful login.

Examples:

- Create user session
- Mount user resources
- Record login information
- Apply environment settings

---

# Part 6 – Applications That Use PAM

---

# 19. Common Applications

Many Linux applications use PAM.

Examples:

- SSH (`sshd`)
- Console login
- Display managers (GUI login)
- `sudo`
- `su`
- `passwd`

---

# 20. Example – SSH Login

Authentication flow:

```text
SSH Client

↓

sshd

↓

PAM

↓

/etc/shadow

↓

Authentication

↓

Shell
```

---

# 21. Example – `sudo`

When a user runs:

```bash
sudo apt update
```

PAM verifies:

- User identity
- Password (if required)
- Authorization

Only then is the command executed with elevated privileges.

---

# Part 7 – Security Best Practices

---

# 22. Use Strong Passwords

Always use passwords that are:

- Long
- Unique
- Difficult to guess

---

# 23. Avoid Sharing Accounts

Each user should have an individual account.

Incorrect:

```text
admin
```

used by everyone.

Correct:

```text
alice

bob

charlie
```

---

# 24. Remove Unused Accounts

Old accounts should be:

- Locked
- Disabled
- Deleted when appropriate

---

# 25. Review Group Memberships

Users should belong only to the groups they need.

Example:

```text
Developers

↓

developers

Not

↓

sudo
```

unless administrative privileges are required.

---

# 26. Monitor Login Activity

Administrators should regularly review:

- Successful logins
- Failed login attempts
- Authentication logs

This helps detect suspicious activity.

---

# Part 8 – Common Mistakes

---

# 27. Confusing Authentication with Authorization

Remember:

Authentication:

```text
Who are you?
```

Authorization:

```text
What are you allowed to do?
```

---

# 28. Editing PAM Files Without Understanding Them

Incorrect changes in:

```text
/etc/pam.d/
```

can prevent users (including administrators) from logging in.

Always test changes carefully and keep backup access available.

---

# 29. Disabling Security Policies

Weak password requirements or disabled authentication checks reduce system security.

Follow organizational security policies whenever possible.

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| Authentication | Verifies user identity |
| Authorization | Determines permissions |
| PAM | Pluggable Authentication Modules |
| `/etc/pam.d/` | PAM configuration directory |
| `auth` | Authentication module |
| `account` | Account validation |
| `password` | Password management |
| `session` | Session management |

---

# Practice Exercises

## Exercise 1

Explain the difference between authentication and authorization.

---

## Exercise 2

Draw the Linux authentication flow from user login to shell access.

---

## Exercise 3

List the four PAM module types and describe the purpose of each.

---

## Exercise 4

List five Linux applications that use PAM.

---

## Exercise 5

Display the contents of the `/etc/pam.d` directory and identify the configuration files for `login`, `sshd`, and `sudo`.

---

## Exercise 6

Explain why Linux uses PAM instead of having each application implement its own authentication mechanism.

---

## Exercise 7

List five best practices for securing user authentication on a Linux system.

---

# Summary

After completing this section, you should be able to:

- Explain the difference between authentication and authorization.
- Describe the Linux login and authentication process.
- Understand the purpose and architecture of PAM.
- Identify the four PAM management module types.
- Recognize common Linux applications that rely on PAM.
- Apply authentication best practices to improve Linux system security.