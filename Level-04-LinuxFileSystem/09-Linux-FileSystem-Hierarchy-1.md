# Linux Filesystem Hierarchy (Part 1)

> **Level:** Beginner  
> **Topic:** Linux Filesystem Hierarchy (Filesystem Hierarchy Standard - FHS)  
> **Goal:** Understand how the Linux filesystem is organized, the purpose of each top-level directory, and how Linux stores files and system resources.

---

# 1. Introduction

Unlike Windows, which organizes storage using drive letters such as:

```text
C:\
D:\
E:\
```

Linux organizes everything under **a single directory tree**.

Everything begins from one directory called the **Root Directory**.

Every file, directory, storage device, process, and configuration file is located somewhere beneath this root.

Example:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

This standardized layout is known as the **Filesystem Hierarchy Standard (FHS).**

---

# 2. What is the Filesystem Hierarchy Standard (FHS)?

The **Filesystem Hierarchy Standard (FHS)** defines where files and directories should be stored in Linux systems.

Because of FHS:

- Ubuntu
- Debian
- Fedora
- CentOS
- Rocky Linux
- Red Hat Enterprise Linux

all organize their files in a similar way.

This consistency makes Linux administration easier because important files are found in predictable locations.

---

# 3. Root Directory (`/`)

The **Root Directory** is the top-most directory in Linux.

It is represented by:

```text
/
```

Every other directory is a child of the root directory.

Example:

```text
/
├── home
├── etc
├── var
└── usr
```

If the root filesystem becomes unavailable, the operating system cannot function correctly.

---

# 4. Linux Filesystem Tree

A simplified Linux directory structure:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
│   ├── alice
│   └── bob
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
│   ├── bin
│   ├── lib
│   └── share
└── var
    ├── log
    ├── cache
    └── spool
```

Each directory has a specific purpose.

---

# 5. Top-Level Directories

---

# 5.1 `/bin`

The **`/bin`** directory contains essential user commands.

These commands are required even when the system is running in rescue mode.

Examples:

```text
ls
cp
mv
cat
echo
pwd
rm
mkdir
```

Example:

```bash
ls /bin
```

---

# 5.2 `/boot`

Contains files required during system startup.

Typical contents include:

- Linux kernel
- Initial RAM disk (initramfs/initrd)
- Bootloader files (GRUB)

Example:

```bash
ls /boot
```

Possible output:

```text
vmlinuz
initrd.img
grub/
```

---

# 5.3 `/dev`

Contains **device files**.

Linux treats hardware devices as files.

Examples:

```text
/dev/sda
/dev/sda1
/dev/null
/dev/random
/dev/tty
```

Example:

```bash
ls /dev
```

---

# 5.4 `/etc`

Contains **system-wide configuration files**.

Examples:

```text
passwd
group
hostname
hosts
fstab
ssh/
```

Example:

```bash
ls /etc
```

---

# 5.5 `/home`

Contains personal directories for regular users.

Example:

```text
/home/alice
/home/bob
```

Each user stores:

- Documents
- Downloads
- Pictures
- Videos
- Configuration files

Example:

```bash
ls /home
```

---

# 5.6 `/lib`

Contains essential shared libraries required by programs in:

```text
/bin
```

and

```text
/sbin
```

Also contains kernel modules.

Example:

```bash
ls /lib
```

---

# 5.7 `/media`

Used for automatically mounted removable devices.

Examples:

- USB drives
- DVDs
- External hard disks

Example:

```text
/media/student/USB
```

---

# 5.8 `/mnt`

Used as a temporary mount point.

System administrators often mount filesystems here manually.

Example:

```bash
sudo mount /dev/sdb1 /mnt
```

---

# 5.9 `/opt`

Contains optional third-party software.

Examples:

```text
/opt/google
/opt/vscode
```

Many commercial applications install here.

---

# 5.10 `/proc`

A virtual filesystem created by the Linux kernel.

It contains information about:

- Running processes
- CPU
- Memory
- Kernel settings

Example:

```bash
ls /proc
```

View CPU information:

```bash
cat /proc/cpuinfo
```

View memory information:

```bash
cat /proc/meminfo
```

---

# 5.11 `/root`

The home directory of the **root user**.

Do not confuse it with:

```text
/
```

Example:

```text
/root
```

Only the root user normally has access.

---

# 5.12 `/run`

Stores temporary runtime information.

Examples:

- Process IDs (PID files)
- Runtime sockets
- Lock files

Contents are recreated after every reboot.

---

# 5.13 `/sbin`

Contains essential **system administration commands**.

Examples:

```text
fsck
mount
reboot
shutdown
ip
```

These commands are primarily intended for the system administrator.

---

# 5.14 `/srv`

Contains data served by system services.

Examples:

```text
FTP server
HTTP server
Web applications
```

Example:

```text
/srv/www
```

---

# 5.15 `/sys`

A virtual filesystem that exposes information about:

- Hardware
- Kernel
- Device drivers

Example:

```bash
ls /sys
```

---

# 5.16 `/tmp`

Stores temporary files.

Applications often use this directory while running.

Files may be deleted automatically after reboot.

Example:

```bash
touch /tmp/testfile
```

---

# 5.17 `/usr`

Contains user applications, libraries, documentation, and shared resources.

Common subdirectories:

```text
/usr/bin
/usr/lib
/usr/share
/usr/local
```

Examples:

```bash
ls /usr/bin
```

---

# 5.18 `/var`

Stores data that changes frequently.

Examples:

```text
Logs
Mail
Cache
Databases
Print queues
```

Common directories:

```text
/var/log
/var/cache
/var/tmp
```

Example:

```bash
ls /var/log
```

---

# 6. Directory Summary

| Directory | Purpose |
|-----------|---------|
| `/` | Root of the filesystem |
| `/bin` | Essential user commands |
| `/boot` | Bootloader and kernel files |
| `/dev` | Device files |
| `/etc` | Configuration files |
| `/home` | User home directories |
| `/lib` | Shared libraries |
| `/media` | Removable media |
| `/mnt` | Temporary mount points |
| `/opt` | Optional software |
| `/proc` | Process and kernel information |
| `/root` | Root user's home directory |
| `/run` | Runtime data |
| `/sbin` | System administration commands |
| `/srv` | Service data |
| `/sys` | Hardware and kernel information |
| `/tmp` | Temporary files |
| `/usr` | User applications and libraries |
| `/var` | Variable system data |

---

# 7. Real-World Examples

## Example 1

View all user directories.

```bash
ls /home
```

---

## Example 2

View system logs.

```bash
ls /var/log
```

---

## Example 3

View configuration files.

```bash
ls /etc
```

---

## Example 4

Display CPU information.

```bash
cat /proc/cpuinfo
```

---

## Example 5

View installed user programs.

```bash
ls /usr/bin
```

---

# 8. Common Mistakes

## Confusing `/` and `/root`

```text
/
```

is the root of the filesystem.

```text
/root
```

is the home directory of the root user.

---

## Storing Personal Files in `/etc`

Configuration files belong in:

```text
/etc
```

Personal documents should be stored in:

```text
/home/<username>
```

---

## Using `/tmp` for Permanent Files

Files in:

```text
/tmp
```

may be deleted automatically.

Do not store important data there.

---

## Modifying System Directories Without Permission

Directories such as:

```text
/bin
/etc
/usr
```

should only be modified with proper administrative privileges.

---

# Quick Reference

| Directory | Purpose |
|-----------|---------|
| `/` | Root directory |
| `/bin` | Essential commands |
| `/boot` | Boot files |
| `/dev` | Device files |
| `/etc` | Configuration files |
| `/home` | User home directories |
| `/lib` | Shared libraries |
| `/media` | Removable media |
| `/mnt` | Temporary mounts |
| `/opt` | Optional software |
| `/proc` | Process information |
| `/root` | Root user's home |
| `/run` | Runtime files |
| `/sbin` | System commands |
| `/srv` | Service data |
| `/sys` | Kernel and hardware info |
| `/tmp` | Temporary files |
| `/usr` | Applications and libraries |
| `/var` | Logs, cache, databases |

---

# Practice Exercises

## Exercise 1

Display the contents of the root directory:

```bash
ls /
```

---

## Exercise 2

List all configuration files inside:

```bash
/etc
```

---

## Exercise 3

View the contents of your home directory.

---

## Exercise 4

Display CPU information using:

```bash
cat /proc/cpuinfo
```

---

## Exercise 5

Create a temporary file inside:

```text
/tmp
```

Verify its existence using:

```bash
ls /tmp
```

---

## Exercise 6

Identify the purpose of the following directories:

- `/boot`
- `/usr`
- `/var`
- `/dev`
- `/proc`

---

# Summary

After completing this section, you should be able to:

- Understand the Linux Filesystem Hierarchy Standard (FHS).
- Explain the purpose of the root directory (`/`).
- Identify the function of each top-level directory.
- Distinguish between system directories and user directories.
- Navigate the Linux filesystem with confidence.
- Recognize where Linux stores applications, configuration files, logs, libraries, and hardware information.