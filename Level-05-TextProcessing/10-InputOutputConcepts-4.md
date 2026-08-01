# Linux Input / Output Concepts (Part 4)

> **Level:** Beginner  
> **Topic:** `tee` and `xargs`
> **Goal:** Learn how to use the `tee` command to display and save output simultaneously, and use `xargs` to build commands from input.

---

# 1. Introduction

Most Linux commands either:

- Display output on the terminal, or
- Save output to a file.

Sometimes you want to do **both** at the same time.

Similarly, many commands generate a list of items that you want to pass as arguments to another command.

Linux provides two powerful utilities for these purposes:

- **`tee`** – Display and save output simultaneously.
- **`xargs`** – Build command arguments from standard input.

These commands are widely used in:

- Shell scripting
- System administration
- Log collection
- Automation
- Batch processing

---

# Part 1 – The `tee` Command

---

# 2. What is `tee`?

The `tee` command reads data from **standard input (stdin)** and writes it to:

- Standard output (the terminal)
- One or more files

Think of it as a **T-junction** for data.

```text
           Input
             │
             ▼
           tee
          /   \
         ▼     ▼
 Terminal   File
```

---

# 3. Syntax

```bash
command | tee filename
```

---

# 4. Basic Example

```bash
ls | tee files.txt
```

Result:

- Directory listing appears on the screen.
- The same output is saved in:

```text
files.txt
```

---

## Verify

```bash
cat files.txt
```

---

# 5. Why Use `tee`?

Without `tee`:

```bash
ls > files.txt
```

Output is **not** shown on the terminal.

With `tee`:

```bash
ls | tee files.txt
```

You can:

- See the output
- Save it for later

---

# 6. Appending with `tee`

By default, `tee` overwrites files.

Use `-a` to append.

Syntax:

```bash
command | tee -a file
```

---

## Example

```bash
date | tee -a log.txt
```

Run multiple times.

Each execution adds another line.

---

# 7. Writing to Multiple Files

`tee` can write to more than one file.

Example:

```bash
ls | tee file1.txt file2.txt
```

Output appears on:

- Terminal
- file1.txt
- file2.txt

---

# 8. Using `tee` with `sudo`

Sometimes shell redirection fails due to permissions.

Example:

```bash
echo "Hello" > /etc/test.conf
```

Output:

```text
Permission denied
```

Instead:

```bash
echo "Hello" | sudo tee /etc/test.conf
```

This works because `tee` runs with elevated privileges.

---

# 9. Real-World Examples of `tee`

## Example 1

Save disk usage.

```bash
df -h | tee disk_usage.txt
```

---

## Example 2

Save system information.

```bash
uname -a | tee system.txt
```

---

## Example 3

Log command output.

```bash
ping google.com | tee ping.log
```

---

## Example 4

Append to a log.

```bash
date | tee -a history.log
```

---

# Part 2 – The `xargs` Command

---

# 10. What is `xargs`?

`xargs` reads items from **standard input** and converts them into command-line arguments.

Instead of manually typing:

```bash
rm file1 file2 file3
```

You can do:

```bash
cat files.txt | xargs rm
```

---

## How It Works

```text
files.txt
      │
      ▼
    xargs
      │
      ▼
rm file1 file2 file3
```

---

# 11. Syntax

```bash
command | xargs another_command
```

---

# 12. Basic Example

Suppose:

```text
files.txt
```

contains:

```text
one.txt
two.txt
three.txt
```

Run:

```bash
cat files.txt | xargs rm
```

Equivalent to:

```bash
rm one.txt two.txt three.txt
```

---

# 13. Using `echo`

Example:

```bash
echo "apple banana orange" | xargs
```

Output:

```text
apple banana orange
```

---

# 14. Running Multiple Commands

Example:

```bash
echo "file1 file2 file3" | xargs touch
```

Creates:

```text
file1
file2
file3
```

---

# 15. Using `find` with `xargs`

Example:

```bash
find . -name "*.log" | xargs rm
```

Flow:

```text
find
 │
 ▼
List of log files
 │
 ▼
xargs
 │
 ▼
rm
```

Deletes all `.log` files.

---

# 16. Limitation of Basic `xargs`

Suppose a filename contains spaces.

Example:

```text
My File.txt
```

Basic `xargs` treats it as:

```text
My

File.txt
```

which causes problems.

---

# 17. Safe Usage with `-0`

Use:

```bash
find . -print0 | xargs -0 rm
```

This safely handles:

- Spaces
- Quotes
- Special characters

---

# 18. Using `-n`

Run a command with a limited number of arguments.

Example:

```bash
echo "1 2 3 4 5" | xargs -n 2
```

Output:

```text
1 2

3 4

5
```

---

# 19. Using `-I`

Replace a placeholder.

Example:

```bash
cat files.txt | xargs -I {} echo "Deleting {}"
```

Output:

```text
Deleting file1

Deleting file2

Deleting file3
```

---

# 20. `xargs` vs Shell Loop

Using `xargs`:

```bash
cat files.txt | xargs rm
```

Using a loop:

```bash
while read file
do
    rm "$file"
done < files.txt
```

Both work, but:

- `xargs` is concise.
- Loops provide more flexibility.

---

# 21. Real-World Examples

## Example 1

Create multiple directories.

```bash
echo "dir1 dir2 dir3" | xargs mkdir
```

---

## Example 2

Display file information.

```bash
ls | xargs file
```

---

## Example 3

Count words in several files.

```bash
ls *.txt | xargs wc
```

---

## Example 4

Copy multiple files.

```bash
cat files.txt | xargs -I {} cp {} backup/
```

---

# 22. Common Mistakes

## Forgetting Spaces in Filenames

Incorrect:

```bash
find . | xargs rm
```

Better:

```bash
find . -print0 | xargs -0 rm
```

---

## Using `tee` Instead of `>`

`tee` displays output **and** writes to a file.

`>` only writes to a file.

---

## Forgetting `-a`

Without:

```bash
tee -a
```

the file is overwritten.

---

## Running Dangerous Commands

Always test before deleting files.

Example:

```bash
find . -name "*.tmp"
```

Verify the results before adding:

```bash
| xargs rm
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `tee file` | Display and save output |
| `tee -a file` | Append output |
| `xargs` | Convert input into arguments |
| `xargs rm` | Delete listed files |
| `xargs mkdir` | Create directories |
| `xargs touch` | Create files |
| `xargs -0` | Handle filenames safely |
| `xargs -n` | Limit arguments per command |
| `xargs -I {}` | Use placeholders |

---

# Practice Exercises

## Exercise 1

Save the output of:

```bash
ls -l
```

to:

```text
listing.txt
```

while displaying it on the terminal.

---

## Exercise 2

Append today's date to:

```text
history.log
```

using `tee`.

---

## Exercise 3

Create three files using:

```bash
echo "file1 file2 file3"
```

and `xargs`.

---

## Exercise 4

Create three directories using:

```bash
echo "dirA dirB dirC"
```

and `xargs`.

---

## Exercise 5

Use:

```bash
ls *.txt | xargs wc
```

to display the word count of all text files.

---

## Exercise 6

Create a file containing several filenames and use:

```bash
xargs -I {}
```

to print:

```text
Processing filename
```

for each file.

---

# Summary

After completing this section, you should be able to:

- Explain how the `tee` command duplicates output to the terminal and files.
- Use `tee` to overwrite or append to files.
- Understand how `xargs` converts standard input into command-line arguments.
- Use `xargs` with commands such as `rm`, `mkdir`, `touch`, and `wc`.
- Handle filenames safely using `xargs -0`.
- Apply `tee` and `xargs` in real-world automation and scripting tasks.