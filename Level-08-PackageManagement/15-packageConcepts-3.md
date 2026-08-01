# Package Management (Part 3)

> **Level:** Beginner to Intermediate  
> **Topic:** Debian Low-Level Package Manager (`dpkg`)
> **Goal:** Learn how the `dpkg` package manager works, understand its relationship with APT, and use it to install, remove, inspect, and manage `.deb` packages.

---

# 1. Introduction

In the previous section, you learned about **APT**, the high-level package manager used by Debian-based Linux distributions.

However, APT is built on top of another tool:

```text
dpkg
```

`dpkg` is the **low-level package manager** responsible for installing, removing, and maintaining **Debian package files (`.deb`)**.

Unlike APT, `dpkg` does **not** download packages from repositories or automatically resolve dependencies.

Understanding `dpkg` helps administrators troubleshoot package installation issues and manage packages manually.

---

# 2. What is `dpkg`?

`dpkg` stands for:

```text
Debian Package
```

It is the core package management utility for Debian-based systems.

Responsibilities of `dpkg` include:

- Installing `.deb` packages
- Removing installed packages
- Listing installed packages
- Displaying package information
- Showing installed files
- Querying package ownership

Unlike APT, `dpkg` works **only with local package files**.

---

# 3. APT vs DPKG

Although both manage software packages, they have different roles.

| Feature | APT | DPKG |
|----------|-----|------|
| Downloads packages | ✅ Yes | ❌ No |
| Resolves dependencies | ✅ Yes | ❌ No |
| Works with repositories | ✅ Yes | ❌ No |
| Installs local `.deb` files | ✅ Yes | ✅ Yes |
| Low-level package management | ❌ No | ✅ Yes |

Think of it this way:

```text
APT

↓

Uses

↓

DPKG

↓

Installs Packages
```

APT handles repositories and dependencies, while DPKG performs the actual installation.

---

# Part 1 – Installing Packages

---

# 4. Install a Local Package

Syntax:

```bash
sudo dpkg -i package.deb
```

Example:

```bash
sudo dpkg -i google-chrome.deb
```

The `-i` option means:

```text
Install
```

`dpkg` installs the package from the specified `.deb` file.

---

# 5. Installation Process

When you run:

```bash
sudo dpkg -i package.deb
```

DPKG performs the following steps:

```text
Read Package

↓

Extract Files

↓

Run Installation Scripts

↓

Copy Files

↓

Update Package Database
```

Unlike APT, it does **not** download missing dependencies.

---

# 6. Dependency Issues

Suppose you install:

```bash
sudo dpkg -i application.deb
```

If required dependencies are missing, you may see:

```text
Dependency problems prevent configuration...
```

The package may remain partially installed.

To resolve dependencies, use:

```bash
sudo apt --fix-broken install
```

APT downloads and installs the missing packages.

---

# Part 2 – Removing Packages

---

# 7. Remove a Package

Syntax:

```bash
sudo dpkg -r package-name
```

Example:

```bash
sudo dpkg -r nginx
```

This removes the package while preserving configuration files.

---

# 8. Purge a Package

Syntax:

```bash
sudo dpkg -P package-name
```

Example:

```bash
sudo dpkg -P nginx
```

The `-P` option means:

```text
Purge
```

This removes:

- Package files
- Configuration files

---

# 9. Remove vs Purge

| Command | Removes Software | Removes Configuration |
|----------|------------------|------------------------|
| `dpkg -r` | ✅ Yes | ❌ No |
| `dpkg -P` | ✅ Yes | ✅ Yes |

---

# Part 3 – Listing Installed Packages

---

# 10. List Installed Packages

Syntax:

```bash
dpkg -l
```

Example:

```bash
dpkg -l
```

This displays every package installed on the system.

---

# 11. Sample Output

```text
ii  bash
ii  curl
ii  git
ii  vim
```

Each line contains:

- Package status
- Package name
- Version
- Architecture
- Description

---

# 12. Search Installed Packages

Example:

```bash
dpkg -l | grep nginx
```

This filters the list to packages containing:

```text
nginx
```

---

# Part 4 – Viewing Installed Files

---

# 13. List Files Installed by a Package

Syntax:

```bash
dpkg -L package-name
```

Example:

```bash
dpkg -L curl
```

Sample output:

```text
/usr/bin/curl
/usr/share/doc/curl
/usr/share/man/man1/curl.1.gz
```

This shows every file installed by the package.

---

# 14. Why is This Useful?

Suppose you need to know where a program stores its documentation.

Instead of searching manually:

```bash
dpkg -L package-name
```

provides the complete list.

---

# Part 5 – Finding Package Ownership

---

# 15. Which Package Owns a File?

Syntax:

```bash
dpkg -S file
```

Example:

```bash
dpkg -S /usr/bin/ls
```

Output:

```text
coreutils: /usr/bin/ls
```

Meaning:

```text
The file belongs to:

coreutils
```

---

# 16. Practical Example

Find which package installed:

```text
/usr/bin/python3
```

Run:

```bash
dpkg -S /usr/bin/python3
```

This is useful when troubleshooting missing or corrupted files.

---

# Part 6 – Display Package Information

---

# 17. View Package Details

Syntax:

```bash
dpkg -s package-name
```

Example:

```bash
dpkg -s curl
```

Typical output includes:

- Package name
- Version
- Status
- Architecture
- Dependencies
- Description

---

# 18. Example Output

```text
Package: curl

Status: install ok installed

Version: 8.5.0
```

This confirms that the package is installed correctly.

---

# Part 7 – Configuring Packages

---

# 19. Configure a Package

Sometimes package installation is interrupted.

You can finish configuration using:

```bash
sudo dpkg --configure package-name
```

Example:

```bash
sudo dpkg --configure nginx
```

---

# 20. Configure All Pending Packages

If multiple packages are waiting to be configured:

```bash
sudo dpkg --configure -a
```

This is a common recovery command after interrupted installations.

---

# Part 8 – Real-World Examples

---

# 21. Install a Downloaded Package

Download:

```text
example.deb
```

Install:

```bash
sudo dpkg -i example.deb
```

If dependencies are missing:

```bash
sudo apt --fix-broken install
```

---

# 22. Find Which Package Installed a Command

Example:

```bash
dpkg -S /usr/bin/tar
```

Output:

```text
tar: /usr/bin/tar
```

---

# 23. List All Files Installed by Git

```bash
dpkg -L git
```

Useful when exploring installed package contents.

---

# 24. Recover an Interrupted Installation

Run:

```bash
sudo dpkg --configure -a
```

This completes pending package configuration.

---

# Part 9 – Common Mistakes

---

# 25. Expecting DPKG to Download Dependencies

Incorrect assumption:

```text
dpkg installs everything automatically.
```

Reality:

`dpkg` installs only the specified package.

Missing dependencies must be installed separately.

---

# 26. Forgetting to Fix Broken Packages

After dependency errors, use:

```bash
sudo apt --fix-broken install
```

to resolve the issue.

---

# 27. Confusing Package Names with File Names

Installation:

```bash
sudo dpkg -i package.deb
```

Removal:

```bash
sudo dpkg -r package-name
```

Notice:

- Installation uses the **file name**.
- Removal uses the **package name**.

---

# 28. Ignoring Configuration State

Interrupted installations may leave packages unconfigured.

Use:

```bash
sudo dpkg --configure -a
```

to complete the process.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `dpkg -i package.deb` | Install a local package |
| `dpkg -r package` | Remove a package |
| `dpkg -P package` | Purge a package |
| `dpkg -l` | List installed packages |
| `dpkg -L package` | List files installed by a package |
| `dpkg -S file` | Find the package that owns a file |
| `dpkg -s package` | Display package information |
| `dpkg --configure package` | Configure a package |
| `dpkg --configure -a` | Configure all pending packages |
| `apt --fix-broken install` | Resolve missing dependencies |

---

# Practice Exercises

## Exercise 1

Download a `.deb` package and install it using `dpkg -i`.

---

## Exercise 2

Intentionally install a package with missing dependencies (in a test environment) and resolve the issue using `apt --fix-broken install`.

---

## Exercise 3

List all installed packages using `dpkg -l`.

---

## Exercise 4

Find which package owns `/usr/bin/ls` using `dpkg -S`.

---

## Exercise 5

List all files installed by the `curl` package using `dpkg -L`.

---

## Exercise 6

View detailed information about the `bash` package using `dpkg -s`.

---

## Exercise 7

Explain the differences between `APT` and `DPKG` and describe when you would use each.

---

# Summary

After completing this section, you should be able to:

- Understand the role of `dpkg` as the low-level package manager.
- Install local `.deb` packages using `dpkg -i`.
- Remove and purge packages with `dpkg -r` and `dpkg -P`.
- List installed packages and inspect their contents.
- Determine which package owns a specific file.
- Recover interrupted installations using `dpkg --configure`.
- Explain the relationship between `APT` and `DPKG` and know when to use each.