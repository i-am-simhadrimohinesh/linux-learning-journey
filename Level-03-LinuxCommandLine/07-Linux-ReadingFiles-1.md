# Linux Reading Files Commands (Part 1)

> **Level:** Beginner  
> **Topic:** Reading Files Commands (Part 1)  
> **Goal:** Learn how to view and read the contents of files using the `cat`, `less`, and `more` commands.

---

# 1. Introduction

Reading files is one of the most common tasks in Linux.

Whether you're viewing configuration files, log files, scripts, or documents, Linux provides several commands for displaying file contents.

In this lesson, you'll learn:

- `cat`
- `less`
- `more`

Although all three display file contents, they are designed for different purposes.

---

# 2. cat

The **`cat`** (Concatenate) command is primarily used to display the contents of one or more files.

It can also be used to combine files and create new files, but its most common use is simply reading files.

---

## Syntax

```bash
cat filename
```

---

## Display a File

Example:

```bash
cat notes.txt
```

Output:

```text
Linux Basics
Linux Commands
Linux Administration
```

---

## Display Multiple Files

Example:

```bash
cat file1.txt file2.txt
```

Output:

```text
Contents of file1...

Contents of file2...
```

The files are displayed one after another.

---

## Create a File Using `cat`

Example:

```bash
cat > notes.txt
```

Type:

```text
Linux
Administration
```

Press:

```text
Ctrl + D
```

The file is saved.

---

## Append to an Existing File

Example:

```bash
cat >> notes.txt
```

Type:

```text
Networking
```

Press:

```text
Ctrl + D
```

The new content is added to the end of the file.

---

## Display Line Numbers

Use the `-n` option.

```bash
cat -n notes.txt
```

Output:

```text
1  Linux
2  Administration
3  Networking
```

---

## Display Only Non-Empty Line Numbers

```bash
cat -b notes.txt
```

Only non-empty lines receive numbers.

---

## Display End of Each Line

```bash
cat -E notes.txt
```

Output:

```text
Linux$
Administration$
Networking$
```

The `$` indicates the end of each line.

---

## Common Options

| Option | Description |
|----------|-------------|
| `-n` | Number all lines |
| `-b` | Number non-empty lines |
| `-E` | Show end of each line |
| `-A` | Show all non-printable characters |

---

# 3. less

The **`less`** command is used to read large files one screen at a time.

Unlike `cat`, it allows you to move forward and backward through the file.

It is the preferred command for viewing logs and configuration files.

---

## Syntax

```bash
less filename
```

---

## Example

```bash
less /etc/passwd
```

The file opens inside an interactive viewer.

---

## Navigation

| Key | Action |
|-----|--------|
| ↑ | Move up one line |
| ↓ | Move down one line |
| Space | Next page |
| b | Previous page |
| g | Beginning of file |
| G | End of file |
| /text | Search forward |
| n | Next search result |
| q | Quit |

---

## Search Inside a File

While inside `less`:

```text
/error
```

Press:

```text
Enter
```

Move to the next match:

```text
n
```

---

## Advantages

- Reads very large files efficiently.
- Supports forward and backward navigation.
- Built-in search.
- Does not load the entire file into memory.

---

## Example

```bash
less /var/log/syslog
```

Useful when reading large log files.

---

# 4. more

The **`more`** command also displays a file one screen at a time.

It was developed before `less`.

Unlike `less`, navigation is limited.

---

## Syntax

```bash
more filename
```

---

## Example

```bash
more notes.txt
```

---

## Navigation

| Key | Action |
|------|--------|
| Space | Next page |
| Enter | Next line |
| q | Quit |

---

## Example

```bash
more /etc/services
```

The file is displayed page by page.

---

# 5. cat vs less vs more

| Feature | `cat` | `less` | `more` |
|----------|--------|---------|---------|
| Display entire file | ✅ | ❌ | ❌ |
| Page-by-page viewing | ❌ | ✅ | ✅ |
| Scroll backward | ❌ | ✅ | Limited |
| Search within file | ❌ | ✅ | Limited |
| Best for large files | ❌ | ✅ | Moderate |

---

# 6. Real-World Examples

## Example 1

View a configuration file.

```bash
cat hosts
```

---

## Example 2

Read a large log file.

```bash
less /var/log/syslog
```

---

## Example 3

Read a README file.

```bash
more README.md
```

---

## Example 4

Display numbered lines.

```bash
cat -n script.sh
```

---

# 7. Common Mistakes

## Using `cat` for Huge Files

Incorrect:

```bash
cat large.log
```

The entire file scrolls past quickly.

Better:

```bash
less large.log
```

---

## Forgetting to Exit `less`

Press:

```text
q
```

to quit.

---

## Accidentally Overwriting a File

Incorrect:

```bash
cat > notes.txt
```

This replaces the existing contents.

To append instead:

```bash
cat >> notes.txt
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `cat file` | Display a file |
| `cat file1 file2` | Display multiple files |
| `cat -n` | Number all lines |
| `cat -b` | Number non-empty lines |
| `cat -E` | Show end of lines |
| `cat > file` | Create a file |
| `cat >> file` | Append to a file |
| `less file` | View a file interactively |
| `more file` | View a file page by page |

---

# Practice Exercises

## Exercise 1

Create a file named:

```text
notes.txt
```

Add three lines using:

```bash
cat >
```

---

## Exercise 2

Display the file using:

```bash
cat
```

---

## Exercise 3

Display the file with numbered lines.

---

## Exercise 4

Append two more lines using:

```bash
cat >>
```

---

## Exercise 5

Open the file using:

```bash
less
```

Search for one of the words in the file.

---

## Exercise 6

Display the file using:

```bash
more
```

Navigate through the pages and quit.

---

# Summary

After completing this section, you should be able to:

- Display file contents using `cat`.
- Create and append files using `cat`.
- Display numbered lines.
- View large files efficiently using `less`.
- Navigate and search inside files using `less`.
- Read files page by page using `more`.
- Choose the appropriate command based on the file size and task.