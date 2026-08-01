# Linux Permissions (Part 8)

> **Level:** Intermediate  
> **Topic:** Linux File Capabilities (`setcap` and `getcap`)
> **Goal:** Understand Linux File Capabilities, learn why they were introduced, compare them with SUID, and use the `setcap` and `getcap` commands to manage capabilities securely.

---

# 1. Introduction

In the previous section, you learned about **SUID**, which allows a program to run with the permissions of its owner.

Although SUID is useful, it has one major drawback:

If the owner is **root**, the program receives **all root privileges**.

This creates a significant security risk.

To solve this problem, modern Linux systems use **File Capabilities**.

Instead of giving a program full root access, Linux allows administrators to grant **only the specific privileges** a program requires.

---

# 2. What are Linux Capabilities?

Linux Capabilities divide the traditional **root privileges** into many smaller, independent privileges.

Instead of giving a program unlimited administrative rights, you can assign only the capabilities it needs.

For example:

```text
Program

↓

Needs to open network port 80

↓

Grant only networking capability

↓

No other root privileges
```

This follows the **Principle of Least Privilege**.

---

# 3. Why Were Capabilities Introduced?

Older Unix systems had only two privilege levels:

```text
Root

↓

Full Access
```

or

```text
Normal User

↓

Limited Access
```

There was no middle ground.

Linux Capabilities provide that middle ground by allowing fine-grained permission control.

---

# 4. SUID vs Capabilities

### Using SUID

```text
Program

↓

Runs as Root

↓

Unlimited privileges
```

---

### Using Capabilities

```text
Program

↓

Runs as Normal User

↓

Receives only specific privileges
```

Capabilities are generally considered **more secure** than SUID because they minimize unnecessary privileges.

---

# Part 1 – Common Linux Capabilities

---

# 5. Examples of Capabilities

Linux defines many capabilities.

Some common examples are:

| Capability | Purpose |
|------------|---------|
| `CAP_NET_BIND_SERVICE` | Bind to privileged ports (below 1024) |
| `CAP_NET_ADMIN` | Perform network administration tasks |
| `CAP_SYS_TIME` | Change the system clock |
| `CAP_SYS_ADMIN` | Perform various administrative operations |
| `CAP_CHOWN` | Change file ownership |
| `CAP_DAC_OVERRIDE` | Bypass standard file permission checks |

Linux supports dozens of capabilities, each controlling a specific administrative function.

---

# 6. Real-World Example

Web servers often listen on:

```text
Port 80
```

Normally, binding to ports below **1024** requires root privileges.

Instead of running the entire web server as root, assign only:

```text
CAP_NET_BIND_SERVICE
```

Now the application can use port **80** without full administrative rights.

---

# Part 2 – Viewing Capabilities

---

# 7. The `getcap` Command

Use `getcap` to display the capabilities assigned to a file.

Syntax:

```bash
getcap filename
```

Example:

```bash
getcap /usr/bin/ping
```

Possible output:

```text
/usr/bin/ping = cap_net_raw+ep
```

---

# 8. Understanding the Output

Example:

```text
/usr/bin/ping = cap_net_raw+ep
```

Meaning:

- `cap_net_raw` → Raw network access capability
- `e` → Effective
- `p` → Permitted

The program has permission to use raw network sockets without running as root.

---

# 9. Viewing All Capabilities

Display capabilities recursively.

Example:

```bash
getcap -r /usr/bin
```

This lists every executable in `/usr/bin` that has assigned capabilities.

---

# Part 3 – Assigning Capabilities

---

# 10. The `setcap` Command

Use `setcap` to assign capabilities to executable files.

Syntax:

```bash
sudo setcap capability file
```

Example:

```bash
sudo setcap cap_net_bind_service=+ep webserver
```

Now `webserver` can bind to privileged ports without running as root.

---

# 11. Verify the Assignment

Use:

```bash
getcap webserver
```

Output:

```text
webserver = cap_net_bind_service+ep
```

---

# 12. Assign Multiple Capabilities

Example:

```bash
sudo setcap cap_net_bind_service,cap_net_admin=+ep server
```

The executable now has both capabilities.

---

# Part 4 – Removing Capabilities

---

# 13. Remove All Capabilities

To remove all assigned capabilities from a file:

```bash
sudo setcap -r webserver
```

Verify:

```bash
getcap webserver
```

No output indicates that the capabilities have been removed.

---

# 14. Why Remove Capabilities?

If an application no longer requires elevated privileges, remove unnecessary capabilities to reduce security risks.

---

# Part 5 – Capabilities vs SUID

---

# 15. Comparison

| Feature | SUID | Capabilities |
|----------|------|--------------|
| Privilege Level | Full owner privileges | Specific privileges only |
| Security | Higher risk | Lower risk |
| Flexibility | Limited | Fine-grained control |
| Recommended | Legacy applications | Modern Linux systems |

---

# 16. Example

### SUID

```text
Program

↓

Runs as Root

↓

Can perform all root operations
```

---

### Capabilities

```text
Program

↓

Runs as Normal User

↓

Can perform only assigned operations
```

Capabilities reduce the potential impact of software vulnerabilities.

---

# Part 6 – Real-World Examples

---

# 17. Example 1 – `ping`

Traditionally, the `ping` command required SUID.

Modern Linux systems often use:

```text
cap_net_raw
```

This allows users to send ICMP packets without giving the program full root privileges.

---

# 18. Example 2 – Web Server

Grant permission to bind to port 80.

```bash
sudo setcap cap_net_bind_service=+ep webserver
```

The application can now listen on port **80** while running as a normal user.

---

# 19. Example 3 – Security Best Practice

Instead of:

```text
Run application as root
```

Use:

```text
Normal User

+

Specific Capability
```

This significantly reduces the attack surface.

---

# Part 7 – Best Practices

---

# 20. Follow the Principle of Least Privilege

Assign only the capabilities required by an application.

Avoid granting unnecessary privileges.

---

# 21. Audit Capabilities Regularly

Periodically review assigned capabilities.

```bash
getcap -r /
```

This helps identify executables with elevated privileges.

---

# 22. Prefer Capabilities Over SUID

For modern applications, capabilities are generally safer than SUID because they provide only the required privileges.

---

# Part 8 – Common Mistakes

---

# 23. Assuming Capabilities Replace All Permissions

Capabilities do **not** replace standard file permissions.

Linux still checks:

- Owner
- Group
- Others

Capabilities provide additional privileges when needed.

---

# 24. Forgetting to Verify

Always confirm assigned capabilities.

```bash
getcap file
```

---

# 25. Assigning Excessive Capabilities

Granting more capabilities than necessary increases security risks.

Only assign the minimum capabilities required.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `getcap file` | View file capabilities |
| `getcap -r /path` | Recursively view capabilities |
| `setcap capability=+ep file` | Assign a capability |
| `setcap -r file` | Remove all capabilities |

---

# Practice Exercises

## Exercise 1

Use `getcap` to view the capabilities assigned to the `ping` command.

---

## Exercise 2

Explain the difference between SUID and Linux Capabilities.

---

## Exercise 3

Assign `CAP_NET_BIND_SERVICE` to a test executable using `setcap`.

---

## Exercise 4

Verify the assigned capability using `getcap`.

---

## Exercise 5

Remove all capabilities from the executable using `setcap -r`.

---

## Exercise 6

Describe a scenario where Linux Capabilities are more secure than SUID.

---

## Exercise 7

Explain the Principle of Least Privilege and how Linux Capabilities help enforce it.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of Linux File Capabilities.
- Explain why capabilities were introduced as an alternative to SUID.
- View capabilities using `getcap`.
- Assign and remove capabilities using `setcap`.
- Compare SUID with Capabilities and understand their security implications.
- Apply the Principle of Least Privilege when managing Linux applications.