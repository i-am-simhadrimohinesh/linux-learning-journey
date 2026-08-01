# Linux Input / Output Concepts (Part 5)

> **Level:** Beginner  
> **Topic:** Command Substitution and Process Substitution
> **Goal:** Learn how to use command substitution to embed the output of commands into other commands and understand process substitution for comparing or processing command outputs without temporary files.

---

# 1. Introduction

Linux shells allow commands to work together in powerful ways.

In the previous sections, you learned how to:

- Redirect input and output.
- Connect commands using pipes.
- Use `tee` and `xargs`.

This section introduces two advanced shell features:

- **Command Substitution** (`$(...)`)
- **Process Substitution** (`<(...)` and `>(...)`)

These features allow commands to become inputs to other commands, making scripts cleaner and more efficient.

---

# Part 1 – Command Substitution

---

# 2. What is Command Substitution?

**Command substitution** executes a command and replaces the command itself with its output.

Instead of manually typing the result of a command, the shell runs it automatically.

---

## Syntax

Modern syntax:

```bash
$(command)
```

Legacy syntax:

```bash
`command`
```

The modern `$(...)` syntax is recommended because it is easier to read and supports nesting.

---

# 3. How Command Substitution Works

Suppose you run:

```bash
echo $(date)
```

The shell performs these steps:

1. Execute `date`.
2. Capture its output.
3. Replace `$(date)` with that output.
4. Execute the final command.

Example:

```bash
echo $(date)
```

Output:

```text
Mon Jul 28 14:30:21 UTC 2026
```

Internally:

```text
date
 │
 ▼
Mon Jul 28 14:30:21 UTC 2026
 │
 ▼
echo
 │
 ▼
Terminal
```

---

# 4. Basic Examples

## Example 1

Display today's date.

```bash
echo $(date)
```

---

## Example 2

Display your username.

```bash
echo $(whoami)
```

Output:

```text
student
```

---

## Example 3

Display the current directory.

```bash
echo Current Directory: $(pwd)
```

Example output:

```text
Current Directory: /home/student
```

---

## Example 4

Count files in the current directory.

```bash
echo "Total files: $(ls | wc -l)"
```

Example output:

```text
Total files: 18
```

---

# 5. Using Command Substitution with Variables

Command substitution is commonly used to assign command output to variables.

Example:

```bash
TODAY=$(date)
```

Display the variable:

```bash
echo "$TODAY"
```

Output:

```text
Mon Jul 28 14:30:21 UTC 2026
```

---

Another example:

```bash
USER_NAME=$(whoami)

echo "Welcome $USER_NAME"
```

---

# 6. Nested Command Substitution

Command substitution can be nested.

Example:

```bash
echo $(basename $(pwd))
```

Suppose:

```text
/home/student/Documents
```

Output:

```text
Documents
```

Explanation:

1. `pwd` returns the current directory.
2. `basename` extracts the last directory name.
3. `echo` prints the result.

---

# 7. Legacy Backticks

Older shell scripts often use backticks.

Example:

```bash
echo `date`
```

Although valid, this syntax has limitations.

---

## Why Prefer `$(...)`?

Consider:

```bash
echo $(echo $(date))
```

This is easy to read.

The equivalent using backticks is much harder to understand:

```bash
echo `echo \`date\``
```

For this reason, modern shell scripts almost always use `$(...)`.

---

# Part 2 – Process Substitution

---

# 8. What is Process Substitution?

**Process substitution** allows the output of a command to be treated as if it were a file.

This is useful for commands that expect filenames as arguments.

Syntax:

```bash
<(command)
```

or

```bash
>(command)
```

The most common form is `<(...)`.

---

# 9. Why Use Process Substitution?

Some commands cannot read directly from pipes.

Example:

```bash
diff file1 file2
```

The `diff` command expects **files**, not piped input.

Instead of creating temporary files, process substitution provides virtual files.

---

# 10. Basic Example

Compare two directory listings.

```bash
diff <(ls dir1) <(ls dir2)
```

Explanation:

```text
ls dir1
      │
      ▼
Virtual File
      │
      ▼
      diff
      ▲
      │
Virtual File
      ▲
      │
ls dir2
```

No temporary files are created.

---

# 11. Another Example

Compare sorted files.

```bash
diff <(sort names1.txt) <(sort names2.txt)
```

Even if the files are in different orders, `diff` compares the sorted output.

---

# 12. Viewing Process Substitution

Internally, the shell creates temporary file descriptors.

Example:

```bash
<(ls)
```

might become something similar to:

```text
/dev/fd/63
```

These are temporary and managed automatically by the shell.

---

# 13. Using `>(command)`

The `>(...)` form sends output to another command.

Example:

```bash
echo "Hello Linux" > >(cat)
```

Flow:

```text
echo
 │
 ▼
Process Substitution
 │
 ▼
cat
 │
 ▼
Terminal
```

This form is less commonly used but can be useful in advanced shell scripting.

---

# 14. Command Substitution vs Process Substitution

| Command Substitution | Process Substitution |
|----------------------|----------------------|
| Replaces a command with its output | Treats command output as a file |
| Syntax: `$(...)` | Syntax: `<(...)` or `>(...)` |
| Produces text | Produces a file-like stream |
| Often used with `echo` or variables | Often used with `diff`, `comm`, `paste`, etc. |

---

# 15. Real-World Examples

## Example 1

Print today's date.

```bash
echo $(date)
```

---

## Example 2

Store the current directory in a variable.

```bash
CURRENT=$(pwd)
```

---

## Example 3

Display the current user.

```bash
echo "Logged in as: $(whoami)"
```

---

## Example 4

Compare two directory contents.

```bash
diff <(ls folder1) <(ls folder2)
```

---

## Example 5

Compare sorted versions of two files.

```bash
diff <(sort file1.txt) <(sort file2.txt)
```

---

# 16. Common Mistakes

## Forgetting the Dollar Sign

Incorrect:

```bash
echo (date)
```

Correct:

```bash
echo $(date)
```

---

## Using Backticks in Complex Commands

Backticks become difficult to read when nested.

Prefer:

```bash
$(...)
```

---

## Confusing Pipes with Process Substitution

Incorrect:

```bash
diff ls dir1 | ls dir2
```

Correct:

```bash
diff <(ls dir1) <(ls dir2)
```

---

## Assuming Process Substitution Creates Permanent Files

The shell creates temporary file descriptors.

They disappear automatically after the command finishes.

---

# Quick Reference

| Syntax | Purpose |
|---------|---------|
| `$(command)` | Command substitution |
| `` `command` `` | Legacy command substitution |
| `<(command)` | Process substitution (input) |
| `>(command)` | Process substitution (output) |

---

# Practice Exercises

## Exercise 1

Display the current date using command substitution.

```bash
echo $(date)
```

---

## Exercise 2

Store your username in a variable.

```bash
USER_NAME=$(whoami)

echo "$USER_NAME"
```

---

## Exercise 3

Print the current directory inside a sentence.

```bash
echo "Current Directory: $(pwd)"
```

---

## Exercise 4

Compare two directories using process substitution.

```bash
diff <(ls dir1) <(ls dir2)
```

(Create two test directories with different files if needed.)

---

## Exercise 5

Create two text files with the same words in different orders.

Use:

```bash
diff <(sort file1.txt) <(sort file2.txt)
```

Observe how sorting affects the comparison.

---

# Summary

After completing this section, you should be able to:

- Explain what command substitution is and how it works.
- Use `$(...)` to embed command output inside other commands.
- Assign command output to shell variables.
- Understand why `$(...)` is preferred over legacy backticks.
- Explain the concept of process substitution.
- Use `<(...)` to provide command output as file-like input to other commands.
- Distinguish between command substitution, process substitution, pipes, and redirection.