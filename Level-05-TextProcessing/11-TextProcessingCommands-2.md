# Linux Text Processing Commands (Part 2)

> **Level:** Beginner  
> **Topic:** `sed` (Stream Editor)
> **Goal:** Learn how to use the `sed` command to edit text streams, perform search-and-replace operations, manipulate lines, and transform text efficiently.

---

# 1. Introduction

The **sed** command stands for **Stream Editor**.

Unlike a text editor such as **vim** or **nano**, `sed` edits text **without opening the file interactively**.

It reads input line by line, performs the requested operations, and writes the result to standard output.

Typical uses include:

- Search and replace
- Deleting lines
- Inserting text
- Appending text
- Editing configuration files
- Log processing
- Shell scripting

---

# 2. How sed Works

When `sed` processes a file:

```text
Input File
     │
     ▼
    sed
     │
     ▼
Modified Output
```

By default:

- Original file is **not changed**
- Modified text is printed to the terminal

---

# 3. Syntax

```bash
sed [OPTIONS] 'COMMAND' FILE
```

Example:

```bash
sed 's/linux/Linux/' file.txt
```

---

# 4. The Substitute Command (`s`)

The most common `sed` operation is **substitute**.

Syntax:

```bash
sed 's/old/new/' file
```

---

## Example

File:

```text
linux is powerful
```

Command:

```bash
sed 's/linux/Linux/' file.txt
```

Output:

```text
Linux is powerful
```

The original file remains unchanged.

---

# 5. Global Replacement (`g`)

Without `g`, only the **first occurrence** on each line is replaced.

Example:

```text
linux linux linux
```

Command:

```bash
sed 's/linux/Linux/' file.txt
```

Output:

```text
Linux linux linux
```

---

Use the **global** flag:

```bash
sed 's/linux/Linux/g' file.txt
```

Output:

```text
Linux Linux Linux
```

---

# 6. Case-Insensitive Replacement

Use the `I` flag.

Example:

```bash
sed 's/linux/Linux/I' file.txt
```

Matches:

```text
Linux

LINUX

linux
```

---

# 7. Replace Specific Occurrence

Replace only the second occurrence.

```bash
sed 's/linux/Linux/2' file.txt
```

Input:

```text
linux linux linux
```

Output:

```text
linux Linux linux
```

---

# 8. Editing a File In-Place (`-i`)

Normally `sed` only displays the modified output.

To modify the file itself:

```bash
sed -i 's/linux/Linux/g' file.txt
```

Now the file is updated.

---

## Create a Backup

Safer option:

```bash
sed -i.bak 's/linux/Linux/g' file.txt
```

Creates:

```text
file.txt

file.txt.bak
```

---

# 9. Printing Lines

Display a specific line.

Example:

```bash
sed -n '3p' file.txt
```

Output:

```text
Third line
```

---

Display multiple lines.

```bash
sed -n '2,5p' file.txt
```

Prints:

```text
Line 2

Line 3

Line 4

Line 5
```

---

# 10. Deleting Lines

Delete one line.

```bash
sed '3d' file.txt
```

Removes line 3.

---

Delete a range.

```bash
sed '2,5d' file.txt
```

Removes lines:

```text
2

3

4

5
```

---

Delete blank lines.

```bash
sed '/^$/d' file.txt
```

---

# 11. Inserting Lines

Insert before a line.

```bash
sed '3i\New Line' file.txt
```

Output:

```text
Line 1

Line 2

New Line

Line 3
```

---

# 12. Appending Lines

Append after a line.

```bash
sed '3a\New Line' file.txt
```

Output:

```text
Line 3

New Line

Line 4
```

---

# 13. Changing Entire Lines

Replace an entire line.

```bash
sed '2c\Updated Line' file.txt
```

Output:

```text
Line 1

Updated Line

Line 3
```

---

# 14. Using Line Numbers

Edit only one line.

Example:

```bash
sed '5s/error/ERROR/' logfile
```

Only line 5 is modified.

---

Edit a range.

```bash
sed '10,20s/error/ERROR/g' logfile
```

Only lines 10–20 are affected.

---

# 15. Address Patterns

Modify matching lines only.

Example:

```bash
sed '/error/s/error/ERROR/' logfile
```

Only lines containing:

```text
error
```

are changed.

---

# 16. Multiple Commands

Execute multiple operations.

Example:

```bash
sed -e 's/linux/Linux/g' -e 's/server/Server/g' file.txt
```

---

Alternative:

```bash
sed '
s/linux/Linux/g
s/server/Server/g
' file.txt
```

---

# 17. Transforming Text

Remove leading spaces.

```bash
sed 's/^ *//'
```

---

Remove trailing spaces.

```bash
sed 's/ *$//'
```

---

Replace tabs with spaces.

```bash
sed 's/\t/ /g'
```

---

# 18. Real-World Examples

## Example 1

Replace IP address.

```bash
sed 's/192.168.1.10/192.168.1.20/' config.txt
```

---

## Example 2

Replace every occurrence of:

```text
http
```

with:

```text
https
```

```bash
sed 's/http/https/g' urls.txt
```

---

## Example 3

Delete blank lines.

```bash
sed '/^$/d' notes.txt
```

---

## Example 4

Print only lines 10–20.

```bash
sed -n '10,20p' logfile
```

---

## Example 5

Modify a configuration file directly.

```bash
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
```

---

# 19. Common Mistakes

## Forgetting `-i`

```bash
sed 's/Linux/linux/' file.txt
```

Only prints the modified text.

The file is unchanged.

---

## Using `-i` Without a Backup

Safer:

```bash
sed -i.bak 's/Linux/linux/' file.txt
```

---

## Forgetting the Global Flag

Input:

```text
linux linux linux
```

Without `g`:

```text
Linux linux linux
```

With `g`:

```text
Linux Linux Linux
```

---

## Incorrect Delimiters

Default delimiter:

```bash
/
```

Alternative delimiters can simplify commands.

Instead of:

```bash
sed 's/\/usr\/bin/\/opt\/bin/'
```

Use:

```bash
sed 's|/usr/bin|/opt/bin|'
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `s/old/new/` | Replace first match |
| `s/old/new/g` | Replace all matches |
| `-i` | Edit file in place |
| `-i.bak` | Edit with backup |
| `3d` | Delete line 3 |
| `2,5d` | Delete lines 2–5 |
| `3p` | Print line 3 |
| `2,5p` | Print lines 2–5 |
| `3i\text` | Insert before line |
| `3a\text` | Append after line |
| `2c\text` | Replace line |
| `/pattern/` | Apply command to matching lines |

---

# Practice Exercises

## Exercise 1

Replace every occurrence of:

```text
Linux
```

with:

```text
LINUX
```

in a text file.

---

## Exercise 2

Delete all blank lines from a file.

---

## Exercise 3

Print only lines 5–10 of a file.

---

## Exercise 4

Replace the word:

```text
error
```

with:

```text
ERROR
```

only on lines containing "error".

---

## Exercise 5

Insert a new line before line 4.

---

## Exercise 6

Append a line after line 8.

---

## Exercise 7

Edit a file in place while creating a backup.

---

# Summary

After completing this section, you should be able to:

- Understand the purpose of the `sed` stream editor.
- Perform search-and-replace operations.
- Replace the first or all occurrences of text.
- Edit files safely using `-i` and backup files.
- Print, delete, insert, append, and change lines.
- Apply edits to specific lines or matching patterns.
- Use `sed` effectively in shell scripts, configuration management, and log processing.