# Package Management (Part 5)

> **Level:** Beginner to Intermediate  
> **Topic:** Red Hat Package Management (`rpm`)
> **Goal:** Understand the RPM package management system, learn how to install, upgrade, remove, query, and verify RPM packages, and understand how RPM differs from DNF/YUM.

---

# 1. Introduction

Not all Linux distributions use the Debian package management system.

Many enterprise Linux distributions belong to the **Red Hat family**, including:

- Red Hat Enterprise Linux (RHEL)
- Rocky Linux
- AlmaLinux
- CentOS Stream
- Oracle Linux
- Fedora

These distributions use the **RPM Package Manager (RPM)**.

RPM is the low-level package management tool for Red Hat-based systems, similar to how `dpkg` works on Debian-based systems.

---

# 2. What is RPM?

**RPM** stands for:

```text
RPM Package Manager
```

Originally it meant:

```text
Red Hat Package Manager
```

It is responsible for:

- Installing RPM packages
- Removing packages
- Upgrading software
- Querying installed packages
- Verifying package integrity
- Maintaining the RPM package database

RPM works directly with package files that have the extension:

```text
.rpm
```

---

# 3. RPM Workflow

Unlike DNF, RPM works with **local package files**.

Typical workflow:

```text
Download RPM File

↓

Run rpm Command

↓

Install Files

↓

Update RPM Database
```

Notice that RPM does **not** automatically download packages from repositories.

---

# 4. RPM vs DNF

Many beginners confuse these two tools.

| Feature | RPM | DNF |
|----------|-----|-----|
| Low-level package manager | ✅ Yes | ❌ No |
| Repository support | ❌ No | ✅ Yes |
| Dependency resolution | ❌ Limited | ✅ Automatic |
| Package downloads | ❌ No | ✅ Yes |
| System updates | ❌ No | ✅ Yes |

Think of the relationship like this:

```text
DNF

↓

Uses

↓

RPM

↓

Installs Packages
```

---

# Part 1 – Installing RPM Packages

---

# 5. Install a Package

Syntax:

```bash
sudo rpm -i package.rpm
```

Example:

```bash
sudo rpm -i example.rpm
```

Option:

```text
-i

↓

Install
```

RPM installs the specified package.

---

# 6. Installation Process

During installation, RPM performs the following steps:

```text
Read Package

↓

Verify Package

↓

Extract Files

↓

Copy Files

↓

Update RPM Database
```

---

# 7. Dependency Problems

Suppose you install:

```bash
sudo rpm -i application.rpm
```

If required libraries are missing, RPM may display:

```text
Failed dependencies
```

Unlike DNF, RPM does **not** automatically download missing dependencies.

Administrators must install the required packages manually or use DNF instead.

---

# Part 2 – Upgrading Packages

---

# 8. Upgrade a Package

Syntax:

```bash
sudo rpm -U package.rpm
```

Example:

```bash
sudo rpm -U nginx.rpm
```

Option:

```text
-U

↓

Upgrade
```

If the package already exists, RPM upgrades it.

If it does not exist, RPM installs it.

---

# 9. Upgrade Workflow

```text
Existing Package

↓

New RPM Package

↓

Replace Old Version

↓

Update Database
```

---

# 10. Fresh Install vs Upgrade

| Command | Purpose |
|----------|----------|
| `rpm -i` | Install new package |
| `rpm -U` | Upgrade existing package |

---

# Part 3 – Removing Packages

---

# 11. Remove a Package

Syntax:

```bash
sudo rpm -e package-name
```

Example:

```bash
sudo rpm -e nginx
```

Option:

```text
-e

↓

Erase
```

RPM removes the installed package.

---

# 12. Important Note

When removing software:

Do **not** specify the `.rpm` file.

Incorrect:

```bash
sudo rpm -e nginx.rpm
```

Correct:

```bash
sudo rpm -e nginx
```

RPM removes packages by **package name**, not by file name.

---

# Part 4 – Querying Packages

---

# 13. List Installed Packages

Syntax:

```bash
rpm -q package-name
```

Example:

```bash
rpm -q bash
```

Output:

```text
bash-5.2
```

---

# 14. Query Multiple Packages

Example:

```bash
rpm -q bash vim curl
```

Displays information for all requested packages.

---

# 15. List All Installed Packages

Example:

```bash
rpm -qa
```

Option:

```text
-a

↓

All
```

This displays every installed RPM package.

---

# Part 5 – Viewing Package Information

---

# 16. Display Package Information

Syntax:

```bash
rpm -qi package-name
```

Example:

```bash
rpm -qi curl
```

Typical output:

- Package name
- Version
- Release
- Architecture
- Install date
- License
- Vendor
- Summary

---

# 17. Example Output

```text
Name:

curl

Version:

8.5

Architecture:

x86_64

License:

MIT
```

Useful for auditing installed software.

---

# Part 6 – Listing Installed Files

---

# 18. List Files in a Package

Syntax:

```bash
rpm -ql package-name
```

Example:

```bash
rpm -ql bash
```

Output:

```text
/bin/bash

/usr/share/doc/bash
```

This lists every file installed by the package.

---

# 19. Why is This Useful?

Suppose you want to know:

```text
Where is the bash executable?
```

Instead of searching manually:

```bash
rpm -ql bash
```

provides the complete list.

---

# Part 7 – Verifying Packages

---

# 20. Verify an Installed Package

Syntax:

```bash
rpm -V package-name
```

Example:

```bash
rpm -V bash
```

RPM compares installed files against the package database.

It checks:

- File size
- Permissions
- Ownership
- Checksums
- Modification time

---

# 21. Why Verify Packages?

Verification helps detect:

- Corrupted files
- Unauthorized modifications
- Missing files
- Accidental changes

System administrators often verify critical system packages after security incidents.

---

# Part 8 – Real-World Examples

---

# 22. Install a Downloaded RPM

Download:

```text
example.rpm
```

Install:

```bash
sudo rpm -i example.rpm
```

---

# 23. Upgrade Software

Replace an older package with a newer version.

```bash
sudo rpm -U application.rpm
```

---

# 24. View Package Files

Determine every file installed by OpenSSH.

```bash
rpm -ql openssh
```

---

# 25. Verify Bash

Check whether the Bash package has been modified.

```bash
rpm -V bash
```

---

# Part 9 – Common Mistakes

---

# 26. Expecting RPM to Resolve Dependencies

Many beginners expect RPM to install required libraries automatically.

It does not.

If dependencies are missing, use:

```text
DNF
```

instead.

---

# 27. Removing Packages Using File Names

Remember:

Installation:

```bash
rpm -i package.rpm
```

Removal:

```bash
rpm -e package-name
```

The removal command uses the **package name**, not the file.

---

# 28. Confusing RPM with DNF

RPM is a **low-level** package manager.

DNF is a **high-level** package manager.

Use DNF for routine software installation and updates.

Use RPM for manual package management and troubleshooting.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `rpm -i package.rpm` | Install a package |
| `rpm -U package.rpm` | Upgrade a package |
| `rpm -e package` | Remove a package |
| `rpm -q package` | Query an installed package |
| `rpm -qa` | List all installed packages |
| `rpm -qi package` | Display package information |
| `rpm -ql package` | List files installed by a package |
| `rpm -V package` | Verify package integrity |

---

# Practice Exercises

## Exercise 1

Install a local RPM package using `rpm -i`.

---

## Exercise 2

Upgrade an installed package using `rpm -U`.

---

## Exercise 3

List every installed RPM package using `rpm -qa`.

---

## Exercise 4

Display detailed information about the `bash` package using `rpm -qi`.

---

## Exercise 5

List all files installed by the `curl` package using `rpm -ql`.

---

## Exercise 6

Verify the integrity of the `bash` package using `rpm -V`.

---

## Exercise 7

Explain the differences between RPM and DNF and describe situations where each tool is appropriate.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of the RPM Package Manager.
- Install, upgrade, and remove RPM packages using `rpm`.
- Query installed packages and inspect package details.
- List the files installed by a package.
- Verify package integrity using `rpm -V`.
- Explain the relationship between RPM and DNF and know when to use each.