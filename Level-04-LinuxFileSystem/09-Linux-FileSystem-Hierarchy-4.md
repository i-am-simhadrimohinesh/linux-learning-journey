# Linux Filesystem Hierarchy (Part 4)

> **Level:** Beginner  
> **Topic:** Inodes and Superblock  
> **Goal:** Understand how Linux filesystems store metadata using inodes and superblocks, and learn how files are organized internally.

---

# 1. Introduction

When you create a file in Linux, the operating system stores much more than just the file's contents.

Linux stores information such as:

- File name
- File size
- Owner
- Permissions
- Timestamps
- File location on disk

This information is managed using two important filesystem structures:

- **Inodes**
- **Superblock**

Understanding these concepts helps explain how Linux filesystems work internally.

---

# 2. What is an Inode?

An **inode** (Index Node) is a data structure used by Linux filesystems to store information **about a file**.

Every file and directory has its own inode.

**Important:**

An inode **does not store the filename**.

Instead, it stores metadata about the file.

---

## Information Stored in an Inode

Each inode stores information such as:

- File type
- File size
- Owner (UID)
- Group (GID)
- File permissions
- Number of hard links
- Access time (atime)
- Modification time (mtime)
- Change time (ctime)
- Location of data blocks on disk

---

## Information NOT Stored in an Inode

An inode does **not** store:

- File name
- Directory path

These are stored in the directory entry.

---

# 3. How Linux Stores a File

Suppose we create a file:

```bash
touch notes.txt
```

Internally, Linux stores it like this:

```text
Directory Entry
-------------------------
notes.txt ─────────────┐
                       │
                       ▼
                  Inode 14562
                 ----------------
                 Size
                 Owner
                 Permissions
                 Timestamps
                 Block Addresses
                       │
                       ▼
                 Data Blocks
                 ----------------
                 Linux Notes...
```

The filename points to an inode, and the inode points to the actual data blocks.

---

# 4. Viewing Inode Numbers

Use the `ls` command with the `-i` option.

```bash
ls -i
```

Example output:

```text
14562 notes.txt
14563 report.pdf
14564 script.sh
```

The first column is the inode number.

---

## Display Inode with Long Listing

```bash
ls -li
```

Example:

```text
14562 -rw-r--r-- 1 student student 512 Jul 30 notes.txt
```

---

# 5. Viewing Detailed Inode Information

Use:

```bash
stat notes.txt
```

Example output:

```text
File: notes.txt
Size: 512
Inode: 14562
Links: 1
Access: (0644/-rw-r--r--)
```

Notice the inode number displayed by `stat`.

---

# 6. Relationship Between Files and Inodes

Every regular file has:

- One filename
- One inode

Example:

```text
notes.txt
```

↓

```text
Inode 14562
```

↓

```text
Actual data blocks
```

---

# 7. Hard Links

A **hard link** is another filename pointing to the **same inode**.

Example:

```bash
ln notes.txt copy.txt
```

Now:

```bash
ls -li
```

Output:

```text
14562 notes.txt
14562 copy.txt
```

Both filenames share the same inode.

---

## How Hard Links Work

```text
notes.txt ───┐
             │
copy.txt ────┤
             ▼
        Inode 14562
             │
             ▼
        File Data
```

Deleting one filename does **not** remove the data as long as another hard link exists.

---

# 8. Link Count

Every inode keeps track of the number of hard links.

Example:

```bash
stat notes.txt
```

Output:

```text
Links: 2
```

This means two directory entries point to the same inode.

---

# 9. Symbolic Links vs Hard Links

Hard Link:

```text
copy.txt
        │
        ▼
   Same Inode
```

Symbolic Link:

```text
shortcut.txt
        │
        ▼
notes.txt
        │
        ▼
Inode
```

A symbolic link points to the filename, not directly to the inode.

---

# 10. What is a Superblock?

A **Superblock** is a special data structure that stores information about the entire filesystem.

If the inode describes an individual file, the superblock describes the filesystem itself.

Every filesystem has its own superblock.

---

# 11. Information Stored in a Superblock

The superblock stores information such as:

- Filesystem type
- Filesystem size
- Block size
- Total blocks
- Free blocks
- Total inodes
- Free inodes
- Filesystem state
- Mount information

---

## Simplified Representation

```text
Filesystem
│
├── Superblock
│
├── Inode Table
│
├── Data Blocks
│
└── Free Space
```

---

# 12. Viewing Filesystem Information

Use:

```bash
df -T
```

Example:

```text
Filesystem Type Size Used Avail
/dev/sda1 ext4 40G 8G 30G
```

To view detailed filesystem information (for ext filesystems):

```bash
sudo dumpe2fs /dev/sda1
```

or

```bash
sudo tune2fs -l /dev/sda1
```

Example output:

```text
Filesystem volume name:
Filesystem UUID:
Filesystem state:
Block count:
Free blocks:
Inode count:
```

---

# 13. Filesystem State

The superblock tracks whether the filesystem is:

- Clean
- Mounted
- Unmounted
- Needs checking

This information is used by tools such as:

```bash
fsck
```

to determine whether the filesystem should be checked after an unexpected shutdown.

---

# 14. Why are Inodes Important?

Without inodes, Linux would not know:

- Who owns a file
- Where the file is stored
- Which permissions apply
- How many hard links exist
- When the file was last modified

---

# 15. Why is the Superblock Important?

Without the superblock, Linux would not know:

- Filesystem size
- Available space
- Filesystem type
- Number of inodes
- Filesystem health

A damaged superblock can prevent a filesystem from mounting.

---

# 16. Real-World Examples

## Example 1

Display inode numbers.

```bash
ls -i
```

---

## Example 2

Display inode information.

```bash
stat notes.txt
```

---

## Example 3

Create a hard link.

```bash
ln notes.txt backup.txt
```

Verify:

```bash
ls -li
```

---

## Example 4

Display filesystem information.

```bash
df -T
```

---

## Example 5

View ext4 superblock information.

```bash
sudo tune2fs -l /dev/sda1
```

---

# 17. Common Mistakes

## Confusing Filename with Inode

The filename is stored in the directory entry.

The inode stores the file metadata.

---

## Assuming Hard Links Copy Data

Hard links do **not** create duplicate data.

They create another directory entry pointing to the same inode.

---

## Assuming Every File Has a Unique Filename

Different filenames can share the same inode through hard links.

---

## Ignoring Inode Usage

A filesystem can run out of inodes even when disk space is still available.

Check inode usage:

```bash
df -i
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `ls -i` | Display inode numbers |
| `ls -li` | Long listing with inode numbers |
| `stat file` | Display inode metadata |
| `ln source target` | Create a hard link |
| `df -i` | Display inode usage |
| `df -T` | Display filesystem type |
| `tune2fs -l` | Display ext filesystem metadata |
| `dumpe2fs` | Display superblock information |

---

# Practice Exercises

## Exercise 1

Create three files and display their inode numbers.

```bash
touch file1 file2 file3

ls -i
```

---

## Exercise 2

Create a hard link for `file1`.

```bash
ln file1 backup1

ls -li
```

Observe the inode numbers.

---

## Exercise 3

Use:

```bash
stat file1
```

Identify:

- Inode number
- Link count
- Permissions
- Owner

---

## Exercise 4

Display inode usage for your filesystem.

```bash
df -i
```

---

## Exercise 5

If using an ext4 filesystem, display its superblock information.

```bash
sudo tune2fs -l /dev/sda1
```

---

# Summary

After completing this section, you should be able to:

- Explain what an inode is and what information it stores.
- Understand how Linux associates filenames with inodes.
- Display inode numbers using `ls -i` and `stat`.
- Explain the relationship between hard links and inodes.
- Understand the purpose of the superblock and the metadata it stores.
- Describe how the superblock helps maintain filesystem integrity and state.