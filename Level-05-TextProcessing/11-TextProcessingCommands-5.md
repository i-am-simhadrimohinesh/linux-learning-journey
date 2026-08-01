# Linux Text Processing Commands (Part 5)

> **Level:** Beginner  
> **Topic:** `sort`, `uniq`, and `wc`
> **Goal:** Learn how to sort data, remove duplicate lines, count lines/words/characters, and combine these commands for efficient text processing.

---

# 1. Introduction

When working with text files, logs, reports, or command output, you often need to:

- Arrange data in a meaningful order.
- Remove duplicate entries.
- Count lines, words, or characters.

Linux provides three powerful utilities for these tasks:

- **`sort`** – Arrange lines in a specific order.
- **`uniq`** – Remove or count duplicate adjacent lines.
- **`wc`** – Count lines, words, bytes, and characters.

These commands are frequently combined with `grep`, `awk`, `cut`, and `sed` to analyze large datasets.

---

# Part 1 – The `sort` Command

---

# 2. What is `sort`?

The `sort` command arranges lines of text.

By default, it sorts alphabetically (lexicographically).

---

## Syntax

```bash
sort [OPTIONS] FILE
```

---

## Example File

```text
names.txt
```

Contents:

```text
John
Alice
David
Bob
```

Run:

```bash
sort names.txt
```

Output:

```text
Alice
Bob
David
John
```

---

# 3. Reverse Sorting (`-r`)

Sort in descending order.

```bash
sort -r names.txt
```

Output:

```text
John
David
Bob
Alice
```

---

# 4. Numeric Sorting (`-n`)

Consider:

```text
100
20
5
75
```

Default sorting:

```bash
sort numbers.txt
```

Output:

```text
100
20
5
75
```

This is alphabetical.

Use numeric sorting:

```bash
sort -n numbers.txt
```

Output:

```text
5
20
75
100
```

---

# 5. Sorting by Specific Fields (`-k`)

Example file:

```text
John Sales 5000
Alice HR 4500
David IT 6000
```

Sort by salary (third field):

```bash
sort -k3 -n employees.txt
```

Output:

```text
Alice HR 4500
John Sales 5000
David IT 6000
```

Sort by department:

```bash
sort -k2 employees.txt
```

---

# 6. Removing Duplicate Lines (`-u`)

Sort and remove duplicates.

Input:

```text
Apple
Banana
Apple
Orange
Banana
```

Run:

```bash
sort -u fruits.txt
```

Output:

```text
Apple
Banana
Orange
```

---

# 7. Ignore Case (`-f`)

Input:

```text
Linux
linux
LINUX
```

Run:

```bash
sort -f file.txt
```

Uppercase and lowercase are treated as equal during sorting.

---

# Part 2 – The `uniq` Command

---

# 8. What is `uniq`?

The `uniq` command removes **adjacent duplicate lines**.

> **Important:** `uniq` only works on consecutive duplicate lines. If duplicates are scattered, sort the file first.

---

## Syntax

```bash
uniq [OPTIONS] FILE
```

---

## Example

Input:

```text
Apple
Apple
Banana
Banana
Orange
```

Run:

```bash
uniq fruits.txt
```

Output:

```text
Apple
Banana
Orange
```

---

# 9. Using `sort` with `uniq`

Input:

```text
Apple
Banana
Apple
Orange
Banana
```

Run:

```bash
sort fruits.txt | uniq
```

Output:

```text
Apple
Banana
Orange
```

---

# 10. Count Duplicate Lines (`-c`)

Display how many times each line occurs.

```bash
sort fruits.txt | uniq -c
```

Output:

```text
2 Apple
2 Banana
1 Orange
```

---

# 11. Display Only Duplicate Lines (`-d`)

```bash
sort fruits.txt | uniq -d
```

Output:

```text
Apple
Banana
```

---

# 12. Display Only Unique Lines (`-u`)

```bash
sort fruits.txt | uniq -u
```

Output:

```text
Orange
```

---

# Part 3 – The `wc` Command

---

# 13. What is `wc`?

The `wc` (**word count**) command counts:

- Lines
- Words
- Bytes
- Characters

---

## Syntax

```bash
wc [OPTIONS] FILE
```

---

## Example

```bash
wc notes.txt
```

Output:

```text
15 120 860 notes.txt
```

Meaning:

```text
15 Lines
120 Words
860 Bytes
```

---

# 14. Count Lines (`-l`)

```bash
wc -l notes.txt
```

Output:

```text
15
```

---

# 15. Count Words (`-w`)

```bash
wc -w notes.txt
```

Output:

```text
120
```

---

# 16. Count Characters (`-m`)

```bash
wc -m notes.txt
```

Output:

```text
840
```

---

# 17. Count Bytes (`-c`)

```bash
wc -c notes.txt
```

Output:

```text
860
```

---

# 18. Counting from Pipes

`wc` works with standard input.

Example:

```bash
ls | wc -l
```

Counts the number of files and directories in the current directory.

---

Another example:

```bash
grep error logfile | wc -l
```

Counts the number of lines containing the word **error**.

---

# 19. Combining `sort`, `uniq`, and `wc`

These commands are often used together.

### Count unique usernames

```bash
cut -d: -f1 /etc/passwd | sort | uniq | wc -l
```

---

### Find duplicate IP addresses

```bash
awk '{print $1}' access.log | sort | uniq -c
```

---

### Display the most frequent entries

```bash
sort logfile | uniq -c | sort -nr
```

Sample output:

```text
120 ERROR
45 WARNING
10 INFO
```

---

# 20. Real-World Examples

## Example 1

Sort usernames.

```bash
cut -d: -f1 /etc/passwd | sort
```

---

## Example 2

Count unique users.

```bash
cut -d: -f1 /etc/passwd | sort | uniq | wc -l
```

---

## Example 3

Find duplicate log entries.

```bash
sort application.log | uniq -c
```

---

## Example 4

Display the ten most common IP addresses.

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head
```

---

## Example 5

Count lines containing "ERROR".

```bash
grep ERROR application.log | wc -l
```

---

## Example 6

Sort employees by salary.

```bash
sort -k3 -n employees.txt
```

---

# 21. Common Mistakes

## Using `uniq` Without Sorting

Input:

```text
Apple
Banana
Apple
```

Running:

```bash
uniq file.txt
```

does **not** remove both "Apple" entries because they are not adjacent.

Use:

```bash
sort file.txt | uniq
```

---

## Forgetting `-n` for Numbers

Input:

```text
2
10
100
```

Using:

```bash
sort
```

produces:

```text
10
100
2
```

Use:

```bash
sort -n
```

---

## Confusing Characters and Bytes

- `wc -m` → Characters
- `wc -c` → Bytes

In UTF-8 text, these values may differ because some characters occupy multiple bytes.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `sort file` | Alphabetical sort |
| `sort -r` | Reverse sort |
| `sort -n` | Numeric sort |
| `sort -k2` | Sort by second field |
| `sort -u` | Sort and remove duplicates |
| `uniq` | Remove adjacent duplicates |
| `uniq -c` | Count duplicate lines |
| `uniq -d` | Show only duplicates |
| `uniq -u` | Show only unique lines |
| `wc` | Count lines, words, and bytes |
| `wc -l` | Count lines |
| `wc -w` | Count words |
| `wc -m` | Count characters |
| `wc -c` | Count bytes |

---

# Practice Exercises

## Exercise 1

Create a file containing several names.

Sort them alphabetically.

---

## Exercise 2

Sort a list of numbers in ascending order using numeric sorting.

---

## Exercise 3

Sort a file in reverse order.

---

## Exercise 4

Create a file with duplicate entries.

Use:

```bash
sort | uniq
```

to remove duplicates.

---

## Exercise 5

Use:

```bash
uniq -c
```

to count repeated entries.

---

## Exercise 6

Count:

- Lines
- Words
- Characters

in a text file using `wc`.

---

## Exercise 7

Display the number of files in the current directory using:

```bash
ls | wc -l
```

---

## Exercise 8

Find the ten most common words in a text file by combining `tr`, `sort`, `uniq`, `sort -nr`, and `head`.

---

# Summary

After completing this section, you should be able to:

- Sort text alphabetically, numerically, and by specific fields using `sort`.
- Remove and count duplicate lines using `uniq`.
- Count lines, words, characters, and bytes using `wc`.
- Combine `sort`, `uniq`, and `wc` with other text-processing commands.
- Analyze logs, reports, and structured data efficiently using command pipelines.