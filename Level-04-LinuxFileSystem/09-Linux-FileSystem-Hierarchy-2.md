# Linux Filesystem Hierarchy (Part 2)

> **Level:** Beginner  
> **Topic:** Important Linux Directories  
> **Goal:** Understand the purpose, structure, and real-world usage of the most important Linux directories: `/`, `/etc`, `/home`, `/var`, `/usr`, `/proc`, and `/sys`.

---

# 1. Introduction

Although Linux contains many top-level directories, a few are used almost every day by users, developers, and system administrators.

These directories contain:

- Operating system files
- User files
- Configuration files
- Installed applications
- Log files
- Kernel information
- Hardware information

Understanding these directories makes Linux administration much easier.

---

# 2. Root Directory (`/`)

The **Root Directory** is the starting point of the entire Linux filesystem.

Everything in Linux exists somewhere beneath this directory.

Example:

```text
/
├── etc
├── home
├── usr
├── var
└── boot
```

Unlike Windows:

```text
C:\
D:\
E:\
```

Linux has only one filesystem tree beginning with:

```text
/
```

---

## Why is the Root Directory Important?

Without the root filesystem:

- Linux cannot boot.
- Applications cannot run.
- User files cannot be accessed.

Every absolute path begins with:

```text
/
```

Examples:

```text
/home/student/Documents

/etc/passwd

/usr/bin/python3
```

---

## Example

Display the contents of the root directory.

```bash
ls /
```

Example output:

```text
bin
boot
dev
etc
home
lib
proc
root
tmp
usr
var
```

---

# 3. `/etc` – Configuration Files

The **`/etc`** directory stores system-wide configuration files.

These files determine how the operating system and installed services behave.

Unlike Windows, Linux stores most configuration settings as plain text files.

---

## Common Files

| File | Purpose |
|------|---------|
| `/etc/passwd` | User account information |
| `/etc/group` | Group information |
| `/etc/hostname` | System hostname |
| `/etc/hosts` | Local hostname resolution |
| `/etc/fstab` | Filesystem mount configuration |
| `/etc/crontab` | Scheduled tasks |
| `/etc/ssh/` | SSH server configuration |

---

## Example

List configuration files.

```bash
ls /etc
```

---

## View the Hostname

```bash
cat /etc/hostname
```

Example output:

```text
linux-server
```

---

## View Local Host Entries

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1 localhost
```

---

## Real-World Uses

System administrators modify files inside `/etc` to:

- Configure networking
- Configure SSH
- Set DNS servers
- Configure web servers
- Configure databases

---

# 4. `/home` – User Directories

Every regular Linux user has a personal directory inside:

```text
/home
```

Example:

```text
/home/alice

/home/bob

/home/student
```

---

## Typical Contents

```text
Documents
Downloads
Pictures
Music
Videos
Desktop
```

Hidden configuration files are also stored here.

Example:

```text
.bashrc
.profile
.gitconfig
```

---

## View Home Directories

```bash
ls /home
```

---

## View Your Home Directory

```bash
cd ~

pwd
```

Example:

```text
/home/student
```

---

## Why Use `/home`?

Keeping user files separate from system files makes:

- Backups easier
- Reinstallation easier
- Multi-user systems more organized

---

# 5. `/var` – Variable Data

The **`/var`** directory stores data that changes while the system is running.

Examples include:

- Log files
- Cache
- Databases
- Print queues
- Mail

---

## Common Subdirectories

```text
/var/log
/var/cache
/var/tmp
/var/spool
/var/lib
```

---

## `/var/log`

Contains system logs.

Example:

```bash
ls /var/log
```

Possible files:

```text
syslog

auth.log

boot.log

kern.log
```

---

## `/var/cache`

Stores temporary application data.

Example:

```text
Package manager cache
Browser cache
```

---

## `/var/lib`

Stores application data.

Examples:

```text
MySQL database

Docker data

Package information
```

---

## Real-World Example

A web server stores logs in:

```text
/var/log/apache2
```

A database stores its data in:

```text
/var/lib/mysql
```

---

# 6. `/usr` – User Applications

The **`/usr`** directory contains most user applications, libraries, documentation, and shared resources.

It is one of the largest directories in Linux.

---

## Common Subdirectories

```text
/usr/bin
/usr/lib
/usr/share
/usr/local
```

---

## `/usr/bin`

Contains user commands.

Examples:

```text
python3

gcc

git

vim

nano
```

---

## `/usr/share`

Stores shared documentation and resources.

Examples:

```text
Icons

Fonts

Manual pages

Application data
```

---

## `/usr/local`

Contains software installed manually by the administrator.

Example:

```text
/usr/local/bin
```

---

## Example

```bash
ls /usr/bin
```

---

# 7. `/proc` – Process Information

The **`/proc`** directory is a virtual filesystem created by the Linux kernel.

Files inside `/proc` do not exist on disk.

They are generated dynamically while the system is running.

---

## View CPU Information

```bash
cat /proc/cpuinfo
```

Example output:

```text
processor : 0
model name : Intel(R) Core(TM)
```

---

## View Memory Information

```bash
cat /proc/meminfo
```

Example:

```text
MemTotal: 16384000 kB
MemFree: 5248000 kB
```

---

## View Running Processes

Each running process has its own directory.

Example:

```text
/proc/1

/proc/205

/proc/5600
```

Each directory contains information about that process.

---

## Why is `/proc` Useful?

Administrators use it to:

- Monitor CPU
- Monitor memory
- Inspect running processes
- Read kernel parameters

---

# 8. `/sys` – Hardware Information

Like `/proc`, **`/sys`** is a virtual filesystem.

It provides information about:

- Hardware devices
- Kernel modules
- Device drivers
- Power management

---

## Example

```bash
ls /sys
```

Possible output:

```text
block

bus

class

devices

firmware
```

---

## Why is `/sys` Useful?

It allows administrators to:

- View hardware information
- Configure device settings
- Inspect kernel objects
- Manage power settings

---

# 9. Comparison of Important Directories

| Directory | Primary Purpose |
|-----------|-----------------|
| `/` | Root of the filesystem |
| `/etc` | Configuration files |
| `/home` | User directories |
| `/var` | Logs, cache, databases |
| `/usr` | Applications and libraries |
| `/proc` | Kernel and process information |
| `/sys` | Hardware and kernel information |

---

# 10. Real-World Examples

## Example 1

Find your hostname.

```bash
cat /etc/hostname
```

---

## Example 2

View your home directory.

```bash
cd ~

pwd
```

---

## Example 3

Display system logs.

```bash
ls /var/log
```

---

## Example 4

View CPU information.

```bash
cat /proc/cpuinfo
```

---

## Example 5

Display memory information.

```bash
cat /proc/meminfo
```

---

## Example 6

List installed user commands.

```bash
ls /usr/bin
```

---

# 11. Common Mistakes

## Editing Configuration Files Without Backup

Before modifying files in:

```text
/etc
```

create a backup.

---

## Saving Personal Files in `/var`

User files belong in:

```text
/home/<username>
```

---

## Deleting Files in `/proc`

Files inside `/proc` are virtual.

Do not attempt to delete or modify them unless you understand their purpose.

---

## Assuming `/usr` Contains Only User Data

Despite its name, `/usr` contains system-wide applications and libraries, not personal user files.

---

# Quick Reference

| Directory | Purpose |
|-----------|---------|
| `/` | Root filesystem |
| `/etc` | Configuration files |
| `/home` | User directories |
| `/var/log` | System logs |
| `/var/cache` | Cache files |
| `/var/lib` | Application data |
| `/usr/bin` | User commands |
| `/usr/share` | Shared resources |
| `/usr/local` | Locally installed software |
| `/proc` | Process and kernel information |
| `/sys` | Hardware and kernel information |

---

# Practice Exercises

## Exercise 1

Display the contents of:

```text
/etc
```

Identify at least five configuration files.

---

## Exercise 2

Navigate to your home directory and list all files, including hidden files.

---

## Exercise 3

View the contents of:

```text
/var/log
```

Identify three log files.

---

## Exercise 4

Display CPU and memory information using:

```bash
cat /proc/cpuinfo

cat /proc/meminfo
```

---

## Exercise 5

List the contents of:

```text
/usr/bin
```

Identify five commonly used commands.

---

## Exercise 6

Explore the `/sys` directory and identify at least three subdirectories.

---

# Summary

After completing this section, you should be able to:

- Explain the purpose of the root directory (`/`).
- Understand the role of `/etc` in storing system configuration.
- Navigate and manage user files in `/home`.
- Locate logs, caches, and application data in `/var`.
- Understand how `/usr` stores applications and shared resources.
- Use `/proc` to inspect process and kernel information.
- Explore `/sys` for hardware and kernel-related information.
- Distinguish between persistent filesystem data and virtual kernel filesystems.