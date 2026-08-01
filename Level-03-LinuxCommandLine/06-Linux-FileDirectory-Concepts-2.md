# Linux File & Directory Concepts (Part 2)

> **Level:** Beginner  
> **Topic:** File & Directory Concepts (Part 2)  
> **Goal:** Understand how Linux uses hard links and symbolic links, their differences, and when to use each type.

---

# 1. Introduction

Linux allows multiple names to refer to the same file using **links**.

A link is similar to a shortcut, but Linux provides two different types of links:

- Hard Links
- Symbolic (Soft) Links

Although they may appear similar, they work very differently internally.

Understanding links is important for Linux administration, backups, scripting, and system maintenance.

---

# 2. What is a Link?

A **link** is another way to access a file.

Instead of copying the file, Linux creates another reference to it.

Suppose you have:

```text
report.txt
```

Instead of creating another copy:

```text
report_copy.txt
```

you can create a link that points to the original file.

This saves disk space and keeps both names synchronized.

---

# 3. Hard Links

A **Hard Link** is another filename that points to the **same data on the disk** as the original file.

Both filenames are equally important.

Linux does **not** distinguish between the original file and the hard link.

---

## Example

Original file:

```text
notes.txt
```

Hard link:

```text
notes_backup.txt
```

Diagram:

```text
notes.txt
        \
         \
          ---> File Data
         /
notes_backup.txt
```

Both filenames point to the same file data.

---

## Creating a Hard Link

Syntax:

```bash
ln source_file hard_link_name
```

Example:

```bash
touch notes.txt
ln notes.txt notes_backup.txt
```

Now both filenames refer to the same file.

---

## Verify

```bash
ls -li
```

Example output:

```text
123456 notes.txt
123456 notes_backup.txt
```

Notice both files have the same **inode number**.

This confirms they point to the same file.

---

## Editing a Hard Link

Suppose:

```bash
echo "Linux" > notes.txt
```

View using:

```bash
cat notes_backup.txt
```

Output:

```text
Linux
```

Both filenames display the same content because they share the same data.

---

## Deleting the Original File

Remove:

```bash
rm notes.txt
```

The hard link still exists:

```bash
cat notes_backup.txt
```

Output:

```text
Linux
```

The data remains available because another hard link still references it.

---

## Advantages

- Saves disk space.
- Multiple filenames for the same file.
- Data remains available even if one filename is deleted.
- Fast because no file is copied.

---

## Limitations

Hard links:

- Cannot link directories (normally).
- Cannot span different filesystems.
- Share the same inode.

---

# 4. Symbolic Links

A **Symbolic Link** (also called a **Soft Link**) is a special file that stores the path to another file.

Instead of pointing directly to file data, it points to the filename.

It works similarly to a shortcut in Windows.

---

## Example

Original:

```text
notes.txt
```

Symbolic link:

```text
shortcut.txt
```

Diagram:

```text
shortcut.txt
      |
      |
      V
notes.txt
      |
      V
File Data
```

---

## Creating a Symbolic Link

Syntax:

```bash
ln -s source_file symbolic_link
```

Example:

```bash
ln -s notes.txt shortcut.txt
```

---

## Verify

```bash
ls -l
```

Example output:

```text
lrwxrwxrwx shortcut.txt -> notes.txt
-rw-r--r-- notes.txt
```

The arrow (`->`) shows the symbolic link's target.

The first character `l` indicates a symbolic link.

---

## Reading Through a Symbolic Link

Original file:

```bash
echo "Linux Administration" > notes.txt
```

Read using:

```bash
cat shortcut.txt
```

Output:

```text
Linux Administration
```

The symbolic link redirects to the original file.

---

## What Happens if the Original File is Deleted?

Delete:

```bash
rm notes.txt
```

Now try:

```bash
cat shortcut.txt
```

Output:

```text
cat: shortcut.txt: No such file or directory
```

The symbolic link is now **broken** because its target no longer exists.

---

## Advantages

- Can link directories.
- Can span different filesystems.
- Behaves like a shortcut.
- Easy to identify.

---

## Limitations

- Breaks if the original file is deleted or moved.
- Slightly slower because Linux must follow the path.

---

# 5. Hard Link vs Symbolic Link

| Feature | Hard Link | Symbolic Link |
|----------|-----------|---------------|
| Points to | File data (inode) | File path |
| Uses same inode | ✅ Yes | ❌ No |
| Can span filesystems | ❌ No | ✅ Yes |
| Can link directories | ❌ Normally No | ✅ Yes |
| Breaks if original is deleted | ❌ No | ✅ Yes |
| Looks like a shortcut | ❌ No | ✅ Yes |

---

## Visual Comparison

### Hard Link

```text
notes.txt
        \
         \
          ---> File Data
         /
backup.txt
```

Both names point directly to the same data.

---

### Symbolic Link

```text
shortcut.txt
       |
       V
notes.txt
       |
       V
File Data
```

The symbolic link points to the filename, not directly to the data.

---

# 6. When Should You Use Each?

## Use a Hard Link When

- You want multiple names for the same file.
- You want the data to remain accessible even if one filename is deleted.
- Both files are on the same filesystem.

---

## Use a Symbolic Link When

- Linking directories.
- Creating shortcuts.
- Linking files across different filesystems.
- Organizing project folders.

---

# 7. Real-World Examples

## Example 1

Many applications use symbolic links:

```text
python -> python3
```

Running:

```bash
python
```

actually executes:

```text
python3
```

---

## Example 2

Web servers often use symbolic links:

```text
/var/www/current
```

which points to:

```text
/var/www/releases/v2
```

Changing the link switches the active website without moving files.

---

## Example 3

Backups sometimes use hard links to avoid storing duplicate data.

If two backups contain the same file, a hard link can reference the existing data instead of creating another copy.

---

# 8. Common Mistakes

## Confusing Links with Copies

A link is **not** a copy.

Changes made through one link are visible through the other.

---

## Deleting the Original Symbolic Link Target

Removing the original file leaves the symbolic link broken.

---

## Creating Hard Links Across Filesystems

This is not allowed.

Example:

```bash
ln /home/file /mnt/backup/file
```

May produce:

```text
Invalid cross-device link
```

---

## Forgetting the `-s` Option

Incorrect:

```bash
ln notes.txt shortcut.txt
```

Creates a hard link.

Correct:

```bash
ln -s notes.txt shortcut.txt
```

Creates a symbolic link.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `ln file link` | Create a hard link |
| `ln -s file link` | Create a symbolic link |
| `ls -li` | Display inode numbers |
| `ls -l` | Show symbolic link target |

---

# Practice Exercises

## Exercise 1

Create a file:

```text
notes.txt
```

Create a hard link named:

```text
backup.txt
```

Verify both files have the same inode number.

---

## Exercise 2

Create a symbolic link named:

```text
shortcut.txt
```

Point it to:

```text
notes.txt
```

Display it using:

```bash
ls -l
```

---

## Exercise 3

Delete the original file.

Observe what happens to:

- The hard link
- The symbolic link

---

## Exercise 4

Use `ls -li` to compare inode numbers for:

- Original file
- Hard link
- Symbolic link

---

## Exercise 5

State whether each statement is **True** or **False**:

- Hard links use the same inode.
- Symbolic links can link directories.
- Hard links can cross filesystems.
- Deleting the original file breaks a symbolic link.

---

# Summary

After completing this section, you should be able to:

- Explain what a Linux link is.
- Create and use hard links.
- Create and use symbolic links.
- Distinguish between hard links and symbolic links.
- Identify when to use each type of link.
- Understand how links are used in real-world Linux systems.