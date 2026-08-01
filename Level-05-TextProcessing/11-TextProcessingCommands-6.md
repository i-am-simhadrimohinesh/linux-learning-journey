# Linux Text Processing Commands (Part 6)

> **Level:** Beginner  
> **Topic:** `tr`, `fmt`, and `split`
> **Goal:** Learn how to transform text, format paragraphs, and divide large files into smaller pieces using the `tr`, `fmt`, and `split` commands.

---

# 1. Introduction

While commands like `grep`, `sed`, and `awk` search and manipulate text, Linux also provides utilities specifically for:

- Converting characters
- Cleaning text
- Formatting paragraphs
- Breaking large files into smaller pieces

The commands covered in this section are:

- **`tr`** → Translate or delete characters
- **`fmt`** → Format text paragraphs
- **`split`** → Split large files into smaller files

These commands are especially useful in shell scripting, text preprocessing, and log management.

---

# Part 1 – The `tr` Command

---

# 2. What is `tr`?

The **`tr`** (translate) command replaces, removes, or compresses characters from standard input.

Unlike most Linux commands, **`tr` does not read files directly**. It processes input from **standard input (stdin)**.

---

## Syntax

```bash
tr [OPTIONS] SET1 [SET2]
```

---

# 3. Basic Character Translation

Convert lowercase letters to uppercase.

Example:

```bash
echo "linux administration" | tr a-z A-Z
```

Output:

```text
LINUX ADMINISTRATION
```

---

Convert uppercase to lowercase.

```bash
echo "LINUX" | tr A-Z a-z
```

Output:

```text
linux
```

---

# 4. Using Character Sets

Translate specific characters.

Example:

```bash
echo "apple" | tr ap AP
```

Output:

```text
Apple
```

Explanation:

```text
a → A

p → P
```

---

# 5. Deleting Characters (`-d`)

Remove specific characters.

Example:

```bash
echo "Linux123" | tr -d 0-9
```

Output:

```text
Linux
```

---

Remove vowels.

```bash
echo "Linux Administration" | tr -d "aeiouAEIOU"
```

Output:

```text
Lnx dmnstrtn
```

---

# 6. Squeezing Repeated Characters (`-s`)

Compress repeated characters into one.

Input:

```text
Linux     Administration
```

Command:

```bash
echo "Linux     Administration" | tr -s ' '
```

Output:

```text
Linux Administration
```

---

# 7. Combining Options

Delete digits and convert to uppercase.

```bash
echo "linux123" | tr -d 0-9 | tr a-z A-Z
```

Output:

```text
LINUX
```

---

# 8. Practical Examples

## Example 1

Convert a file to uppercase.

```bash
cat notes.txt | tr a-z A-Z
```

---

## Example 2

Remove spaces.

```bash
echo "Linux Administration" | tr -d ' '
```

Output:

```text
LinuxAdministration
```

---

## Example 3

Replace colons with commas.

```bash
cat /etc/passwd | tr ':' ','
```

---

# Part 2 – The `fmt` Command

---

# 9. What is `fmt`?

The **`fmt`** command formats text into neatly wrapped paragraphs.

It is useful for:

- Reformatting documents
- Wrapping long lines
- Improving readability

---

## Syntax

```bash
fmt [OPTIONS] FILE
```

---

# 10. Basic Formatting

Suppose a file contains:

```text
Linux is a powerful operating system used in servers cloud computing embedded systems and software development.
```

Run:

```bash
fmt file.txt
```

Output:

```text
Linux is a powerful operating system
used in servers, cloud computing,
embedded systems, and software
development.
```

---

# 11. Specify Line Width (`-w`)

Set the maximum line width.

Example:

```bash
fmt -w 40 file.txt
```

Output:

```text
Linux is a powerful operating
system used in servers, cloud
computing, embedded systems,
and software development.
```

---

# 12. Format Standard Input

```bash
echo "This is a very long line that should be wrapped properly." | fmt -w 20
```

Output:

```text
This is a very
long line that
should be wrapped
properly.
```

---

# 13. Practical Examples

Format a README file.

```bash
fmt README.txt
```

---

Wrap a report to 60 characters.

```bash
fmt -w 60 report.txt
```

---

# Part 3 – The `split` Command

---

# 14. What is `split`?

The **`split`** command divides a large file into multiple smaller files.

It is useful when:

- Sharing large files
- Processing huge logs
- Backing up data
- Sending files through email

---

## Syntax

```bash
split [OPTIONS] FILE
```

---

# 15. Default Behavior

Suppose:

```text
large.txt
```

contains 3000 lines.

Run:

```bash
split large.txt
```

Output:

```text
xaa

xab

xac
```

Each file contains **1000 lines** by default.

---

# 16. Split by Number of Lines (`-l`)

Split every 100 lines.

```bash
split -l 100 large.txt
```

Output:

```text
xaa

xab

xac
```

Each file has 100 lines.

---

# 17. Specify Prefix

Use a custom prefix.

```bash
split -l 100 large.txt part_
```

Output:

```text
part_aa

part_ab

part_ac
```

---

# 18. Split by File Size (`-b`)

Split into files of 1 MB.

```bash
split -b 1M backup.log
```

Output:

```text
xaa

xab

xac
```

Each file is approximately 1 MB.

---

# 19. Numeric Suffixes (`-d`)

Use numbers instead of letters.

```bash
split -d -l 50 data.txt chunk_
```

Output:

```text
chunk_00

chunk_01

chunk_02
```

---

# 20. Real-World Examples

## Example 1

Convert text to uppercase.

```bash
cat notes.txt | tr a-z A-Z
```

---

## Example 2

Remove extra spaces.

```bash
cat file.txt | tr -s ' '
```

---

## Example 3

Delete numbers from a file.

```bash
cat file.txt | tr -d 0-9
```

---

## Example 4

Wrap a document to 50 characters.

```bash
fmt -w 50 document.txt
```

---

## Example 5

Split a large log file into 500-line chunks.

```bash
split -l 500 system.log log_
```

---

## Example 6

Split a 100 MB backup into 10 MB pieces.

```bash
split -b 10M backup.tar backup_
```

---

# 21. Common Mistakes

## Using `tr` Directly on a File

Incorrect:

```bash
tr a-z A-Z file.txt
```

Correct:

```bash
cat file.txt | tr a-z A-Z
```

or

```bash
tr a-z A-Z < file.txt
```

---

## Confusing `fmt` with `fold`

- `fmt` reformats paragraphs intelligently.
- `fold` simply breaks long lines at a fixed width.

---

## Forgetting the Prefix with `split`

Running:

```bash
split large.txt
```

creates files like:

```text
xaa

xab

xac
```

Using a prefix makes them easier to identify.

```bash
split -l 500 large.txt log_
```

---

## Assuming `split` Compresses Files

`split` only divides files into smaller parts.

It does **not** compress them.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `tr a-z A-Z` | Convert lowercase to uppercase |
| `tr A-Z a-z` | Convert uppercase to lowercase |
| `tr -d 0-9` | Delete digits |
| `tr -s ' '` | Compress repeated spaces |
| `fmt file.txt` | Format text |
| `fmt -w 60 file.txt` | Wrap text at 60 characters |
| `split file.txt` | Split into 1000-line files |
| `split -l 100 file.txt` | Split every 100 lines |
| `split -b 5M file.txt` | Split by file size |
| `split -d` | Use numeric suffixes |

---

# Practice Exercises

## Exercise 1

Convert a sentence to uppercase using `tr`.

---

## Exercise 2

Remove all digits from a text file.

---

## Exercise 3

Compress multiple spaces into a single space.

---

## Exercise 4

Format a paragraph so that each line is no longer than **50 characters**.

---

## Exercise 5

Split a file into chunks of **100 lines**.

---

## Exercise 6

Split a file into **1 MB** pieces.

---

## Exercise 7

Create split files using a custom prefix and numeric suffixes.

---

# Summary

After completing this section, you should be able to:

- Translate characters using `tr`.
- Delete or compress characters with `tr`.
- Format long paragraphs using `fmt`.
- Wrap text to a specified width.
- Split large files by line count or file size using `split`.
- Apply these commands in shell scripts, text processing, and log management.