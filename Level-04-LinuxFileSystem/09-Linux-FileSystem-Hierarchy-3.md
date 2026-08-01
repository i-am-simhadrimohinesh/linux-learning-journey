# Linux Filesystem Hierarchy (Part 3)

> **Level:** Beginner  
> **Topic:** Linux Filesystem Concepts  
> **Goal:** Understand the fundamental concepts of the Linux filesystem, including the root filesystem, file types, hidden files, mount points, UUIDs, and filesystem labels.

---

# 1. Introduction

The Linux filesystem is much more than a collection of files and directories.

It is a structured system that organizes data, storage devices, and operating system resources.

To effectively manage Linux systems, you should understand several important filesystem concepts, including:

- Root Filesystem
- File Types
- Hidden Files
- Mount Points
- UUID (Universally Unique Identifier)
- Filesystem Labels

These concepts are used daily by Linux users, administrators, and developers.

---

# 2. Root Filesystem

The **Root Filesystem** is the primary filesystem mounted at:

```text
/
```

Every other directory and file in Linux is accessible through this filesystem.

Example:

```text
/
├── home
├── etc
├── usr
├── var
└── boot
```

Unlike Windows, Linux does not organize files using drive letters such as `C:` or `D:`. Instead, all storage devices are attached somewhere within the root filesystem.

---

## Why is the Root Filesystem Important?

It contains:

- Essential system files
- Boot files
- Configuration files
- Applications
- User directories

Without the root filesystem, Linux cannot boot or function correctly.

---

## Example

Display the root directory:

```bash
ls /
```

---

# 3. File Types

Everything in Linux is treated as a file.

However, Linux supports different file types, each represented by a different character in the output of `ls -l`.

Example:

```bash
ls -l
```

Output:

```text
-rw-r--r-- notes.txt
drwxr-xr-x Documents
lrwxrwxrwx shortcut -> notes.txt
```

The first character indicates the file type.

---

## Common File Types

| Symbol | File Type | Description |
|---------|-----------|-------------|
| `-` | Regular File | Documents, scripts, images |
| `d` | Directory | Contains files and folders |
| `l` | Symbolic Link | Shortcut to another file |
| `c` | Character Device | Keyboard, terminal |
| `b` | Block Device | Hard disks, SSDs |
| `p` | Named Pipe | Inter-process communication |
| `s` | Socket | Communication between processes |

---

## Examples

Regular file:

```text
-rw-r--r--
```

Directory:

```text
drwxr-xr-x
```

Symbolic link:

```text
lrwxrwxrwx
```

---

# 4. Hidden Files

In Linux, files beginning with a dot (`.`) are considered hidden.

Example:

```text
.bashrc
.profile
.gitconfig
```

These files are usually configuration files.

---

## View Hidden Files

Use:

```bash
ls -a
```

Example output:

```text
.
..
.bashrc
.profile
Documents
Downloads
```

---

## Why Hide Files?

Hidden files help:

- Keep configuration separate from user documents.
- Prevent accidental modification.
- Reduce clutter in directory listings.

---

# 5. Mount Points

Linux accesses storage devices through **mount points**.

A mount point is a directory where another filesystem is attached.

For example:

```text
/
```

may contain:

```text
/home
/media
/mnt
```

When a USB drive is inserted, it may be mounted at:

```text
/media/student/USB
```

The files on the USB drive become accessible through that directory.

---

## Example

Display mounted filesystems:

```bash
mount
```

or

```bash
findmnt
```

Example output:

```text
/dev/sda1 on /
/dev/sdb1 on /media/student/USB
```

---

## Manual Mount Example

```bash
sudo mount /dev/sdb1 /mnt
```

Now access the device using:

```text
/mnt
```

Unmount it:

```bash
sudo umount /mnt
```

---

# 6. UUID (Universally Unique Identifier)

Each filesystem has a unique identifier called a **UUID**.

Unlike device names (such as `/dev/sda1`), UUIDs remain consistent even if device names change.

---

## View UUIDs

Use:

```bash
lsblk -f
```

Example:

```text
NAME   FSTYPE LABEL UUID
sda1   ext4         6e12a9b0-...
sdb1   ext4 USB     d31fc450-...
```

---

## Alternative Command

```bash
blkid
```

Example:

```text
/dev/sda1:
UUID="6e12a9b0..."
TYPE="ext4"
```

---

## Why Use UUID?

Device names can change after:

- Adding a new hard drive
- Changing SATA ports
- Using USB devices

UUIDs provide a reliable way to identify filesystems.

---

## Real-World Example

The `/etc/fstab` file often uses UUIDs instead of device names.

Example:

```text
UUID=6e12a9b0...
/home
ext4
defaults
0 2
```

---

# 7. Filesystem Labels

A filesystem label is a human-readable name assigned to a filesystem.

Example labels:

```text
DATA
BACKUP
HOME
USB_DRIVE
```

Unlike UUIDs, labels are easier to remember.

---

## View Labels

```bash
lsblk -f
```

Example:

```text
LABEL
DATA
HOME
BACKUP
```

---

## Why Use Labels?

Instead of:

```text
UUID=6e12a9b0...
```

you can refer to:

```text
LABEL=DATA
```

Labels simplify mounting and identification.

---

# 8. UUID vs Filesystem Label

| Feature | UUID | Label |
|----------|------|-------|
| Unique | ✅ Yes | ❌ Not guaranteed |
| Human-readable | ❌ No | ✅ Yes |
| Automatically generated | ✅ Yes | ❌ No |
| Recommended for `/etc/fstab` | ✅ Yes | Sometimes |

---

# 9. Real-World Examples

## Example 1

Display hidden files.

```bash
ls -a
```

---

## Example 2

Display mounted filesystems.

```bash
findmnt
```

---

## Example 3

Display UUIDs.

```bash
lsblk -f
```

---

## Example 4

Display detailed block device information.

```bash
blkid
```

---

## Example 5

Identify file types.

```bash
ls -l
```

Observe the first character of each entry.

---

# 10. Common Mistakes

## Confusing Hidden Files with Protected Files

Hidden files begin with a dot (`.`), but they are not automatically protected.

Permissions determine whether a file can be modified.

---

## Assuming Device Names Never Change

```text
/dev/sda1
```

may become:

```text
/dev/sdb1
```

after hardware changes.

Use UUIDs whenever possible.

---

## Forgetting to Unmount Devices

Removing a USB drive without unmounting it may result in data loss.

Always run:

```bash
sudo umount /media/student/USB
```

before disconnecting the device.

---

## Confusing Mount Points with Directories

A mount point is simply a directory where another filesystem becomes accessible.

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| Root Filesystem | Main filesystem mounted at `/` |
| Regular File | Standard data file |
| Directory | Container for files |
| Symbolic Link | Reference to another file |
| Hidden File | Filename beginning with `.` |
| Mount Point | Directory where a filesystem is attached |
| UUID | Unique filesystem identifier |
| Filesystem Label | Human-readable filesystem name |

---

# Practice Exercises

## Exercise 1

Display all hidden files in your home directory.

```bash
ls -a ~
```

---

## Exercise 2

List mounted filesystems using:

```bash
findmnt
```

---

## Exercise 3

Display filesystem UUIDs.

```bash
lsblk -f
```

---

## Exercise 4

Use:

```bash
blkid
```

to identify the UUID and filesystem type of your root partition.

---

## Exercise 5

Run:

```bash
ls -l
```

Identify at least:

- One regular file
- One directory
- One symbolic link (if present)

---

## Exercise 6

Open:

```text
/etc/fstab
```

and identify whether UUIDs or filesystem labels are used for mounting partitions.

---

# Summary

After completing this section, you should be able to:

- Explain the purpose of the root filesystem.
- Identify different Linux file types.
- Understand hidden files and their role.
- Describe how mount points connect storage devices to the filesystem.
- Explain the purpose of UUIDs and why they are preferred over device names.
- Understand filesystem labels and their use in identifying storage devices.
- Navigate and manage Linux filesystems with greater confidence.