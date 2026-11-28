# Package Management

**Prerequisites:** [Linux Distributions and Their Use Cases](../01-linux-foundations/03-linux-distributions-and-use-cases.md) and [Help and Manual Pages](../02-command-line-and-filesystem/02-help-and-man-pages.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Understand how Linux distributions install and maintain software using packages, repositories and package managers.

## 2. Concept

A **package** is a prepared collection of software files and metadata that a package manager can install, update or remove.

A **package manager** helps the operating system keep software organized. It can track installed versions, download software from configured repositories and resolve required dependencies.

A **repository** is a source from which packages and metadata are made available.

A **dependency** is another package or component that software needs to work.

Package managers are one reason distributions differ. The commands are not identical across all Linux families.

## 3. How It Works

On Ubuntu and Debian:

- APT is the higher-level package manager used to work with repositories and dependencies.
- `dpkg` is the lower-level tool that works with Debian package files and the local package database.
- `apt update` refreshes the local package index. It does not itself upgrade installed packages.
- `apt upgrade` installs available upgrades for installed packages.

Other common package-manager families:

| Distribution family | Package format / tools | Common package manager |
|---|---|---|
| Debian / Ubuntu | `.deb` | APT (`apt`), with `dpkg` underneath |
| Fedora / RHEL | `.rpm` | DNF (RPM-based) |
| Arch Linux | `.pkg.tar.*` | Pacman |
| Alpine Linux | `.apk` | apk |
| openSUSE | `.rpm` | Zypper |

Use your distribution's documentation before applying commands from another family.

## 4. Commands / Examples

The examples below are for Ubuntu/Debian. Installing or removing packages changes your system, so use a lab machine and read the proposed changes before confirming.

Refresh repository metadata:

~~~bash
sudo apt update
~~~

Search for a package:

~~~bash
apt search tree
apt show tree
~~~

Install it:

~~~bash
sudo apt install tree
tree --version
~~~

Check whether the package is already installed:

~~~bash
dpkg -s tree
~~~

If it is not installed, install it and inspect its files:

~~~bash
sudo apt install tree
tree --version
dpkg -L tree
~~~

If it was already installed before the exercise, do not remove it. If you installed it specifically for this lesson, you can remove that test installation:

~~~bash
sudo apt remove tree
~~~

`apt remove` normally leaves system-wide configuration files. `apt purge` also removes package configuration; use it only when you understand what will be removed.

Check possible upgrades:

~~~bash
apt list --upgradable
~~~

To apply available upgrades on an Ubuntu/Debian lab:

~~~bash
sudo apt upgrade
~~~

Review the proposed list before confirming. Do not interrupt an active package transaction.

### Other distribution examples

These are examples only; do not run them on Ubuntu:

~~~bash
# Fedora
sudo dnf search tree
sudo dnf install tree

# Arch Linux
pacman -Ss tree
sudo pacman -S tree

# Alpine Linux
apk search tree
sudo apk add tree
~~~

| Command | What it does |
|---|---|
| `apt update` | Refreshes APT repository indexes. |
| `apt search name` | Searches available package metadata. |
| `apt show name` | Displays package information. |
| `apt install name` | Installs a package and resolves dependencies. |
| `apt remove name` | Removes a package while normally retaining configuration. |
| `apt upgrade` | Upgrades installed packages using available repository versions. |
| `dpkg -l name` | Queries the local Debian package database. |
| `dpkg -L name` | Lists files installed by a Debian package. |

**Safety:** Prefer official distribution repositories. Do not add unknown repositories or run downloaded installation scripts simply because a website tells you to.

## 5. Try It Yourself

On an Ubuntu/Debian lab where you have administrator access:

1. Run `apt search tree`.
2. Inspect the package with `apt show tree`.
3. Install it with `sudo apt install tree`.
4. Run `tree --version`.
5. Inspect its package files with `dpkg -L tree`.
6. Remove it with `sudo apt remove tree`.

If you do not have administrator access, complete the search and inspection tasks only.

## 6. Mini Challenge

A teammate asks you to install a tool on Ubuntu but does not know whether it is already installed.

Describe the steps you would take to search for the package, inspect its description, install it from a configured repository and verify the result.

Then explain why the same commands should not be copied directly to Fedora or Arch Linux.

## 7. Quick Recap

- Packages are managed collections of software files and metadata.
- Repositories provide packages and package metadata.
- Dependencies are other components that software needs.
- Ubuntu/Debian commonly use APT and dpkg; Fedora/RHEL use DNF; Arch uses Pacman; Alpine uses apk.
- `apt update` refreshes indexes; `apt upgrade` upgrades installed packages.
- Prefer trusted distribution repositories and review package changes.

## 8. Next Step

Level 04 is complete. Continue to [Level 05 — Shell Scripting and Automation](../05-shell-scripting-and-automation/01-shell-environment-and-variables.md) when that lesson is published.

## 9. References

- [Ubuntu — Install and manage packages](https://ubuntu.com/server/docs/how-to/software/package-management/)
- [Ubuntu — User management](https://ubuntu.com/server/docs/how-to/security/user-management/)
- [Fedora — Package management system](https://fedoraproject.org/wiki/Package_management_system)
- [Arch Linux — Pacman](https://wiki.archlinux.org/title/Pacman)
- [Alpine Linux — Package management](https://wiki.alpinelinux.org/wiki/Alpine_Linux_package_management)
