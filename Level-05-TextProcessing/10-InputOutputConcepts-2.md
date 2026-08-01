# Linux Input / Output Concepts (Part 2)

> **Level:** Beginner  
> **Topic:** Redirection Operators  
> **Goal:** Learn how to redirect input, output, and error streams using Linux redirection operators.

---

# 1. Introduction

Linux commands normally:

- Read input from the keyboard
- Display output on the terminal
- Display errors on the terminal

However, Linux allows us to change where input comes from and where output goes.

This process is called **redirection**.

Redirection is one of the most powerful features of the Linux shell and is heavily used in:

- System administration
- Automation
- Scripting
- Logging
- Data processing

---

# 2. What is Redirection?

Redirection changes the default source or destination of a standard stream.

Normally:

```text
stdin  → Keyboard

stdout → Terminal

stderr → Terminal
```

With redirection:

```text
stdin  → File

stdout → File

stderr → File
```

---

## Example

Normally:

```bash
ls
```

Output appears on the screen.

With redirection:

```bash
ls > files.txt
```

Output goes into:

```text
files.txt
```

instead of the terminal.

---

# 3. Output Redirection (`>`)

The `>` operator redirects **stdout** to a file.

If the file already exists, it is overwritten.

---

## Syntax

```bash
command > file
```

---

## Example

```bash
ls > files.txt
```

Contents of the current directory are saved to:

```text
files.txt
```

---

## View the File

```bash
cat files.txt
```

Example output:

```text
notes.txt
script.sh
Documents
Downloads
```

---

## Overwriting Existing Files

Suppose:

```text
output.txt
```

contains:

```text
Hello
```

Run:

```bash
echo Linux > output.txt
```

Now:

```text
Hello
```

is replaced by:

```text
Linux
```

---

## Important Warning

`>` destroys previous contents.

Always verify before using it on important files.

---

# 4. Append Redirection (`>>`)

The `>>` operator appends output to a file.

Existing contents remain unchanged.

New output is added at the end.

---

## Syntax

```bash
command >> file
```

---

## Example

```bash
echo Linux >> notes.txt
```

---

Suppose:

```text
notes.txt
```

contains:

```text
Line 1
```

After running:

```bash
echo Line 2 >> notes.txt
```

Contents become:

```text
Line 1
Line 2
```

---

## Multiple Appends

```bash
date >> log.txt

whoami >> log.txt

pwd >> log.txt
```

---

# 5. Input Redirection (`<`)

The `<` operator redirects input from a file.

Instead of reading from the keyboard, the command reads from a file.

---

## Syntax

```bash
command < file
```

---

## Example

Create:

```text
names.txt
```

Contents:

```text
Charlie
Alice
Bob
```

Run:

```bash
sort < names.txt
```

Output:

```text
Alice
Bob
Charlie
```

---

## How it Works

```text
names.txt
      │
      ▼
    stdin
      │
      ▼
     sort
      │
      ▼
    stdout
      │
      ▼
   Terminal
```

---

# 6. Error Redirection (`2>`)

The `2>` operator redirects **stderr**.

Remember:

```text
stderr = File Descriptor 2
```

---

## Syntax

```bash
command 2> file
```

---

## Example

```bash
ls missingfile 2> errors.txt
```

Instead of displaying:

```text
No such file or directory
```

on the screen, the error is stored in:

```text
errors.txt
```

---

## View Errors

```bash
cat errors.txt
```

Output:

```text
ls: cannot access 'missingfile': No such file or directory
```

---

# 7. Redirect stdout and stderr Separately

Example:

```bash
find / -name test > results.txt 2> errors.txt
```

---

## What Happens?

Normal output:

```text
results.txt
```

Errors:

```text
errors.txt
```

---

## Visualization

```text
             find
            /    \
           /      \
      stdout      stderr
         │            │
         ▼            ▼
  results.txt   errors.txt
```

---

# 8. Redirect Both stdout and stderr

Sometimes you want everything in one file.

---

## Method 1

```bash
command > output.log 2>&1
```

Example:

```bash
find / -name test > output.log 2>&1
```

---

### Meaning

```text
1 → stdout

2 → stderr

2>&1
```

means:

```text
Send stderr to wherever stdout is currently going.
```

---

## Method 2 (Bash)

```bash
command &> output.log
```

Example:

```bash
find / -name test &> output.log
```

Both outputs go into the same file.

---

# 9. Discarding Output Using `/dev/null`

Sometimes you want to ignore output completely.

Linux provides a special device:

```text
/dev/null
```

Anything written to it disappears.

---

## Ignore stdout

```bash
command > /dev/null
```

Example:

```bash
ls > /dev/null
```

Output is discarded.

---

## Ignore stderr

```bash
command 2> /dev/null
```

Example:

```bash
find / -name test 2> /dev/null
```

Permission errors disappear.

---

## Ignore Everything

```bash
command > /dev/null 2>&1
```

Example:

```bash
find / -name test > /dev/null 2>&1
```

No output appears anywhere.

---

# 10. Combining Redirections

Redirection operators can be combined.

---

## Example

```bash
sort < names.txt > sorted.txt
```

---

### Process

Input:

```text
names.txt
```

↓

```bash
sort
```

↓

Output:

```text
sorted.txt
```

---

## Visualization

```text
names.txt
      │
      ▼
    stdin
      │
      ▼
     sort
      │
      ▼
 sorted.txt
```

---

# 11. Real-World Examples

## Example 1

Save directory listing.

```bash
ls -l > files.txt
```

---

## Example 2

Append system date to a log.

```bash
date >> logfile.txt
```

---

## Example 3

Sort names from a file.

```bash
sort < names.txt
```

---

## Example 4

Capture error messages.

```bash
find / -name test 2> errors.txt
```

---

## Example 5

Save everything.

```bash
find / -name test > output.log 2>&1
```

---

## Example 6

Silence all output.

```bash
command > /dev/null 2>&1
```

---

# 12. Common Mistakes

## Using `>` Instead of `>>`

Incorrect:

```bash
echo New Entry > log.txt
```

This overwrites the file.

---

Correct:

```bash
echo New Entry >> log.txt
```

---

## Assuming `>` Redirects Errors

Incorrect:

```bash
ls missingfile > output.txt
```

The error still appears on the screen.

---

Correct:

```bash
ls missingfile 2> errors.txt
```

---

## Forgetting File Descriptor Numbers

Remember:

```text
0 → stdin

1 → stdout

2 → stderr
```

---

## Misplacing `2>&1`

Correct:

```bash
command > file 2>&1
```

Incorrect:

```bash
command 2>&1 > file
```

The behavior is different because redirections are processed from left to right.

---

# Quick Reference

| Operator | Purpose |
|-----------|---------|
| `>` | Redirect stdout (overwrite) |
| `>>` | Redirect stdout (append) |
| `<` | Redirect stdin |
| `2>` | Redirect stderr |
| `> file 2>&1` | Redirect stdout and stderr |
| `&>` | Redirect stdout and stderr (Bash) |
| `/dev/null` | Discard output |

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

---

## Exercise 2

Append the current date to:

```text
log.txt
```

---

## Exercise 3

Sort a list of names stored in:

```text
names.txt
```

using input redirection.

---

## Exercise 4

Generate an error and redirect it to:

```text
errors.txt
```

---

## Exercise 5

Run:

```bash
find / -name passwd
```

Save:

- Results to `results.txt`
- Errors to `errors.txt`

---

## Exercise 6

Run a command and discard all output using:

```text
/dev/null
```

---

# Summary

After completing this section, you should be able to:

- Redirect standard output using `>` and `>>`.
- Redirect standard input using `<`.
- Redirect standard error using `2>`.
- Combine multiple redirections.
- Save stdout and stderr separately or together.
- Use `/dev/null` to discard output.
- Understand how Linux streams interact with files through redirection.