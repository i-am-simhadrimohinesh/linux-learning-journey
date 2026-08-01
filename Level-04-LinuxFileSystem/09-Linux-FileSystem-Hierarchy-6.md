# Linux Filesystem Hierarchy (Part 6)

> **Level:** Beginner  
> **Topic:** Linux Filesystem Types  
> **Goal:** Understand the most common Linux filesystem types—**ext4**, **XFS**, and **Btrfs**—their features, advantages, limitations, and real-world use cases.

---

# 1. Introduction

A **filesystem** determines how data is organized, stored, and retrieved from a storage device.

Before using a hard disk, SSD, or USB drive, it must be formatted with a filesystem.

Different filesystems are designed for different purposes.

Some prioritize:

- Performance
- Reliability
- Scalability
- Data integrity
- Advanced features

The three most common modern Linux filesystems are:

- **ext4**
- **XFS**
- **Btrfs**

---

# 2. What is a Filesystem?

A filesystem manages:

- Files
- Directories
- Metadata
- Permissions
- Free space
- Storage allocation

Without a filesystem, the operating system cannot organize data on a storage device.

---

## Example

A storage device before formatting:

```text
SSD
┌─────────────────────────────┐
│ Raw Storage                 │
└─────────────────────────────┘
```

After formatting with **ext4**:

```text
SSD
┌─────────────────────────────┐
│ ext4 Filesystem             │
│ Files                       │
│ Directories                 │
│ Inodes                      │
│ Metadata                    │
└─────────────────────────────┘
```

---

# 3. Viewing Filesystem Types

Display all block devices and their filesystem types.

```bash
lsblk -f
```

Example output:

```text
NAME   FSTYPE LABEL UUID
sda1   ext4         5bc8...
sdb1   xfs          1a92...
sdc1   btrfs DATA   7e45...
```

---

Another method:

```bash
df -T
```

Output:

```text
Filesystem Type
/dev/sda1 ext4
```

---

# 4. ext4 Filesystem

**ext4 (Fourth Extended Filesystem)** is the default filesystem for many Linux distributions.

Examples:

- Ubuntu
- Debian
- Linux Mint
- Rocky Linux
- CentOS (older releases)

It is an improved version of:

- ext2
- ext3

---

## Features

- Journaling
- Large file support
- Large partition support
- Extent-based storage
- Delayed allocation
- Backward compatibility

---

## Advantages

- Stable
- Mature
- Excellent compatibility
- Fast for general workloads
- Easy recovery
- Widely supported

---

## Limitations

- Limited advanced features compared to Btrfs
- No built-in snapshots
- No built-in checksums for user data
- Limited storage pooling capabilities

---

## Typical Use Cases

- Desktop Linux
- Development machines
- Virtual machines
- General-purpose servers

---

## Example

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/sdb1
```

---

# 5. XFS Filesystem

**XFS** is a high-performance journaling filesystem originally developed by Silicon Graphics (SGI).

Today, it is commonly used in enterprise Linux systems.

Default filesystem in:

- Red Hat Enterprise Linux
- Rocky Linux
- AlmaLinux
- CentOS 7+

---

## Features

- Journaling
- Excellent scalability
- High-performance I/O
- Online filesystem expansion
- Efficient handling of very large files

---

## Advantages

- Excellent for large storage systems
- Very fast sequential read/write performance
- Highly scalable
- Reliable for enterprise workloads

---

## Limitations

- Cannot shrink a filesystem after creation
- More complex recovery tools
- Less flexible than Btrfs

---

## Best Use Cases

- Database servers
- File servers
- Backup servers
- Large storage arrays
- Enterprise workloads

---

## Example

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/sdb1
```

---

# 6. Btrfs Filesystem

**Btrfs (B-tree Filesystem)** is a modern Linux filesystem designed with advanced data management features.

Unlike ext4 and XFS, Btrfs includes many features that traditionally required additional software.

---

## Features

- Journaling
- Copy-on-Write (CoW)
- Snapshots
- Subvolumes
- Compression
- Checksums
- RAID support
- Online resizing

---

## Copy-on-Write (CoW)

Instead of overwriting existing data, Btrfs writes changes to new blocks and then updates metadata.

Benefits:

- Better reliability
- Efficient snapshots
- Reduced risk of corruption

---

## Snapshots

Snapshots capture the state of a filesystem at a specific point in time.

Example:

```text
Today
│
├── Snapshot 1
├── Snapshot 2
└── Snapshot 3
```

If something goes wrong, the filesystem can often be restored to an earlier snapshot.

---

## Checksums

Btrfs stores checksums for data and metadata.

This helps detect silent data corruption caused by:

- Disk errors
- Memory errors
- Hardware faults

---

## Compression

Btrfs can compress files automatically.

Benefits:

- Save storage space
- Reduce disk I/O
- Improve performance for some workloads

---

## Advantages

- Built-in snapshots
- Data integrity verification
- Compression support
- Flexible storage management
- Built-in RAID capabilities
- Advanced recovery options

---

## Limitations

- More complex than ext4
- Slightly higher CPU usage for some operations
- Not always the best choice for every workload

---

## Typical Use Cases

- Developer workstations
- Backup systems
- Snapshot-based recovery
- NAS (Network Attached Storage)
- Advanced Linux installations

---

## Example

Create a Btrfs filesystem:

```bash
sudo mkfs.btrfs /dev/sdb1
```

---

# 7. Comparison

| Feature | ext4 | XFS | Btrfs |
|----------|------|-----|--------|
| Journaling | ✅ | ✅ | ✅ |
| Snapshots | ❌ | ❌ | ✅ |
| Copy-on-Write | ❌ | ❌ | ✅ |
| Compression | ❌ | ❌ | ✅ |
| Checksums | Limited | Limited | ✅ |
| RAID Support | External | External | Built-in |
| Online Expansion | ✅ | ✅ | ✅ |
| Online Shrinking | Limited | ❌ | ✅ |
| Complexity | Low | Medium | High |

---

# 8. Which Filesystem Should You Choose?

### Choose **ext4** if:

- You want stability.
- You need maximum compatibility.
- You are using Linux on a desktop or laptop.
- You prefer a simple and reliable filesystem.

---

### Choose **XFS** if:

- You manage very large files.
- You run enterprise servers.
- You need excellent sequential I/O performance.
- You work with databases or file servers.

---

### Choose **Btrfs** if:

- You need snapshots.
- You want built-in data integrity features.
- You manage multiple storage devices.
- You require advanced filesystem capabilities.

---

# 9. Viewing Filesystem Information

Display filesystem types:

```bash
df -T
```

---

Display block devices:

```bash
lsblk -f
```

---

Display UUIDs:

```bash
blkid
```

---

# 10. Real-World Examples

## Example 1

Determine the filesystem type of your root partition.

```bash
df -T /
```

---

## Example 2

Display all block devices.

```bash
lsblk -f
```

---

## Example 3

Identify UUIDs and labels.

```bash
blkid
```

---

## Example 4

Create an ext4 filesystem on a new partition.

```bash
sudo mkfs.ext4 /dev/sdb1
```

*(Only perform this on a test partition. Formatting erases existing data.)*

---

## Example 5

Create an XFS filesystem.

```bash
sudo mkfs.xfs /dev/sdb1
```

---

## Example 6

Create a Btrfs filesystem.

```bash
sudo mkfs.btrfs /dev/sdb1
```

---

# 11. Common Mistakes

## Formatting the Wrong Device

Running:

```bash
sudo mkfs.ext4 /dev/sda
```

on the wrong disk will erase its contents.

Always verify the target device using:

```bash
lsblk
```

before formatting.

---

## Assuming All Filesystems Support the Same Features

For example:

- ext4 does **not** support built-in snapshots.
- XFS cannot be shrunk after creation.
- Btrfs provides advanced features such as snapshots and compression.

Choose the filesystem based on your requirements.

---

## Ignoring Backup Before Formatting

Formatting permanently removes existing data.

Always back up important files before creating a new filesystem.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `lsblk -f` | Display block devices and filesystem types |
| `df -T` | Display mounted filesystem types |
| `blkid` | Display UUIDs and filesystem information |
| `mkfs.ext4` | Create an ext4 filesystem |
| `mkfs.xfs` | Create an XFS filesystem |
| `mkfs.btrfs` | Create a Btrfs filesystem |

---

# Practice Exercises

## Exercise 1

Display the filesystem type of your root partition.

```bash
df -T /
```

---

## Exercise 2

Use:

```bash
lsblk -f
```

Identify:

- Filesystem type
- UUID
- Label

for each storage device.

---

## Exercise 3

Research which Linux distribution you are using and identify its default filesystem.

---

## Exercise 4

Create a comparison table listing three advantages and two limitations of:

- ext4
- XFS
- Btrfs

---

## Exercise 5

Explain which filesystem you would choose for the following scenarios:

- Personal laptop
- Database server
- Backup server
- Development workstation

Provide a brief justification for each choice.

---

# Summary

After completing this section, you should be able to:

- Explain the purpose of a filesystem.
- Identify the characteristics of ext4, XFS, and Btrfs.
- Compare their features, advantages, and limitations.
- Determine which filesystem is appropriate for different workloads.
- Use commands such as `lsblk`, `df`, and `blkid` to inspect filesystem information.
- Understand basic filesystem creation commands and the importance of verifying devices before formatting.