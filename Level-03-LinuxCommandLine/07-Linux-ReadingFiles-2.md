# Linux Reading Files Commands (Part 2)

> **Level:** Beginner  
> **Topic:** Reading Files Commands (Part 2)  
> **Goal:** Learn how to read specific portions of files, display line numbers, reverse file contents, and identify file information using Linux file reading commands.

---

# 1. Introduction

When working with large files, displaying the entire file is often unnecessary.

Linux provides commands to:

- View the beginning of a file
- View the end of a file
- Monitor growing log files
- Display line numbers
- Read files in reverse order

In this lesson, you'll learn:

- `head`
- `tail`
- `nl`
- `tac`

---

# 2. head

The **`head`** command displays the first few lines of a file.

By default, it displays the first **10 lines**.

---

## Syntax

```bash
head filename
```

---

## Example

```bash
head notes.txt
```

Output:

```text
Linux Basics
Linux Commands
Linux Files
Linux Permissions
...
```

Only the first ten lines are displayed.

---

## Display Specific Number of Lines

Use the `-n` option.

```bash
head -n 5 notes.txt
```

Output:

```text
Linux Basics
Linux Commands
Linux Files
Linux Permissions
Linux Processes
```

---

## Alternative Syntax

```bash
head -5 notes.txt
```

Produces the same result.

---

## Why Use `head`?

- Quickly inspect a file.
- Check file headers.
- Verify the beginning of log files.
- Preview configuration files.

---

# 3. tail

The **`tail`** command displays the last few lines of a file.

Like `head`, it displays **10 lines by default**.

---

## Syntax

```bash
tail filename
```

---

## Example

```bash
tail notes.txt
```

Output:

```text
Chapter 8
Chapter 9
Chapter 10
```

---

## Display Specific Number of Lines

```bash
tail -n 5 notes.txt
```

Output:

```text
Chapter 6
Chapter 7
Chapter 8
Chapter 9
Chapter 10
```

---

## Monitor a File in Real Time

One of the most useful options is `-f`.

```bash
tail -f system.log
```

As new lines are added to the file, they appear immediately.

Example:

```text
User logged in
Network connected
Backup completed
```

Stop monitoring with:

```text
Ctrl + C
```

---

## Follow the Last 20 Lines

```bash
tail -n 20 -f system.log
```

Displays the last 20 lines and continues monitoring the file.

---

## Common Uses

- Monitor log files.
- Watch server activity.
- Debug applications.
- Observe system events.

---

# 4. nl

The **`nl`** command displays a file with numbered lines.

Unlike `cat -n`, `nl` provides better control over line numbering.

---

## Syntax

```bash
nl filename
```

---

## Example

```bash
nl notes.txt
```

Output:

```text
1  Linux
2  Commands
3  Shell
4  Filesystem
```

---

## Number Non-Empty Lines

By default, blank lines are ignored.

Example:

```text
Linux

Commands
```

Output:

```text
1 Linux

2 Commands
```

---

## Change Number Format

Example:

```bash
nl -n rz notes.txt
```

Output:

```text
000001 Linux
000002 Commands
```

---

## Why Use `nl`?

- Reference line numbers.
- Review source code.
- Debug scripts.
- Prepare documentation.

---

# 5. tac

The **`tac`** command displays a file in **reverse line order**.

Unlike `cat`, which starts from the beginning, `tac` starts from the last line.

---

## Syntax

```bash
tac filename
```

---

## Example

File:

```text
Line One
Line Two
Line Three
```

Command:

```bash
tac notes.txt
```

Output:

```text
Line Three
Line Two
Line One
```

---

## Why Use `tac`?

Useful when:

- Reading logs from newest to oldest.
- Viewing recent entries first.
- Reviewing output in reverse order.

---

# 6. Comparison of Commands

| Command | Purpose |
|----------|---------|
| `head` | Display beginning of file |
| `tail` | Display end of file |
| `tail -f` | Monitor file changes |
| `nl` | Display numbered lines |
| `tac` | Display lines in reverse order |

---

# 7. Real-World Examples

## Example 1

View the beginning of a configuration file.

```bash
head /etc/passwd
```

---

## Example 2

Monitor a web server log.

```bash
tail -f /var/log/apache2/access.log
```

---

## Example 3

Display the last five lines of a log.

```bash
tail -n 5 system.log
```

---

## Example 4

Number the lines of a shell script.

```bash
nl backup.sh
```

---

## Example 5

Display a log file in reverse order.

```bash
tac system.log
```

---

# 8. Common Mistakes

## Confusing `head` and `tail`

```bash
head file.txt
```

Displays the beginning.

```bash
tail file.txt
```

Displays the end.

---

## Forgetting to Exit `tail -f`

The command continues running until interrupted.

Stop it using:

```text
Ctrl + C
```

---

## Using `cat` Instead of `head`

For a large file:

```bash
cat huge.log
```

is inefficient.

Instead:

```bash
head huge.log
```

or

```bash
tail huge.log
```

---

## Expecting `tac` to Reverse Characters

`tac` reverses **lines**, not individual characters.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `head file` | Display first 10 lines |
| `head -n 5 file` | Display first 5 lines |
| `tail file` | Display last 10 lines |
| `tail -n 20 file` | Display last 20 lines |
| `tail -f file` | Monitor file updates |
| `nl file` | Number lines |
| `tac file` | Display file in reverse |

---

# Practice Exercises

## Exercise 1

Create a file containing at least 20 lines.

Display the first:

- 5 lines
- 10 lines

using `head`.

---

## Exercise 2

Display the last:

- 5 lines
- 10 lines

using `tail`.

---

## Exercise 3

Open one terminal and monitor a file using:

```bash
tail -f notes.txt
```

In another terminal, append new lines to the file and observe the output.

---

## Exercise 4

Display line numbers using:

```bash
nl notes.txt
```

---

## Exercise 5

Display the contents of the file in reverse order using:

```bash
tac notes.txt
```

---

# Summary

After completing this section, you should be able to:

- Display the beginning of a file using `head`.
- Display the end of a file using `tail`.
- Monitor files in real time using `tail -f`.
- Display numbered lines using `nl`.
- Read files in reverse order using `tac`.
- Choose the appropriate command for efficiently viewing large files.