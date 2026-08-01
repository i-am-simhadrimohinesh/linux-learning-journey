# Linux File & Directory Management Commands (Part 3)

> **Level:** Beginner  
> **Topic:** File & Directory Management Commands (Part 3)  
> **Goal:** Learn how to create and manage hard links and symbolic links using the `ln` command.

---

# 1. Introduction

Linux allows multiple filenames to refer to the same file using **links**.

Instead of creating duplicate copies of a file, Linux can create another reference to it.

The `ln` command is used to create:

- Hard Links
- Symbolic (Soft) Links

Understanding this command is important for Linux administration, backups, software installation, and system management.

---

# 2. ln Command

The **`ln`** command creates links between files.

There are two types of links:

- Hard Link
- Symbolic Link

---

# 3. Creating a Hard Link

A hard link creates another filename that points to the **same file data (inode)**.

Both filenames are equally valid.

---

## Syntax

```bash
ln source_file hard_link_name
```

---

## Example

Create a file:

```bash
touch notes.txt
```

Create a hard link:

```bash
ln notes.txt backup.txt
```

Verify:

```bash
ls
```

Output:

```text
backup.txt
notes.txt
```

---

## Verify Using Inodes

Use:

```bash
ls -li
```

Example:

```text
345621 notes.txt
345621 backup.txt
```

Notice that both files have the same inode number.

This means they point to the same file data.

---

## Editing Through Either File

Write data:

```bash
echo "Linux" > notes.txt
```

Read using:

```bash
cat backup.txt
```

Output:

```text
Linux
```

Any changes made using one filename are visible through the other.

---

## Delete the Original File

Delete:

```bash
rm notes.txt
```

Read:

```bash
cat backup.txt
```

Output:

```text
Linux
```

The data is still available because another hard link exists.

---

# 4. Creating a Symbolic Link

A symbolic link stores the **path** to another file.

It behaves like a shortcut.

---

## Syntax

```bash
ln -s source_file symbolic_link
```

---

## Example

Create:

```bash
touch notes.txt
```

Create a symbolic link:

```bash
ln -s notes.txt shortcut.txt
```

---

## Verify

```bash
ls -l
```

Output:

```text
lrwxrwxrwx shortcut.txt -> notes.txt
-rw-r--r-- notes.txt
```

The arrow (`->`) shows the target.

The first character `l` indicates a symbolic link.

---

## Reading Through the Link

```bash
echo "Linux Administration" > notes.txt
```

Now read:

```bash
cat shortcut.txt
```

Output:

```text
Linux Administration
```

---

## Broken Symbolic Link

Delete the original file:

```bash
rm notes.txt
```

Now:

```bash
cat shortcut.txt
```

Output:

```text
cat: shortcut.txt: No such file or directory
```

The symbolic link is now broken because its target no longer exists.

---

# 5. Linking Directories

Hard links cannot normally be created for directories.

Symbolic links can.

---

## Example

Create a directory:

```bash
mkdir Projects
```

Create a symbolic link:

```bash
ln -s Projects ProjectShortcut
```

Verify:

```bash
ls -l
```

Output:

```text
lrwxrwxrwx ProjectShortcut -> Projects
```

You can now access the directory using either name.

---

# 6. Useful ln Options

## `-s`

Creates a symbolic link.

```bash
ln -s notes.txt shortcut.txt
```

---

## `-f`

Force creation by removing an existing destination file.

```bash
ln -sf notes.txt shortcut.txt
```

---

## `-v`

Display detailed output.

```bash
ln -sv notes.txt shortcut.txt
```

Output:

```text
'shortcut.txt' -> 'notes.txt'
```

---

## Combine Options

```bash
ln -svf notes.txt shortcut.txt
```

---

# 7. Real-World Examples

## Example 1

Create a shortcut to a project directory.

```bash
ln -s /home/student/Projects/Linux LinuxProject
```

---

## Example 2

Create another name for a configuration file.

```bash
ln config.conf backup.conf
```

---

## Example 3

Many Linux systems use symbolic links.

Example:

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

## Example 4

Web servers often use symbolic links.

```text
/var/www/current
```

points to

```text
/var/www/releases/v3
```

Changing the link switches the active version of the website without copying files.

---

# 8. Common Mistakes

## Forgetting `-s`

Incorrect:

```bash
ln notes.txt shortcut.txt
```

Creates a hard link.

Correct:

```bash
ln -s notes.txt shortcut.txt
```

---

## Linking a Non-Existing File

```bash
ln notes.txt backup.txt
```

If `notes.txt` doesn't exist:

```text
No such file or directory
```

---

## Creating Hard Links Across Filesystems

Hard links cannot cross filesystems.

Example:

```bash
ln /home/file /mnt/file
```

May produce:

```text
Invalid cross-device link
```

Use a symbolic link instead:

```bash
ln -s /home/file /mnt/file
```

---

## Deleting the Original File

Hard Link:

Still works.

Symbolic Link:

Becomes broken.

---

# 9. Hard Link vs Symbolic Link

| Feature | Hard Link | Symbolic Link |
|----------|-----------|---------------|
| Command | `ln` | `ln -s` |
| Points To | File data (inode) | File path |
| Shares inode | ✅ Yes | ❌ No |
| Can link directories | ❌ No | ✅ Yes |
| Can cross filesystems | ❌ No | ✅ Yes |
| Breaks if original deleted | ❌ No | ✅ Yes |
| Similar to Windows shortcut | ❌ No | ✅ Yes |

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `ln file link` | Create a hard link |
| `ln -s file link` | Create a symbolic link |
| `ln -v` | Verbose output |
| `ln -f` | Force overwrite |
| `ln -sf` | Force-create symbolic link |
| `ls -li` | Display inode numbers |
| `ls -l` | Display symbolic link target |

---

# Practice Exercises

## Exercise 1

Create:

```text
notes.txt
```

Create a hard link named:

```text
backup.txt
```

Verify the inode numbers.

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

Display the result using:

```bash
ls -l
```

---

## Exercise 3

Modify the original file.

Verify that both the hard link and symbolic link display the updated content.

---

## Exercise 4

Delete the original file.

Observe the behavior of:

- Hard link
- Symbolic link

---

## Exercise 5

Create a directory:

```text
Projects
```

Create a symbolic link named:

```text
ProjectShortcut
```

Verify the link using:

```bash
ls -l
```

---

## Exercise 6

Identify whether the following commands create a hard link or a symbolic link:

```bash
ln report.txt backup.txt
```

```bash
ln -s report.txt shortcut.txt
```

---

# Summary

After completing this section, you should be able to:

- Create hard links using the `ln` command.
- Create symbolic links using the `ln -s` command.
- Understand the differences between hard links and symbolic links.
- Verify links using `ls -l` and `ls -li`.
- Use common `ln` options such as `-s`, `-f`, and `-v`.
- Recognize real-world uses of links in Linux systems.
- Confidently manage links as part of everyday Linux administration.