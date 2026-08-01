# Linux Text Processing Commands (Part 3)

> **Level:** Beginner  
> **Topic:** `awk` (Pattern Scanning and Processing Language)
> **Goal:** Learn how to use `awk` to process structured text, extract fields, filter records, generate reports, and perform data analysis.

---

# 1. Introduction

The **awk** command is one of the most powerful text-processing tools available in Linux.

Unlike `grep`, which searches for matching lines, or `sed`, which edits text, **awk understands the structure of text**.

It treats each line as a **record** and each word (or column) as a **field**, making it ideal for:

- Processing tables
- Reading CSV files
- Parsing log files
- Extracting columns
- Generating reports
- Performing calculations

---

# 2. How awk Works

`awk` reads input **one record (line) at a time**.

Each line is automatically divided into **fields**.

```text
Input File
     │
     ▼
    awk
     │
     ▼
Process Records
     │
     ▼
Formatted Output
```

---

# 3. Syntax

```bash
awk 'pattern { action }' file
```

The syntax has two parts:

| Part | Purpose |
|------|---------|
| Pattern | Select which records to process |
| Action | Operation performed on matching records |

---

## Example

```bash
awk '{print $1}' file.txt
```

Prints the first field from every line.

---

# 4. Records and Fields

Consider the file:

```text
employees.txt
```

Contents:

```text
John Sales 5000

Alice HR 4500

David IT 6000
```

Each line is a **record**.

Each word is a **field**.

```text
John   Sales   5000
 │       │        │
$1      $2       $3
```

---

# 5. Built-in Variables

`awk` provides several useful built-in variables.

| Variable | Meaning |
|----------|---------|
| `$1` | First field |
| `$2` | Second field |
| `$3` | Third field |
| `$NF` | Last field |
| `NR` | Current record number |
| `NF` | Number of fields in the current record |

---

# 6. Printing Fields

Print the first field.

```bash
awk '{print $1}' employees.txt
```

Output:

```text
John

Alice

David
```

---

Print the second field.

```bash
awk '{print $2}' employees.txt
```

Output:

```text
Sales

HR

IT
```

---

Print multiple fields.

```bash
awk '{print $1, $3}' employees.txt
```

Output:

```text
John 5000

Alice 4500

David 6000
```

---

# 7. Printing the Entire Record

Use:

```bash
awk '{print $0}' employees.txt
```

`$0` represents the entire current line.

Output:

```text
John Sales 5000

Alice HR 4500

David IT 6000
```

---

# 8. Record Number (`NR`)

Display line numbers.

```bash
awk '{print NR, $0}' employees.txt
```

Output:

```text
1 John Sales 5000

2 Alice HR 4500

3 David IT 6000
```

---

# 9. Number of Fields (`NF`)

Display how many fields each record contains.

```bash
awk '{print NF}' employees.txt
```

Output:

```text
3

3

3
```

---

Display the last field.

```bash
awk '{print $NF}' employees.txt
```

Output:

```text
5000

4500

6000
```

---

# 10. Field Separators

By default, `awk` uses **spaces and tabs** as field separators.

For other delimiters, use `-F`.

---

## Example: `/etc/passwd`

Each line is separated by a colon (`:`).

```text
root:x:0:0:root:/root:/bin/bash
```

Extract usernames.

```bash
awk -F: '{print $1}' /etc/passwd
```

Output:

```text
root

daemon

bin
```

---

Extract home directories.

```bash
awk -F: '{print $6}' /etc/passwd
```

---

# 11. Using Conditions

Print only matching records.

Display employees earning more than 5000.

```bash
awk '$3 > 5000' employees.txt
```

Output:

```text
David IT 6000
```

---

Print only the names.

```bash
awk '$3 > 5000 {print $1}' employees.txt
```

Output:

```text
David
```

---

# 12. String Comparisons

Display only the IT department.

```bash
awk '$2=="IT"' employees.txt
```

Output:

```text
David IT 6000
```

---

Multiple conditions.

```bash
awk '$2=="Sales" || $2=="IT"' employees.txt
```

---

# 13. BEGIN Block

The **BEGIN** block runs **before** processing any records.

Example:

```bash
awk 'BEGIN {print "Employee Report"} {print $1}' employees.txt
```

Output:

```text
Employee Report

John

Alice

David
```

---

# 14. END Block

The **END** block runs **after** all records have been processed.

Example:

```bash
awk '{print $1} END {print "End of Report"}' employees.txt
```

Output:

```text
John

Alice

David

End of Report
```

---

# 15. Arithmetic Operations

Print salaries with a bonus.

```bash
awk '{print $1, $3+500}' employees.txt
```

Output:

```text
John 5500

Alice 5000

David 6500
```

---

Calculate total salary.

```bash
awk '{sum += $3} END {print sum}' employees.txt
```

Output:

```text
15500
```

---

Calculate average salary.

```bash
awk '{sum += $3} END {print sum/NR}' employees.txt
```

Output:

```text
5166.67
```

---

# 16. Formatting Output

Use `printf` inside `awk`.

```bash
awk '{printf "%-10s %8d\n", $1, $3}' employees.txt
```

Output:

```text
John          5000

Alice         4500

David         6000
```

---

# 17. Real-World Examples

## Example 1

Display usernames.

```bash
awk -F: '{print $1}' /etc/passwd
```

---

## Example 2

Display shell information.

```bash
awk -F: '{print $1,$7}' /etc/passwd
```

---

## Example 3

Display running process names.

```bash
ps aux | awk '{print $11}'
```

---

## Example 4

Display disk usage.

```bash
df -h | awk '{print $1,$5}'
```

---

## Example 5

Display failed SSH login attempts.

```bash
grep "Failed password" /var/log/auth.log | awk '{print $9}'
```

---

## Example 6

Generate a salary report.

```bash
awk '{printf "%s earns %d\n",$1,$3}' employees.txt
```

---

# 18. Common Mistakes

## Forgetting Quotes

Incorrect:

```bash
awk {print $1} file
```

Correct:

```bash
awk '{print $1}' file
```

---

## Wrong Field Separator

Using:

```bash
awk '{print $1}' /etc/passwd
```

prints the entire line because `/etc/passwd` uses `:`.

Correct:

```bash
awk -F: '{print $1}' /etc/passwd
```

---

## Mixing Numeric and String Comparisons

Numeric:

```bash
$3 > 5000
```

String:

```bash
$2=="IT"
```

---

## Assuming Every Line Has Equal Fields

Some files have missing fields.

Use:

```bash
NF
```

to determine the number of fields before accessing them.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `awk '{print $1}'` | Print first field |
| `awk '{print $0}'` | Print entire line |
| `awk '{print NR,$0}'` | Show line numbers |
| `awk '{print NF}'` | Show number of fields |
| `awk '{print $NF}'` | Print last field |
| `awk -F:` | Use `:` as field separator |
| `awk 'BEGIN{...}'` | Execute before processing |
| `awk 'END{...}'` | Execute after processing |
| `awk '$3>100'` | Filter numeric values |
| `awk '$2=="IT"'` | Filter text values |

---

# Practice Exercises

## Exercise 1

Print only the usernames from:

```text
/etc/passwd
```

---

## Exercise 2

Display the first and last fields of a file.

---

## Exercise 3

Create a file containing employee names and salaries.

Use `awk` to print only employees earning more than **5000**.

---

## Exercise 4

Calculate the total of all salary values.

---

## Exercise 5

Generate a formatted report showing employee names and salaries.

---

## Exercise 6

Display line numbers along with each record.

---

## Exercise 7

Print the last field of every line using:

```bash
$NF
```

---

# Summary

After completing this section, you should be able to:

- Understand records and fields in `awk`.
- Extract specific columns from structured text.
- Use field separators such as `:` for parsing files.
- Filter records using numeric and string conditions.
- Use built-in variables like `NR`, `NF`, and `$NF`.
- Perform calculations and generate reports.
- Format output using `printf`.
- Apply `awk` to real-world tasks such as processing system files, logs, and tabular data.