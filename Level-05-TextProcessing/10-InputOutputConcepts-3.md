# Linux Input / Output Concepts (Part 3)

> **Level:** Beginner  
> **Topic:** Pipes (`|`) and Background Execution (`&`)
> **Goal:** Learn how to connect commands using pipes and execute commands in the background for efficient command-line workflows.

---

# 1. Introduction

One of the biggest strengths of Linux is the ability to combine small commands to perform powerful tasks.

Instead of writing one large program, Linux allows you to:

- Pass the output of one command to another.
- Chain multiple commands together.
- Run commands in the background while continuing to use the terminal.

These capabilities are provided by:

- **Pipes (`|`)**
- **Background Execution (`&`)**

---

# 2. What is a Pipe?

A **pipe** sends the **standard output (stdout)** of one command directly to the **standard input (stdin)** of another command.

Instead of saving output to a file, the data flows directly between commands.

---

## Syntax

```bash
command1 | command2
```

---

## How It Works

```text
command1
    │
 stdout
    │
    ▼
   Pipe
    │
 stdin
    │
    ▼
command2
```

---

## Example

```bash
ls | less
```

Process:

```text
ls
│
▼
Directory Listing
│
▼
less
│
▼
Terminal
```

Instead of displaying everything at once, the output is viewed page by page.

---

# 3. Why Use Pipes?

Without pipes:

```bash
ls > files.txt

cat files.txt
```

With pipes:

```bash
ls | cat
```

Advantages:

- No temporary files
- Faster execution
- Cleaner workflow
- Easier automation

---

# 4. Basic Pipe Examples

## Example 1

Display a long directory listing page by page.

```bash
ls -l | less
```

---

## Example 2

Count the number of files.

```bash
ls | wc -l
```

Example output:

```text
15
```

Explanation:

```text
ls
│
▼
wc -l
```

`wc -l` counts the number of lines received.

---

## Example 3

Search running processes.

```bash
ps aux | grep nginx
```

Output:

```text
root   1054  nginx
```

Explanation:

```text
ps aux
│
▼
List Processes
│
▼
grep nginx
│
▼
Only nginx Processes
```

---

## Example 4

Sort directory contents.

```bash
ls | sort
```

---

## Example 5

Remove duplicate lines.

```bash
cat names.txt | sort | uniq
```

Process:

```text
names.txt
│
▼
cat
│
▼
sort
│
▼
uniq
│
▼
Terminal
```

---

# 5. Chaining Multiple Pipes

Multiple commands can be connected together.

Example:

```bash
cat access.log | grep ERROR | sort | uniq
```

Flow:

```text
access.log
      │
      ▼
     cat
      │
      ▼
    grep
      │
      ▼
    sort
      │
      ▼
    uniq
      │
      ▼
   Terminal
```

Each command performs one specific task.

---

# 6. Pipe vs Redirection

Both pipes and redirection move data, but they serve different purposes.

| Pipe (`|`) | Redirection (`>`) |
|------------|-------------------|
| Sends data to another command | Sends data to a file |
| Temporary | Persistent |
| Uses stdin/stdout | Uses files |
| Enables command chaining | Stores output |

---

## Pipe Example

```bash
ls | sort
```

Output goes directly to `sort`.

---

## Redirection Example

```bash
ls > files.txt
```

Output is saved in a file.

---

# 7. What is Background Execution?

Normally, Linux waits until a command finishes before returning the prompt.

Example:

```bash
sleep 30
```

The terminal is unavailable for 30 seconds.

---

Background execution allows the command to run while you continue using the shell.

---

# 8. Background Operator (`&`)

Append `&` to a command.

```bash
command &
```

Example:

```bash
sleep 30 &
```

Output:

```text
[1] 4321
```

Where:

- `[1]` = Job number
- `4321` = Process ID (PID)

The shell prompt immediately returns.

---

# 9. Viewing Background Jobs

Use:

```bash
jobs
```

Example:

```text
[1]+ Running sleep 30 &
```

---

# 10. Foreground vs Background

Foreground:

```text
Command
│
▼
Terminal Busy
```

Background:

```text
Command
│
▼
Runs Separately
│
▼
Terminal Available
```

---

# 11. Bringing a Job to the Foreground

Use:

```bash
fg
```

Example:

```bash
fg %1
```

The background job resumes in the foreground.

---

# 12. Sending a Job to the Background

Start a command:

```bash
sleep 60
```

Suspend it:

```text
Ctrl + Z
```

Output:

```text
[1]+ Stopped sleep 60
```

Resume it in the background:

```bash
bg
```

Output:

```text
[1]+ sleep 60 &
```

---

# 13. Viewing Running Processes

Use:

```bash
ps
```

or

```bash
ps aux
```

Find a specific process:

```bash
ps aux | grep firefox
```

---

# 14. Stopping a Background Process

Using the job number:

```bash
kill %1
```

Using the process ID:

```bash
kill 4321
```

---

# 15. Real-World Examples

## Example 1

View a large log file.

```bash
cat /var/log/syslog | less
```

---

## Example 2

Search for failed login attempts.

```bash
cat /var/log/auth.log | grep Failed
```

---

## Example 3

Count users.

```bash
cat /etc/passwd | wc -l
```

---

## Example 4

Sort and remove duplicates.

```bash
sort names.txt | uniq
```

---

## Example 5

Run a backup script in the background.

```bash
./backup.sh &
```

Continue working while the backup runs.

---

## Example 6

Check background jobs.

```bash
jobs
```

---

# 16. Common Mistakes

## Confusing `|` with `>`

Incorrect:

```bash
ls > sort
```

Correct:

```bash
ls | sort
```

---

## Assuming Pipes Pass Errors

Pipes pass **stdout** only.

Errors (`stderr`) are not piped unless redirected.

Example:

```bash
find / -name test 2>&1 | less
```

---

## Forgetting Background Jobs

A background process continues running even if you're typing other commands.

Check active jobs:

```bash
jobs
```

---

## Closing the Terminal

Most background jobs terminate when the terminal closes unless tools like `nohup`, `screen`, or `tmux` are used.

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `command1 \| command2` | Pipe output between commands |
| `jobs` | List background jobs |
| `fg` | Bring a job to the foreground |
| `bg` | Resume a stopped job in the background |
| `kill PID` | Stop a process using its PID |
| `kill %job` | Stop a job using its job number |
| `command &` | Run a command in the background |

---

# Practice Exercises

## Exercise 1

Count the number of files in the current directory.

```bash
ls | wc -l
```

---

## Exercise 2

Display running processes containing the word `bash`.

```bash
ps aux | grep bash
```

---

## Exercise 3

Sort the contents of a file and remove duplicates.

```bash
sort names.txt | uniq
```

---

## Exercise 4

Start a sleep command in the background.

```bash
sleep 60 &
```

List it using:

```bash
jobs
```

---

## Exercise 5

Suspend a foreground process using:

```text
Ctrl + Z
```

Resume it using:

```bash
bg
```

Bring it back using:

```bash
fg
```

---

## Exercise 6

Find all running `ssh` processes.

```bash
ps aux | grep ssh
```

---

# Summary

After completing this section, you should be able to:

- Explain how pipes (`|`) connect Linux commands.
- Chain multiple commands together using pipelines.
- Understand the difference between pipes and redirection.
- Run commands in the background using `&`.
- View, stop, and manage background jobs using `jobs`, `bg`, `fg`, and `kill`.
- Use pipes and background execution to create efficient command-line workflows.