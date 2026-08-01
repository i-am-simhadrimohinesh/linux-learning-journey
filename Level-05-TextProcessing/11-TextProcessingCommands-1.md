# Linux Text Processing Commands (Part 1)

> **Level:** Beginner  
> **Topic:** `grep` and `egrep` (`grep -E`)  
> **Goal:** Learn how to search text efficiently using `grep`, understand regular expressions, and use `egrep` (extended regular expressions) for advanced pattern matching.

---

# 1. Introduction

Searching text is one of the most common tasks in Linux.

Whether you're:

- Finding errors in log files
- Searching configuration files
- Filtering command output
- Looking for usernames
- Analyzing application logs

the **grep** command is one of the most powerful and frequently used Linux utilities.

The name **grep** comes from the old Unix editor command:

```text
g/re/p
```

which means:

```text
Globally search a Regular Expression and Print matching lines.
```

---

# 2. What is grep?

`grep` searches one or more files (or input from another command) for lines that match a given pattern.

Only matching lines are displayed.

---

## Syntax

```bash
grep [OPTIONS] PATTERN FILE
```

---

## Components

| Component | Description |
|-----------|-------------|
| `grep` | Command |
| `OPTIONS` | Modify search behavior |
| `PATTERN` | Text or regular expression to search |
| `FILE` | File(s) to search |

---

# 3. Basic Search

Suppose we have a file:

```text
logfile.txt
```

Contents:

```text
Server started

Connection established

Error opening database

Connection closed

Fatal error occurred
```

Search for:

```bash
grep Error logfile.txt
```

Output:

```text
Error opening database
```

Only lines containing **Error** are displayed.

---

# 4. Searching Multiple Files

You can search several files at once.

Example:

```bash
grep Linux file1.txt file2.txt file3.txt
```

Output:

```text
file1.txt:Linux Basics

file3.txt:Learning Linux
```

Each matching line is prefixed with its filename.

---

# 5. Recursive Search (`-r`)

Search every file inside a directory and its subdirectories.

Syntax:

```bash
grep -r PATTERN directory
```

Example:

```bash
grep -r nginx /etc
```

Output:

```text
/etc/nginx/nginx.conf:user nginx;

/etc/systemd/system/nginx.service
```

This is commonly used to locate configuration settings.

---

# 6. Case-Insensitive Search (`-i`)

By default, `grep` is case-sensitive.

Suppose:

```text
Linux

linux

LINUX
```

Run:

```bash
grep linux file.txt
```

Output:

```text
linux
```

Only the exact lowercase match is found.

---

Use:

```bash
grep -i linux file.txt
```

Output:

```text
Linux

linux

LINUX
```

Now uppercase and lowercase differences are ignored.

---

# 7. Display Line Numbers (`-n`)

Show matching lines with their line numbers.

Example:

```bash
grep -n error logfile.txt
```

Output:

```text
12:error opening database

45:fatal error
```

Useful when editing files.

---

# 8. Count Matching Lines (`-c`)

Instead of displaying matches, count them.

Example:

```bash
grep -c error logfile.txt
```

Output:

```text
7
```

Meaning:

```text
7 lines contain "error"
```

---

# 9. Search Whole Words (`-w`)

Suppose:

```text
cat

catalog

category
```

Run:

```bash
grep cat file.txt
```

Output:

```text
cat

catalog

category
```

To match only the word:

```bash
grep -w cat file.txt
```

Output:

```text
cat
```

---

# 10. Invert the Match (`-v`)

Display lines **not** matching a pattern.

Example:

```bash
grep -v root /etc/passwd
```

All lines except those containing:

```text
root
```

are displayed.

---

# 11. Search Multiple Patterns (`-e`)

Search for more than one pattern.

Example:

```bash
grep -e error -e warning logfile.txt
```

Output:

```text
Warning: Disk nearly full

Error opening database
```

---

# 12. Search Only Matching Text (`-o`)

Normally:

```bash
grep error logfile.txt
```

prints the entire line.

Using:

```bash
grep -o error logfile.txt
```

prints only:

```text
error
```

---

# 13. Searching from Standard Input

`grep` works perfectly with pipes.

Example:

```bash
ls | grep ".txt"
```

Output:

```text
notes.txt

report.txt
```

---

Another example:

```bash
ps aux | grep nginx
```

Output:

```text
root   1234 nginx
```

---

# 14. Regular Expressions

One of grep's greatest strengths is its support for **Regular Expressions (Regex).**

A regular expression is a pattern used to match text.

Instead of searching for exact words, regex allows flexible matching.

---

# 15. Wildcard (`.`)

The dot matches **exactly one character**.

Example:

```bash
grep "c.t" file.txt
```

Matches:

```text
cat

cot

cut
```

Does not match:

```text
coat
```

---

# 16. Beginning of Line (`^`)

Match text at the start of a line.

Example:

```bash
grep "^root" /etc/passwd
```

Matches:

```text
root:x:0:0:root:/root:/bin/bash
```

---

# 17. End of Line (`$`)

Match text at the end of a line.

Example:

```bash
grep "bash$" /etc/passwd
```

Matches:

```text
student:x:1000:1000::/home/student:/bin/bash
```

---

# 18. Character Classes (`[]`)

Example:

```bash
grep "file[123]" list.txt
```

Matches:

```text
file1

file2

file3
```

Does not match:

```text
file4
```

---

# 19. Zero or More Characters (`*`)

Example:

```bash
grep "ab*c" file.txt
```

Matches:

```text
ac

abc

abbc

abbbc
```

---

# 20. Extended Regular Expressions (`egrep`)

`egrep` is equivalent to:

```bash
grep -E
```

It enables **Extended Regular Expressions (ERE)**.

Modern Linux systems recommend:

```bash
grep -E
```

instead of the older `egrep` command.

---

## Alternation (`|`)

Search for multiple alternatives.

Example:

```bash
grep -E "error|warning" logfile.txt
```

Output:

```text
Error opening database

Warning: Disk full
```

---

## One or More (`+`)

Example:

```bash
grep -E "ab+c" file.txt
```

Matches:

```text
abc

abbc

abbbc
```

Does not match:

```text
ac
```

---

## Zero or One (`?`)

Example:

```bash
grep -E "colou?r" file.txt
```

Matches:

```text
color

colour
```

---

# 21. Common grep Options

| Option | Purpose |
|----------|---------|
| `-i` | Ignore case |
| `-r` | Recursive search |
| `-n` | Show line numbers |
| `-c` | Count matches |
| `-v` | Invert match |
| `-w` | Whole word search |
| `-o` | Print only matching text |
| `-e` | Multiple patterns |
| `-E` | Extended regex |

---

# 22. Real-World Examples

## Example 1

Search Apache errors.

```bash
grep error /var/log/apache2/error.log
```

---

## Example 2

Search recursively for "Listen".

```bash
grep -r Listen /etc
```

---

## Example 3

Display failed SSH logins.

```bash
grep "Failed password" /var/log/auth.log
```

---

## Example 4

Find all shell users.

```bash
grep "/bin/bash" /etc/passwd
```

---

## Example 5

Count occurrences of "ERROR".

```bash
grep -c ERROR application.log
```

---

## Example 6

Search running Docker processes.

```bash
ps aux | grep docker
```

---

# 23. Common Mistakes

## Forgetting Quotes Around Regex

Incorrect:

```bash
grep ^root file
```

Preferred:

```bash
grep "^root" file
```

---

## Using `grep` Instead of `grep -E`

Incorrect:

```bash
grep "error|warning" logfile
```

This treats `|` literally.

Correct:

```bash
grep -E "error|warning" logfile
```

---

## Confusing Shell Wildcards with Regex

Shell wildcard:

```bash
*.txt
```

Regex:

```text
.*
```

They are different concepts.

---

## Recursive Search on Large Directories

Running:

```bash
grep -r keyword /
```

may take a long time and produce permission errors.

Limit searches to relevant directories when possible.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `grep text file` | Basic search |
| `grep -i` | Ignore case |
| `grep -r` | Recursive search |
| `grep -n` | Show line numbers |
| `grep -c` | Count matches |
| `grep -v` | Invert match |
| `grep -w` | Whole word |
| `grep -o` | Show only matching text |
| `grep -E` | Extended regular expressions |

---

# Practice Exercises

## Exercise 1

Search for the word:

```text
Linux
```

inside:

```text
notes.txt
```

---

## Exercise 2

Search recursively for:

```text
PermitRootLogin
```

inside:

```text
/ etc/ssh
```

---

## Exercise 3

Display line numbers for every occurrence of:

```text
error
```

in:

```text
application.log
```

---

## Exercise 4

Count the number of lines containing:

```text
failed
```

---

## Exercise 5

Display all lines **except** those containing:

```text
root
```

from:

```text
/etc/passwd
```

---

## Exercise 6

Using extended regular expressions, search for both:

```text
error

warning
```

in:

```bash
application.log
```

---

# Summary

After completing this section, you should be able to:

- Use `grep` to search text efficiently.
- Perform recursive and case-insensitive searches.
- Display line numbers, counts, and inverted matches.
- Understand the basics of regular expressions.
- Use `grep -E` (or `egrep`) for extended regular expressions.
- Combine `grep` with other Linux commands using pipes for powerful text filtering.