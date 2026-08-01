# Linux Text Processing Commands (Part 4)

> **Level:** Beginner  
> **Topic:** `cut`, `paste`, and `join`
> **Goal:** Learn how to extract columns, merge files, and combine related data using the `cut`, `paste`, and `join` commands.

---

# 1. Introduction

Many Linux files are structured into **columns** separated by spaces, tabs, commas, or colons.

Examples include:

- CSV files
- `/etc/passwd`
- Log files
- Reports
- Database exports

Linux provides three useful commands for working with structured text:

- **`cut`** → Extract specific columns or characters.
- **`paste`** → Merge files side by side.
- **`join`** → Combine related records from multiple files.

These commands are widely used in shell scripting and data processing.

---

# Part 1 – The `cut` Command

---

# 2. What is `cut`?

The `cut` command extracts selected portions of each line from a file.

You can extract:

- Fields
- Characters
- Bytes

---

## Syntax

```bash
cut [OPTIONS] FILE
```

---

# 3. Extract Fields (`-f`)

Suppose we have:

```text
employees.txt
```

Contents:

```text
John:Sales:5000
Alice:HR:4500
David:IT:6000
```

The fields are separated by `:`.

Extract the first field:

```bash
cut -d: -f1 employees.txt
```

Output:

```text
John
Alice
David
```

---

# 4. Specify Delimiter (`-d`)

The `-d` option tells `cut` which character separates fields.

Syntax:

```bash
cut -dDELIMITER -fFIELDS FILE
```

Example:

```bash
cut -d: -f2 employees.txt
```

Output:

```text
Sales
HR
IT
```

---

# 5. Extract Multiple Fields

Display the first and third fields.

```bash
cut -d: -f1,3 employees.txt
```

Output:

```text
John:5000
Alice:4500
David:6000
```

---

Display a range of fields.

```bash
cut -d: -f2-3 employees.txt
```

Output:

```text
Sales:5000
HR:4500
IT:6000
```

---

# 6. Character Extraction (`-c`)

Extract characters based on their position.

Suppose:

```text
LinuxAdministration
```

Run:

```bash
cut -c1-5 file.txt
```

Output:

```text
Linux
```

---

Extract multiple positions.

```bash
cut -c1,3,5 file.txt
```

---

# 7. Byte Extraction (`-b`)

Extract bytes instead of characters.

```bash
cut -b1-8 file.txt
```

For ASCII text, `-b` and `-c` usually produce the same result.

For UTF-8 text containing multibyte characters, they may differ.

---

# 8. Practical Examples

## Example 1

Display usernames.

```bash
cut -d: -f1 /etc/passwd
```

---

## Example 2

Display user IDs.

```bash
cut -d: -f3 /etc/passwd
```

---

## Example 3

Extract the first column from a CSV file.

```bash
cut -d, -f1 students.csv
```

---

## Example 4

Display usernames and home directories.

```bash
cut -d: -f1,6 /etc/passwd
```

---

# Part 2 – The `paste` Command

---

# 9. What is `paste`?

The `paste` command combines lines from multiple files horizontally.

Instead of placing one file below another, `paste` places them side by side.

---

## Syntax

```bash
paste FILE1 FILE2
```

---

Suppose:

```text
names.txt
```

```text
John
Alice
David
```

and

```text
departments.txt
```

```text
Sales
HR
IT
```

Run:

```bash
paste names.txt departments.txt
```

Output:

```text
John    Sales
Alice   HR
David   IT
```

The default delimiter is a **tab**.

---

# 10. Custom Delimiters (`-d`)

Use another separator.

Example:

```bash
paste -d, names.txt departments.txt
```

Output:

```text
John,Sales
Alice,HR
David,IT
```

---

Another example:

```bash
paste -d: names.txt departments.txt
```

Output:

```text
John:Sales
Alice:HR
David:IT
```

---

# 11. Serial Mode (`-s`)

Normally, `paste` merges files line by line.

Serial mode merges all lines from one file into a single line.

Example:

```bash
paste -s names.txt
```

Output:

```text
John    Alice    David
```

---

# 12. Practical Examples

Combine names and salaries.

```bash
paste names.txt salary.txt
```

---

Create a CSV report.

```bash
paste -d, names.txt salary.txt
```

Output:

```text
John,5000
Alice,4500
David,6000
```

---

# Part 3 – The `join` Command

---

# 13. What is `join`?

The `join` command combines two files based on a common field.

It works similarly to a **database JOIN**.

---

## Syntax

```bash
join FILE1 FILE2
```

---

# 14. Requirements

Before using `join`:

- Both files **must be sorted**.
- The join field is the **first field** by default.

---

Suppose:

**employees.txt**

```text
100 John
101 Alice
102 David
```

**departments.txt**

```text
100 Sales
101 HR
102 IT
```

Run:

```bash
join employees.txt departments.txt
```

Output:

```text
100 John Sales
101 Alice HR
102 David IT
```

---

# 15. Joining on Different Fields

If the join field is not the first field, use:

```bash
-1
```

for the first file.

```bash
-2
```

for the second file.

Example:

```bash
join -1 2 -2 3 file1 file2
```

---

# 16. Custom Delimiters (`-t`)

Suppose:

```text
100:John
101:Alice
```

Use:

```bash
join -t: file1 file2
```

---

# 17. Practical Examples

Join usernames with departments.

```bash
join users.txt departments.txt
```

---

Join employee IDs with salaries.

```bash
join employee_id.txt salary.txt
```

---

Join CSV files.

```bash
join -t, file1.csv file2.csv
```

---

# 18. Real-World Examples

## Example 1

Display usernames.

```bash
cut -d: -f1 /etc/passwd
```

---

## Example 2

Extract usernames and shells.

```bash
cut -d: -f1,7 /etc/passwd
```

---

## Example 3

Merge two reports.

```bash
paste report1.txt report2.txt
```

---

## Example 4

Create a comma-separated report.

```bash
paste -d, names.txt marks.txt
```

---

## Example 5

Join employee records.

```bash
join employees.txt departments.txt
```

---

# 19. Comparison

| Command | Purpose |
|----------|---------|
| `cut` | Extract columns |
| `paste` | Merge files side by side |
| `join` | Combine related records using a common field |

---

# 20. Common Mistakes

## Forgetting the Delimiter

Incorrect:

```bash
cut -f1 file.txt
```

Correct:

```bash
cut -d: -f1 file.txt
```

---

## Using `join` on Unsorted Files

`join` expects sorted input.

Incorrect:

```text
102 David
100 John
101 Alice
```

Correct:

```bash
sort file.txt
```

before using `join`.

---

## Expecting `paste` to Match Records

`paste` simply combines lines by position.

It does **not** compare field values.

For matching related records, use `join`.

---

## Confusing `cut` with `awk`

- `cut` extracts fixed fields.
- `awk` can perform calculations, conditions, and formatting.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `cut -d: -f1` | Extract first field |
| `cut -d: -f1,3` | Extract multiple fields |
| `cut -c1-5` | Extract characters |
| `cut -b1-8` | Extract bytes |
| `paste file1 file2` | Merge files |
| `paste -d, file1 file2` | Merge with comma |
| `paste -s file` | Merge lines into one |
| `join file1 file2` | Join two sorted files |
| `join -t:` | Use custom delimiter |

---

# Practice Exercises

## Exercise 1

Extract usernames from:

```text
/etc/passwd
```

---

## Exercise 2

Display usernames and home directories.

---

## Exercise 3

Extract the first column from a CSV file.

---

## Exercise 4

Merge two files containing names and departments using `paste`.

---

## Exercise 5

Create a comma-separated report using `paste -d,`.

---

## Exercise 6

Create two sorted files containing employee IDs and department names.

Use `join` to combine them.

---

## Exercise 7

Experiment with `cut`, `paste`, and `join` on your own sample data to understand how each command processes structured text.

---

# Summary

After completing this section, you should be able to:

- Extract fields, characters, and bytes using `cut`.
- Specify custom delimiters and select multiple fields.
- Merge files horizontally using `paste`.
- Use custom delimiters and serial mode with `paste`.
- Combine related records from sorted files using `join`.
- Understand the differences between `cut`, `paste`, and `join`.
- Apply these commands to CSV files, system files, reports, and other structured text.