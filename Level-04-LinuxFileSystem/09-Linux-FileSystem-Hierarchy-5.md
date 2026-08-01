# Linux Filesystem Hierarchy (Part 5)

> **Level:** Beginner  
> **Topic:** Filesystem Journaling  
> **Goal:** Understand what journaling is, how it works, the different journaling modes, and why modern Linux filesystems use journaling to improve reliability and crash recovery.

---

# 1. Introduction

Imagine you are copying a large file when suddenly the system loses power.

Without protection, the filesystem could become corrupted because only part of the data was written.

To reduce this risk, modern Linux filesystems use a feature called **journaling**.

Journaling keeps track of filesystem changes before they are actually written to disk, making recovery after a crash much faster and more reliable.

Popular journaling filesystems include:

- ext3
- ext4
- XFS
- Btrfs

---

# 2. What is Journaling?

**Journaling** is a technique where filesystem changes are first recorded in a special log called the **journal**.

Only after the changes are safely recorded does Linux update the actual filesystem.

Think of the journal as a **transaction log**.

---

## Without Journaling

```text
Application
      │
      ▼
Write directly to Disk
      │
      ▼
Power Failure
      │
      ▼
Filesystem Corruption
```

---

## With Journaling

```text
Application
      │
      ▼
Write to Journal
      │
      ▼
Journal Confirmed
      │
      ▼
Write to Filesystem
```

If the system crashes, Linux checks the journal and completes or rolls back unfinished operations.

---

# 3. Why is Journaling Important?

Journaling helps to:

- Reduce filesystem corruption
- Recover quickly after crashes
- Prevent incomplete filesystem updates
- Reduce boot-time filesystem checks
- Improve reliability

---

## Real-World Example

Suppose you are installing software:

```bash
sudo apt install nginx
```

The installation creates:

- Directories
- Configuration files
- Log files
- Package database entries

If power fails midway:

Without journaling:

- Filesystem may become inconsistent.

With journaling:

- Linux replays the journal and restores a consistent state.

---

# 4. How Journaling Works

Suppose you create a file.

```bash
touch report.txt
```

Internally, Linux performs several operations.

Step 1

Record the operation in the journal.

```text
Journal:
Create report.txt
Allocate inode
Allocate blocks
```

Step 2

Write the actual filesystem structures.

```text
Inode Table
Directory Entry
Data Blocks
```

Step 3

Mark the journal entry as completed.

```text
Transaction Complete
```

If the system crashes before Step 3, Linux knows which operations were unfinished.

---

# 5. Crash Recovery

When Linux boots after an unexpected shutdown:

1. Read the journal.
2. Identify incomplete transactions.
3. Replay or discard them.
4. Restore filesystem consistency.

This process usually takes only a few seconds.

---

## Example

```text
Power Failure
      │
      ▼
Filesystem Mount
      │
      ▼
Journal Replay
      │
      ▼
Filesystem Ready
```

---

# 6. Metadata vs File Data

A filesystem stores two kinds of information.

### Metadata

Information **about** a file.

Examples:

- File name
- Permissions
- Owner
- Inode
- Directory entries

---

### File Data

The actual contents.

Example:

```text
Linux Filesystem Notes
```

---

# 7. Metadata Journaling

Most Linux filesystems journal only **metadata**.

This provides a good balance between performance and reliability.

Example:

Creating:

```text
notes.txt
```

Journal records:

- New inode
- Directory entry
- Permissions

Actual file contents are written directly to disk.

---

## Advantages

- Faster
- Lower disk usage
- Good performance
- Reliable metadata recovery

---

# 8. Full Data Journaling

Some filesystems can journal:

- Metadata
- File contents

Everything is first written to the journal.

---

## Advantages

- Maximum protection
- Very reliable

---

## Disadvantages

- Slower
- More disk writes
- Increased storage overhead

---

# 9. Ordered Journaling

This is the default mode for **ext4**.

Order of operations:

1. Write file data.
2. Write metadata.
3. Commit journal.

This ensures metadata never points to incomplete file data.

---

## Why Ordered Journaling?

It offers:

- Good performance
- Better consistency
- Lower corruption risk

---

# 10. Journaling Modes (ext4)

| Mode | Metadata | File Data | Performance | Reliability |
|------|----------|-----------|-------------|-------------|
| Journal | ✅ | ✅ | Slowest | Highest |
| Ordered | ✅ | Partial | Good | High |
| Writeback | ✅ | ❌ | Fastest | Lower |

---

## Journal Mode

Everything is journaled.

Best for:

- Financial systems
- Critical databases
- High-reliability environments

---

## Ordered Mode

Only metadata is journaled, but file data is written before metadata.

Default for ext4.

Best for:

- Desktop systems
- Servers
- General-purpose Linux installations

---

## Writeback Mode

Only metadata is journaled.

File data may be written later.

Fastest mode but provides less protection.

---

# 11. Journaling vs Non-Journaling Filesystems

| Feature | Journaling | Non-Journaling |
|----------|------------|----------------|
| Crash recovery | Fast | Slow |
| Filesystem consistency | High | Lower |
| Boot-time checks | Short | Long |
| Reliability | High | Moderate |

---

# 12. Filesystem Check (fsck)

Without journaling:

```bash
fsck
```

may scan the **entire filesystem**, which can take a long time on large disks.

With journaling:

Only unfinished transactions need to be processed.

Recovery is much faster.

---

# 13. Viewing Filesystem Information

Display mounted filesystems:

```bash
mount
```

or

```bash
findmnt
```

Display filesystem type:

```bash
df -T
```

Example:

```text
Filesystem Type
/dev/sda1 ext4
```

---

# 14. Advantages of Journaling

- Faster crash recovery
- Reduced corruption
- Improved reliability
- Better filesystem consistency
- Shorter boot times after crashes
- Less manual intervention

---

# 15. Limitations of Journaling

Journaling is not a replacement for backups.

It cannot protect against:

- Accidental file deletion
- Malware
- Disk hardware failure
- SSD/HDD damage
- User mistakes

Always maintain regular backups.

---

# 16. Real-World Examples

## Example 1

Determine your filesystem type.

```bash
df -T
```

---

## Example 2

View mounted filesystems.

```bash
findmnt
```

---

## Example 3

Identify whether your root partition uses ext4.

```bash
lsblk -f
```

---

## Example 4

Check filesystem information.

```bash
sudo tune2fs -l /dev/sda1
```

---

# 17. Common Mistakes

## Assuming Journaling Protects Against Data Loss

Journaling improves filesystem consistency.

It does **not** replace backups.

---

## Confusing Metadata with File Contents

Metadata includes:

- Owner
- Permissions
- Inode
- Directory entries

It does **not** include the actual document contents.

---

## Assuming Every Filesystem Uses Journaling

Older filesystems such as **ext2** do not support journaling.

---

## Ignoring Filesystem Health

Even journaling filesystems should be monitored for:

- Disk errors
- SMART warnings
- Filesystem corruption

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| Journal | Log of pending filesystem changes |
| Journaling | Recording changes before writing them |
| Metadata | Information about a file |
| File Data | Actual file contents |
| Ordered Mode | Default ext4 journaling mode |
| Journal Mode | Journals metadata and file data |
| Writeback Mode | Journals metadata only with relaxed ordering |
| Crash Recovery | Replay journal after unexpected shutdown |
| `fsck` | Filesystem consistency checker |

---

# Practice Exercises

## Exercise 1

Determine your filesystem type.

```bash
df -T
```

---

## Exercise 2

List mounted filesystems.

```bash
findmnt
```

---

## Exercise 3

Use:

```bash
lsblk -f
```

Identify:

- Filesystem type
- UUID
- Label

---

## Exercise 4

Research whether your filesystem supports journaling.

(Hint: ext4, XFS, and Btrfs do.)

---

## Exercise 5

Explain the difference between:

- Metadata
- File Data

using examples from your own files.

---

# Summary

After completing this section, you should be able to:

- Explain what filesystem journaling is and why it is important.
- Describe how journaling improves crash recovery.
- Distinguish between metadata and file data.
- Compare the journaling modes used by ext4.
- Understand the advantages and limitations of journaling.
- Recognize that journaling improves reliability but does not replace regular backups.