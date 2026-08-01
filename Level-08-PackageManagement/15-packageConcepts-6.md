# Package Management (Part 6)

> **Level:** Beginner to Intermediate  
> **Topic:** Modern Red Hat Package Managers (`yum` and `dnf`)
> **Goal:** Learn how to use `yum` and `dnf` to install, update, remove, search, and manage software packages on Red Hat-based Linux distributions, and understand the evolution from YUM to DNF.

---

# 1. Introduction

In the previous section, you learned about **RPM**, the low-level package manager used by Red Hat-based Linux distributions.

However, RPM has an important limitation:

- It does not automatically resolve dependencies.
- It cannot download packages from repositories.
- It requires manual package management.

To simplify software management, Red Hat introduced **YUM**, which was later replaced by **DNF**.

Today, **DNF** is the default package manager on most modern Red Hat-based systems.

---

# 2. Evolution of Red Hat Package Managers

The package management system evolved over time.

```text
RPM

↓

YUM

↓

DNF
```

Each generation improved:

- Performance
- Dependency resolution
- Repository management
- Package handling
- Transaction history

---

# 3. What is YUM?

**YUM** stands for:

```text
Yellowdog Updater Modified
```

It is a high-level package manager built on top of RPM.

YUM provides:

- Automatic dependency resolution
- Repository management
- Software installation
- Package updates
- Package removal

Although newer systems use DNF, many enterprise systems still use YUM.

---

# 4. What is DNF?

**DNF** stands for:

```text
Dandified YUM
```

DNF is the successor to YUM.

Advantages include:

- Faster dependency resolution
- Better performance
- Improved memory usage
- More reliable package transactions
- Enhanced plugin support

Modern distributions such as Fedora, Rocky Linux, AlmaLinux, and RHEL 8+ use DNF.

---

# Part 1 – Installing Packages

---

# 5. Install a Package Using DNF

Syntax:

```bash
sudo dnf install package-name
```

Example:

```bash
sudo dnf install nginx
```

DNF automatically:

- Searches repositories
- Resolves dependencies
- Downloads packages
- Verifies signatures
- Installs software

---

# 6. Install Multiple Packages

Example:

```bash
sudo dnf install git vim curl
```

DNF installs all requested packages in a single operation.

---

# 7. Install Using YUM

Older systems use:

```bash
sudo yum install nginx
```

The behavior is similar to DNF.

---

# Part 2 – Updating Software

---

# 8. Update Installed Packages

Syntax:

```bash
sudo dnf update
```

Example:

```bash
sudo dnf update
```

DNF:

- Checks repositories
- Finds newer versions
- Downloads updates
- Installs upgraded packages

---

# 9. Update a Specific Package

Example:

```bash
sudo dnf update git
```

Only the specified package is updated.

---

# 10. Update Using YUM

Older systems use:

```bash
sudo yum update
```

Functionality is similar to DNF.

---

# Part 3 – Removing Packages

---

# 11. Remove a Package

Syntax:

```bash
sudo dnf remove package-name
```

Example:

```bash
sudo dnf remove nginx
```

DNF removes the package while checking for dependency impacts.

---

# 12. Remove Multiple Packages

Example:

```bash
sudo dnf remove git curl
```

Multiple packages can be removed in one command.

---

# 13. Remove Using YUM

Older systems use:

```bash
sudo yum remove nginx
```

---

# Part 4 – Searching and Viewing Packages

---

# 14. Search for Packages

Syntax:

```bash
dnf search keyword
```

Example:

```bash
dnf search docker
```

DNF displays packages whose names or descriptions match the keyword.

---

# 15. Display Package Information

Syntax:

```bash
dnf info package-name
```

Example:

```bash
dnf info nginx
```

Typical information includes:

- Version
- Repository
- Architecture
- Description
- Installed size
- License

---

# 16. List Packages

Display available packages:

```bash
dnf list
```

Display installed packages:

```bash
dnf list installed
```

Display available updates:

```bash
dnf list updates
```

---

# Part 5 – Package History

---

# 17. What is Transaction History?

Every package operation performed by DNF or YUM is stored as a **transaction**.

Examples include:

- Installations
- Updates
- Removals
- Downgrades

Transaction history helps administrators audit and troubleshoot package changes.

---

# 18. View DNF History

Syntax:

```bash
dnf history
```

Example output:

```text
ID     Command

15     install nginx

16     update

17     remove vim
```

Each transaction has a unique ID.

---

# 19. View YUM History

Older systems use:

```bash
yum history
```

This displays similar transaction information.

---

# 20. View Transaction Details

Syntax:

```bash
dnf history info ID
```

Example:

```bash
dnf history info 15
```

This displays:

- Packages installed
- Packages removed
- User who executed the command
- Date and time
- Transaction status

---

# 21. Undo a Transaction

DNF allows administrators to reverse certain transactions.

Syntax:

```bash
sudo dnf history undo ID
```

Example:

```bash
sudo dnf history undo 15
```

This attempts to undo transaction **15**.

---

# Part 6 – Repository Management

---

# 22. List Repositories

Display enabled repositories:

```bash
dnf repolist
```

Example output:

```text
AppStream

BaseOS

Extras
```

Repositories provide the packages available for installation.

---

# 23. List All Repositories

```bash
dnf repolist all
```

Shows both enabled and disabled repositories.

---

# 24. Enable or Disable Repositories

Temporarily enable a repository:

```bash
sudo dnf --enablerepo=repository-name install package
```

Temporarily disable a repository:

```bash
sudo dnf --disablerepo=repository-name install package
```

This is useful when testing software from different sources.

---

# Part 7 – Cache Management

---

# 25. Why Does DNF Use a Cache?

Downloaded packages and repository metadata are stored locally.

Benefits include:

- Faster package operations
- Reduced network usage
- Offline access to previously downloaded packages

---

# 26. Clean the Cache

Remove cached package files:

```bash
sudo dnf clean packages
```

Remove all cached data:

```bash
sudo dnf clean all
```

Cleaning the cache can free disk space and refresh outdated metadata.

---

# Part 8 – Real-World Examples

---

# 27. Install a Web Server

```bash
sudo dnf install httpd
```

DNF automatically installs Apache and all required dependencies.

---

# 28. Update the Entire System

```bash
sudo dnf update
```

This updates every installed package to the latest available version.

---

# 29. Search for Development Tools

```bash
dnf search gcc
```

DNF lists packages related to the GNU Compiler Collection.

---

# 30. Review Recent Package Activity

```bash
dnf history
```

This helps determine which packages were recently installed or removed.

---

# Part 9 – Common Mistakes

---

# 31. Confusing RPM with DNF

Remember:

| Tool | Purpose |
|------|---------|
| RPM | Low-level package manager |
| DNF | High-level package manager |

Use DNF for routine package management.

---

# 32. Forgetting Administrative Privileges

Most package operations require root privileges.

Use:

```bash
sudo dnf install package
```

instead of:

```bash
dnf install package
```

---

# 33. Ignoring Transaction History

Package history is valuable for troubleshooting.

Before investigating installation issues, check:

```bash
dnf history
```

---

# 34. Cleaning the Cache Too Frequently

The package cache improves performance.

Only clean it when:

- Disk space is limited
- Repository metadata is corrupted
- Troubleshooting package issues

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `dnf install package` | Install a package |
| `dnf update` | Update installed packages |
| `dnf remove package` | Remove a package |
| `dnf search keyword` | Search for packages |
| `dnf info package` | Display package information |
| `dnf list installed` | List installed packages |
| `dnf list updates` | List available updates |
| `dnf history` | View package transaction history |
| `dnf history info ID` | Display transaction details |
| `dnf history undo ID` | Undo a transaction |
| `dnf repolist` | List enabled repositories |
| `dnf clean all` | Remove cached data |
| `yum install package` | Install a package (older systems) |
| `yum update` | Update packages (older systems) |
| `yum remove package` | Remove a package (older systems) |
| `yum history` | View package history (older systems) |

---

# Practice Exercises

## Exercise 1

Install the `httpd` package using DNF and verify that all dependencies are installed automatically.

---

## Exercise 2

Update the system using `dnf update` and explain what happens during the process.

---

## Exercise 3

Search for packages related to `docker` using `dnf search`.

---

## Exercise 4

Display detailed information about the `bash` package using `dnf info`.

---

## Exercise 5

View the package transaction history using `dnf history` and identify the most recent transaction.

---

## Exercise 6

List all enabled repositories using `dnf repolist`.

---

## Exercise 7

Compare **RPM**, **YUM**, and **DNF**, highlighting their roles and differences.

---

# Summary

After completing this section, you should be able to:

- Explain the evolution from RPM to YUM and DNF.
- Install, update, remove, and search for packages using DNF.
- View package information and package lists.
- Use transaction history to audit and troubleshoot package operations.
- Manage repositories and clean the DNF cache.
- Understand the similarities and differences between YUM and DNF.
- Choose the appropriate package management tool for Red Hat-based Linux systems.