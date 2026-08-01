# Package Management (Part 4)

> **Level:** Beginner to Intermediate  
> **Topic:** Debian Package Utilities (`apt-cache` and `apt-file`)
> **Goal:** Learn how to search package information, inspect dependencies, determine package availability, and identify which package contains a specific file using `apt-cache` and `apt-file`.

---

# 1. Introduction

APT provides several utility tools that help users explore package information without installing software.

Two of the most useful utilities are:

- `apt-cache`
- `apt-file`

These tools help answer questions like:

- Is a package available?
- What does a package do?
- What packages depend on another package?
- Which package contains a particular file?
- Is a command provided by a package that isn't installed yet?

These utilities are especially useful for Linux administrators and developers.

---

# Part 1 – Understanding `apt-cache`

---

# 2. What is `apt-cache`?

`apt-cache` is a command-line utility used to query the local APT package cache.

It allows you to:

- Search for packages
- View package details
- Inspect dependencies
- Check package versions
- Display repository policies

Unlike `apt install`, `apt-cache` does **not** install software.

It only reads information stored in the local package database.

---

# 3. Why Use `apt-cache`?

Suppose you want to install:

```text
nginx
```

Before installing, you may want to know:

- What version is available?
- What dependencies are required?
- Which repository provides it?
- Is it already installed?

`apt-cache` answers these questions.

---

# Part 2 – Searching for Packages

---

# 4. Search for Packages

Syntax:

```bash
apt-cache search keyword
```

Example:

```bash
apt-cache search nginx
```

Sample output:

```text
nginx

nginx-common

nginx-full

nginx-light
```

This lists packages whose names or descriptions match the search term.

---

# 5. Search Example

Search for database software:

```bash
apt-cache search mysql
```

Possible results:

```text
mysql-server

mysql-client

mysql-common
```

---

# 6. Search Tips

Searches are case-insensitive.

Example:

```bash
apt-cache search python
```

returns packages related to Python.

---

# Part 3 – Viewing Package Information

---

# 7. Display Package Details

Syntax:

```bash
apt-cache show package-name
```

Example:

```bash
apt-cache show curl
```

Typical output includes:

- Package name
- Version
- Maintainer
- Dependencies
- Description
- Installed size

---

# 8. Example Output

```text
Package:

curl

Version:

8.5.0

Depends:

libssl3

Description:

Command-line tool for transferring data
```

This helps you understand a package before installation.

---

# Part 4 – Viewing Dependencies

---

# 9. Show Dependencies

Syntax:

```bash
apt-cache depends package-name
```

Example:

```bash
apt-cache depends git
```

Sample output:

```text
Depends:

libcurl

perl

zlib1g
```

This displays packages required by the selected package.

---

# 10. Dependency Tree

Example:

```text
Git

↓

libcurl

↓

OpenSSL

↓

zlib
```

APT automatically installs these dependencies when needed.

---

# Part 5 – Repository Policy

---

# 11. Display Package Policy

Syntax:

```bash
apt-cache policy package-name
```

Example:

```bash
apt-cache policy nginx
```

Sample output:

```text
Installed:

1.24.0

Candidate:

1.26.0
```

---

# 12. Understanding Policy

The policy output shows:

- Installed version
- Available version
- Repository priority
- Package source

This is useful when troubleshooting upgrades.

---

# Part 6 – Understanding `apt-file`

---

# 13. What is `apt-file`?

`apt-file` is a utility that searches the contents of packages.

Unlike `apt-cache`, it can answer:

> "Which package contains this file?"

Even if the package is **not installed**.

---

# 14. Why is `apt-file` Useful?

Suppose you need:

```text
/usr/bin/htop
```

You don't know which package provides it.

Use:

```bash
apt-file search /usr/bin/htop
```

Output:

```text
htop:

/usr/bin/htop
```

Now you know that the file belongs to the `htop` package.

---

# 15. Installing `apt-file`

If it is not already installed:

```bash
sudo apt install apt-file
```

---

# 16. Update the Database

Before using `apt-file`, update its database.

```bash
sudo apt-file update
```

This downloads file indexes from repositories.

---

# Part 7 – Searching for Files

---

# 17. Search by File Name

Syntax:

```bash
apt-file search filename
```

Example:

```bash
apt-file search sshd_config
```

Output:

```text
openssh-server:

/etc/ssh/sshd_config
```

---

# 18. Search by Library

Example:

```bash
apt-file search libssl.so
```

Output:

```text
libssl-dev:

/usr/lib/...
```

Useful for developers looking for header files or shared libraries.

---

# 19. Search by Command

Example:

```bash
apt-file search tcpdump
```

Output:

```text
tcpdump:

/usr/sbin/tcpdump
```

This helps identify which package provides a command.

---

# Part 8 – Real-World Examples

---

# 20. Find a Missing Command

You attempt to run:

```bash
ifconfig
```

Command not found.

Search:

```bash
apt-file search ifconfig
```

Output:

```text
net-tools:

/sbin/ifconfig
```

Install:

```bash
sudo apt install net-tools
```

---

# 21. Check Package Dependencies

Before installing Apache:

```bash
apt-cache depends apache2
```

Review the required libraries and supporting packages.

---

# 22. Verify Available Versions

Check whether a newer version of Git is available.

```bash
apt-cache policy git
```

Review:

- Installed version
- Candidate version

---

# Part 9 – Common Mistakes

---

# 23. Forgetting to Update `apt-file`

If the file database is outdated, searches may fail.

Always run:

```bash
sudo apt-file update
```

before searching.

---

# 24. Confusing `apt-cache` with `apt-file`

Remember:

| Tool | Purpose |
|------|---------|
| `apt-cache` | Searches package information |
| `apt-file` | Searches files inside packages |

---

# 25. Expecting `apt-cache` to Search Installed Files

`apt-cache` works with package metadata.

To locate a file inside packages, use:

```bash
apt-file search
```

---

# 26. Assuming `apt-file` Only Works for Installed Packages

`apt-file` searches repository indexes.

It can locate files in packages that are **not yet installed**.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `apt-cache search keyword` | Search packages |
| `apt-cache show package` | Display package information |
| `apt-cache depends package` | Show dependencies |
| `apt-cache policy package` | Display package versions and repository policy |
| `apt-file update` | Download file indexes |
| `apt-file search filename` | Find which package contains a file |

---

# Practice Exercises

## Exercise 1

Search for packages related to `nginx` using `apt-cache search`.

---

## Exercise 2

Display detailed information about the `curl` package using `apt-cache show`.

---

## Exercise 3

Use `apt-cache depends` to identify the dependencies of the `git` package.

---

## Exercise 4

Check the installed and candidate versions of the `vim` package using `apt-cache policy`.

---

## Exercise 5

Install `apt-file`, update its database, and search for the package containing `sshd_config`.

---

## Exercise 6

Use `apt-file` to determine which package provides the `ifconfig` command.

---

## Exercise 7

Compare the purposes of `apt-cache` and `apt-file`, and describe when you would use each.

---

# Summary

After completing this section, you should be able to:

- Use `apt-cache` to search for packages and inspect package metadata.
- View package dependencies and repository policies.
- Understand the purpose of `apt-file` and how it differs from `apt-cache`.
- Search repository contents to determine which package provides a specific file or command.
- Use both utilities effectively for package discovery and troubleshooting on Debian-based Linux systems.