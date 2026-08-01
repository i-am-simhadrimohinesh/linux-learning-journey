# Linux Text Processing Commands (Part 8)

> **Level:** Beginner  
> **Topic:** Compressed Log Processing (`zgrep`, `zcat`)
> **Goal:** Learn how to view, search, and analyze compressed log files without manually decompressing them.

---

# 1. Introduction

Linux systems often compress older log files to save disk space.

Instead of:

```text
syslog
```

you may find:

```text
syslog.1.gz
```

or

```text
auth.log.2.gz
```

These files use the **gzip** compression format (`.gz`).

Normally, you would need to decompress them before reading them.

Linux provides special commands that allow you to work directly with compressed files:

- **`zcat`** → View compressed files.
- **`zgrep`** → Search compressed files.
- **`zless`** → Read compressed files interactively.
- **`zmore`** → Display compressed files page by page.

In this section, we focus on **`zcat`** and **`zgrep`**, which are commonly used for log analysis.

---

# 2. Why Compressed Logs?

Log files can grow very quickly.

Examples:

- Web server logs
- Database logs
- Authentication logs
- System logs

Instead of deleting old logs, Linux often compresses them.

Example:

```text
/var/log
│
├── syslog
├── syslog.1
├── syslog.2.gz
├── syslog.3.gz
├── auth.log
├── auth.log.1
├── auth.log.2.gz
```

Compressed logs:

- Save disk space.
- Preserve historical data.
- Allow administrators to investigate past events.

---

# Part 1 – The `zcat` Command

---

# 3. What is `zcat`?

The **`zcat`** command displays the contents of a compressed file without extracting it.

Think of it as:

```text
cat
```

for **`.gz`** files.

---

## Syntax

```bash
zcat FILE.gz
```

---

# 4. Viewing a Compressed File

Suppose:

```text
system.log.gz
```

Run:

```bash
zcat system.log.gz
```

Output:

```text
Aug 1 Server started

Aug 1 User login

Aug 1 Service restarted
```

The compressed file remains unchanged.

---

# 5. Viewing with Other Commands

Since `zcat` writes to **standard output**, it can be combined with other commands.

Example:

```bash
zcat system.log.gz | head
```

Display only the first ten lines.

---

Display the last ten lines.

```bash
zcat system.log.gz | tail
```

---

Count lines.

```bash
zcat system.log.gz | wc -l
```

---

# Part 2 – The `zgrep` Command

---

# 6. What is `zgrep`?

The **`zgrep`** command searches compressed files without extracting them.

It works similarly to:

```bash
grep
```

but reads `.gz` files directly.

---

## Syntax

```bash
zgrep PATTERN FILE.gz
```

---

# 7. Basic Search

Search for the word:

```text
ERROR
```

Run:

```bash
zgrep ERROR application.log.gz
```

Output:

```text
ERROR Database connection failed

ERROR Configuration missing
```

---

# 8. Ignore Case

```bash
zgrep -i error application.log.gz
```

Matches:

```text
ERROR

Error

error
```

---

# 9. Count Matches

Display the number of matching lines.

```bash
zgrep -c ERROR application.log.gz
```

Output:

```text
27
```

---

# 10. Show Line Numbers

```bash
zgrep -n ERROR application.log.gz
```

Output:

```text
45:ERROR Database connection failed

102:ERROR File not found
```

---

# 11. Search Multiple Files

```bash
zgrep ERROR *.gz
```

Searches every compressed log in the current directory.

---

# Part 3 – Combining with Other Commands

---

# 12. Using Pipes

Display only the first few matching lines.

```bash
zgrep ERROR application.log.gz | head
```

---

Display unique errors.

```bash
zgrep ERROR application.log.gz | sort | uniq
```

---

Count unique errors.

```bash
zgrep ERROR application.log.gz | sort | uniq -c
```

---

Find the most common errors.

```bash
zgrep ERROR application.log.gz | sort | uniq -c | sort -nr
```

---

# 13. Extracting Fields

Suppose a compressed access log contains:

```text
192.168.1.10 GET /index.html

192.168.1.11 POST /login
```

Extract IP addresses.

```bash
zcat access.log.gz | awk '{print $1}'
```

---

Extract URLs.

```bash
zcat access.log.gz | awk '{print $3}'
```

---

Count unique IP addresses.

```bash
zcat access.log.gz | awk '{print $1}' | sort | uniq -c
```

---

# Part 4 – Practical Examples

---

# 14. Analyze Old Authentication Logs

Search failed SSH logins.

```bash
zgrep "Failed password" auth.log.2.gz
```

---

Count failed logins.

```bash
zgrep "Failed password" auth.log.2.gz | wc -l
```

---

Display usernames.

```bash
zgrep "Failed password" auth.log.2.gz | awk '{print $9}'
```

---

# 15. Analyze Old Apache Logs

Display visitor IP addresses.

```bash
zcat access.log.1.gz | awk '{print $1}'
```

---

Display top visitors.

```bash
zcat access.log.1.gz | awk '{print $1}' | sort | uniq -c | sort -nr | head
```

---

Display requested pages.

```bash
zcat access.log.1.gz | awk '{print $7}'
```

---

# 16. Analyze Compressed System Logs

Display boot messages.

```bash
zgrep boot syslog.2.gz
```

---

Search kernel errors.

```bash
zgrep kernel syslog.2.gz
```

---

Display service restarts.

```bash
zgrep systemd syslog.2.gz
```

---

# 17. Comparing Normal and Compressed Commands

| Normal File | Compressed File |
|-------------|-----------------|
| `cat` | `zcat` |
| `grep` | `zgrep` |
| `less` | `zless` |
| `more` | `zmore` |

---

# 18. Common Mistakes

## Using `cat` on a Compressed File

Incorrect:

```bash
cat logfile.gz
```

Output appears as unreadable binary data.

Correct:

```bash
zcat logfile.gz
```

---

## Extracting Before Searching

Incorrect:

```bash
gunzip logfile.gz

grep ERROR logfile
```

Better:

```bash
zgrep ERROR logfile.gz
```

---

## Forgetting Quotes Around Patterns

Incorrect:

```bash
zgrep Failed password auth.log.gz
```

Correct:

```bash
zgrep "Failed password" auth.log.gz
```

---

## Assuming Only `zgrep` Exists

There are several compressed-file utilities:

- `zcat`
- `zgrep`
- `zless`
- `zmore`

---

# 19. Useful Pipelines

Display compressed logs.

```bash
zcat logfile.gz
```

---

Search errors.

```bash
zgrep ERROR logfile.gz
```

---

Count errors.

```bash
zgrep ERROR logfile.gz | wc -l
```

---

Display top IP addresses.

```bash
zcat access.log.gz | awk '{print $1}' | sort | uniq -c | sort -nr | head
```

---

Count unique visitors.

```bash
zcat access.log.gz | awk '{print $1}' | sort | uniq | wc -l
```

---

Search authentication failures.

```bash
zgrep "Failed password" auth.log.gz
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `zcat file.gz` | Display compressed file |
| `zgrep ERROR file.gz` | Search compressed file |
| `zgrep -i` | Ignore case |
| `zgrep -c` | Count matches |
| `zgrep -n` | Show line numbers |
| `zcat file.gz \| head` | First lines |
| `zcat file.gz \| tail` | Last lines |
| `zcat file.gz \| wc -l` | Count lines |
| `zcat file.gz \| awk '{print $1}'` | Extract first field |

---

# Practice Exercises

## Exercise 1

Display the contents of a compressed log file using `zcat`.

---

## Exercise 2

Search for all lines containing **ERROR** in a compressed log.

---

## Exercise 3

Count the number of failed SSH login attempts in a compressed authentication log.

---

## Exercise 4

Extract all IP addresses from a compressed web server log.

---

## Exercise 5

Display the top ten IP addresses generating requests.

---

## Exercise 6

Count the number of unique visitors in a compressed access log.

---

## Exercise 7

Compare the output of:

```bash
cat logfile.gz
```

and

```bash
zcat logfile.gz
```

to understand why compressed-file utilities are required.

---

# Summary

After completing this section, you should be able to:

- Understand why Linux compresses old log files.
- View compressed log files using `zcat`.
- Search compressed files using `zgrep`.
- Combine `zcat` and `zgrep` with commands such as `awk`, `sort`, `uniq`, and `wc`.
- Analyze historical logs without decompressing them.
- Use efficient command pipelines for compressed log analysis.