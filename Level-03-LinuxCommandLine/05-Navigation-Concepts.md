# Linux Navigation Concepts

> **Level:** Beginner  
> **Topic:** Navigation Concepts  
> **Goal:** Understand how Linux organizes directories and how paths are used to navigate the filesystem.

---

# 1. Introduction

One of the first skills every Linux user must learn is **navigation**.

Navigation means moving between directories (folders) and understanding where you are inside the Linux filesystem.

Every file and directory has a location, and Linux uses **paths** to identify those locations.

Understanding navigation concepts will make working with Linux much easier before learning navigation commands like `pwd`, `cd`, and `ls`.

---

# 2. Current Directory

The **Current Directory**, also called the **Working Directory**, is the directory you are currently working in.

Whenever you open a terminal, Linux places you in a starting directory (usually your home directory).

All commands that use relative paths operate from the current directory.

---

## Example

Suppose you are currently inside:

```text
/home/student/Documents
```

This directory is your **current directory**.

If you create a file:

```bash
touch notes.txt
```

The file is created in:

```text
/home/student/Documents/notes.txt
```

---

## Why It Matters

Many Linux commands assume you are working in the current directory.

For example:

```bash
ls
```

lists files in the current directory.

Likewise,

```bash
mkdir Projects
```

creates the **Projects** directory inside the current directory.

---

# 3. Parent Directory

Every directory (except the root directory) has a **parent directory**.

The parent directory is simply the directory that contains the current directory.

Linux represents the parent directory using:

```text
..
```

---

## Example

Current directory:

```text
/home/student/Documents
```

Parent directory:

```text
/home/student
```

Directory structure:

```text
/
└── home
    └── student
        ├── Documents
        ├── Downloads
        └── Pictures
```

Here:

- Parent of `Documents` is `student`
- Parent of `student` is `home`
- Parent of `home` is `/`

---

## Moving to the Parent Directory

Later, you'll use:

```bash
cd ..
```

to move one level up.

---

# 4. Home Directory

Every Linux user has a personal directory called the **Home Directory**.

This is where personal files, documents, downloads, and configuration files are stored.

When you log in, the terminal usually starts here.

---

## Common Home Directories

For a normal user:

```text
/home/student
```

For another user:

```text
/home/alex
```

For the root user:

```text
/root
```

---

## Home Directory Shortcut

Linux provides a shortcut for the home directory:

```text
~
```

The tilde (`~`) always represents your home directory.

Example:

```text
~
```

might represent:

```text
/home/student
```

---

## Example Directory Structure

```text
/home/student
├── Documents
├── Downloads
├── Desktop
├── Pictures
└── Music
```

---

## Why It Matters

Most user files are stored here.

Many Linux commands assume this as the default working location.

---

# 5. Absolute Path

An **Absolute Path** specifies the complete location of a file or directory starting from the **root directory (`/`)**.

It always begins with:

```text
/
```

Because it starts from the root directory, an absolute path always points to the same location regardless of your current directory.

---

## Example

```text
/home/student/Documents/report.txt
```

Another example:

```text
/etc/passwd
```

Another example:

```text
/var/log/syslog
```

---

## Characteristics

- Starts with `/`
- Always points to the same location
- Independent of the current directory
- Commonly used in scripts and system administration

---

## Example Filesystem

```text
/
├── home
│   └── student
│       └── notes.txt
├── etc
└── var
```

Absolute path of `notes.txt`:

```text
/home/student/notes.txt
```

---

# 6. Relative Path

A **Relative Path** specifies a location relative to the **current directory**.

Unlike an absolute path, it does **not** start with `/`.

Relative paths depend on where you are currently working.

---

## Example

Suppose your current directory is:

```text
/home/student
```

The file:

```text
/home/student/Documents/report.txt
```

can be referred to as:

```text
Documents/report.txt
```

---

## Another Example

Current directory:

```text
/home/student/Documents
```

File:

```text
/home/student/Documents/linux/notes.txt
```

Relative path:

```text
linux/notes.txt
```

---

## Using Parent Directory

Current directory:

```text
/home/student/Documents
```

You want to access:

```text
/home/student/Downloads
```

Relative path:

```text
../Downloads
```

Here:

```text
..
```

means:

```text
Go to the parent directory.
```

---

# 7. Absolute Path vs Relative Path

| Feature | Absolute Path | Relative Path |
|----------|---------------|---------------|
| Starts with `/` | ✅ Yes | ❌ No |
| Depends on current directory | ❌ No | ✅ Yes |
| Always points to same location | ✅ Yes | ❌ No |
| Easier in scripts | ✅ Yes | Sometimes |
| Shorter to type | ❌ Usually longer | ✅ Usually shorter |

---

## Example

Current directory:

```text
/home/student
```

Absolute path:

```text
/home/student/Documents/report.txt
```

Relative path:

```text
Documents/report.txt
```

---

# 8. Visualizing Paths

```text
/
├── home
│   └── student
│       ├── Documents
│       │   └── report.txt
│       ├── Downloads
│       └── Pictures
└── etc
```

Current directory:

```text
/home/student
```

Absolute path:

```text
/home/student/Documents/report.txt
```

Relative path:

```text
Documents/report.txt
```

From `Documents` to `Downloads`:

```text
../Downloads
```

---

# Quick Reference

| Concept | Description |
|----------|-------------|
| Current Directory | Directory you are currently working in |
| Parent Directory | Directory above the current directory (`..`) |
| Home Directory | Personal directory of a user (`~`) |
| Absolute Path | Complete path starting from `/` |
| Relative Path | Path relative to the current directory |

---

# Practice Exercises

## Exercise 1

Assume your current directory is:

```text
/home/student
```

Write the relative path to:

```text
/home/student/Documents
```

---

## Exercise 2

Assume your current directory is:

```text
/home/student/Documents
```

Write the relative path to:

```text
/home/student/Downloads
```

---

## Exercise 3

Write the absolute path of:

```text
notes.txt
```

stored inside:

```text
/home/student/Documents
```

---

## Exercise 4

Identify whether the following paths are **Absolute** or **Relative**:

```text
/etc/passwd
```

```text
Documents/report.txt
```

```text
../Downloads
```

```text
/var/log
```

---

## Exercise 5

Draw the directory tree for your own home directory and identify:

- Current directory
- Parent directory
- Home directory

---

# Summary

After completing this section, you should be able to:

- Understand what the current directory is.
- Identify parent directories using `..`.
- Understand the purpose of the home directory.
- Differentiate between absolute and relative paths.
- Read and interpret Linux filesystem paths confidently.