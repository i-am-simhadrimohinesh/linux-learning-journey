# Linux Input / Output Concepts (Part 1)

> **Level:** Beginner  
> **Topic:** Standard Streams (Input and Output)  
> **Goal:** Understand how Linux programs communicate using standard input, standard output, and standard error, and learn the concept of file descriptors.

---

# 1. Introduction

Every Linux program communicates with the outside world through **streams**.

A stream is simply a flow of data between a program and its environment.

When a program runs, it usually:

- Receives input
- Processes the input
- Produces output
- Displays errors if something goes wrong

Linux standardizes this communication using **three standard streams**:

- Standard Input (**stdin**)
- Standard Output (**stdout**)
- Standard Error (**stderr**)

Every Linux command uses these streams, whether you realize it or not.

---

# 2. What are Standard Streams?

When a command starts, Linux automatically creates three communication channels.

```text
           Keyboard
               │
               ▼
          Standard Input
              (stdin)
               │
               ▼
        +----------------+
        |   Program      |
        +----------------+
          ▲           ▲
          │           │
          │           │
 Standard Output   Standard Error
    (stdout)          (stderr)
          │               │
          ▼               ▼
        Terminal       Terminal
```

Each stream has a specific purpose.

---

# 3. Standard Input (stdin)

**Standard Input** is the default source from which a program reads data.

Normally, stdin is connected to the keyboard.

Whenever a command asks you to type something, it is reading from stdin.

---

## File Descriptor

Standard Input uses **File Descriptor 0**.

```text
stdin → 0
```

---

## Example 1

```bash
cat
```

The terminal waits for input.

```
Hello Linux
```

Output:

```
Hello Linux
```

Stop the command by pressing:

```text
Ctrl + D
```

---

## Example 2

Input can also come from a file.

```bash
cat < notes.txt
```

Here,

```text
notes.txt
```

becomes the input source instead of the keyboard.

---

## Another Example

```bash
sort
```

Enter:

```
Orange
Apple
Banana
```

Press:

```text
Ctrl + D
```

Output:

```
Apple
Banana
Orange
```

The data entered from the keyboard becomes stdin.

---

# 4. Standard Output (stdout)

**Standard Output** is the normal output produced by a command.

By default, stdout is connected to the terminal.

---

## File Descriptor

Standard Output uses **File Descriptor 1**.

```text
stdout → 1
```

---

## Example

```bash
pwd
```

Output:

```text
/home/student
```

The directory path is written to stdout.

---

## Another Example

```bash
date
```

Output:

```text
Mon Jul 28 14:30:21 UTC 2026
```

---

## Redirecting stdout

Instead of displaying output on the screen:

```bash
ls > files.txt
```

Now,

```text
files.txt
```

receives the output.

---

# 5. Standard Error (stderr)

Programs sometimes produce error messages.

These messages use **Standard Error**.

Keeping errors separate from normal output makes it easier to process command results.

---

## File Descriptor

Standard Error uses **File Descriptor 2**.

```text
stderr → 2
```

---

## Example

```bash
ls missingfile
```

Output:

```text
ls: cannot access 'missingfile': No such file or directory
```

This message is written to stderr.

---

## Redirect stderr

```bash
ls missingfile 2> errors.txt
```

Now:

```text
errors.txt
```

contains:

```text
ls: cannot access 'missingfile': No such file or directory
```

Nothing is displayed on the terminal.

---

# 6. File Descriptors

Linux represents every open file and stream using a number called a **File Descriptor (FD).**

The three default file descriptors are:

| File Descriptor | Stream | Default Device |
|-----------------|--------|----------------|
| `0` | stdin | Keyboard |
| `1` | stdout | Terminal |
| `2` | stderr | Terminal |

Remember:

```text
0 → Input

1 → Output

2 → Error
```

This numbering is important because redirection uses these file descriptors.

---

# 7. How Standard Streams Work

Consider the command:

```bash
cat notes.txt
```

Internally:

```text
notes.txt
     │
     ▼
 Program (cat)
     │
     ▼
stdout
     │
     ▼
Terminal
```

---

Another example:

```bash
sort < names.txt
```

Internally:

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

If an error occurs:

```bash
ls missingfile
```

```text
Program
   │
   ▼
stderr
   │
   ▼
Terminal
```

---

# 8. Standard Streams Together

Example:

```bash
find / -name test
```

Produces:

Normal results:

```text
/usr/share/test
```

Errors:

```text
Permission denied
```

Internally:

```text
               find
             /      \
        stdout      stderr
          │            │
          ▼            ▼
    Matching Files   Errors
```

Linux keeps these two outputs separate.

---

# 9. Why Separate stdout and stderr?

Suppose you want to save only valid output.

```bash
find / -name test > files.txt
```

Errors still appear on the screen.

Or save only errors.

```bash
find / -name test 2> errors.txt
```

Normal output remains on the terminal.

This separation allows better scripting and automation.

---

# 10. Real-World Examples

## Example 1

Display your current directory.

```bash
pwd
```

Uses:

```text
stdout
```

---

## Example 2

Read input from the keyboard.

```bash
cat
```

Uses:

```text
stdin
```

---

## Example 3

Read from a file.

```bash
cat < notes.txt
```

---

## Example 4

Generate an error.

```bash
ls nonexistent
```

Uses:

```text
stderr
```

---

## Example 5

Redirect errors.

```bash
ls nonexistent 2> error.log
```

---

# 11. Common Mistakes

## Confusing stdout with stderr

```bash
ls file.txt
```

Normal output uses stdout.

```bash
ls missingfile
```

Error messages use stderr.

---

## Assuming Errors are Saved with `>`

Incorrect:

```bash
ls missingfile > output.txt
```

The error still appears on the screen because `>` redirects only stdout.

---

## Forgetting File Descriptor Numbers

Remember:

```text
0 → stdin

1 → stdout

2 → stderr
```

---

## Thinking stdin Always Comes from the Keyboard

Programs can receive input from:

- Keyboard
- Files
- Pipes
- Other programs

---

# Quick Reference

| Stream | File Descriptor | Default Source/Destination |
|----------|----------------|----------------------------|
| stdin | `0` | Keyboard |
| stdout | `1` | Terminal |
| stderr | `2` | Terminal |

---

# Practice Exercises

## Exercise 1

Run:

```bash
cat
```

Type a few lines and finish with:

```text
Ctrl + D
```

Observe how stdin is echoed to stdout.

---

## Exercise 2

Create a file:

```bash
echo "Linux Administration" > notes.txt
```

Display it using:

```bash
cat < notes.txt
```

---

## Exercise 3

Generate an error.

```bash
ls missingfile
```

Identify which stream is used.

---

## Exercise 4

Redirect the error message to:

```text
errors.txt
```

using:

```bash
ls missingfile 2> errors.txt
```

View the contents of the file.

---

## Exercise 5

Complete the table.

| Stream | File Descriptor |
|----------|----------------|
| stdin | ? |
| stdout | ? |
| stderr | ? |

---

# Summary

After completing this section, you should be able to:

- Explain what standard streams are.
- Differentiate between stdin, stdout, and stderr.
- Identify the default file descriptors (0, 1, and 2).
- Understand how Linux programs receive input and produce output.
- Recognize why Linux separates normal output from error messages.
- Prepare for using redirection and pipes in the next section.