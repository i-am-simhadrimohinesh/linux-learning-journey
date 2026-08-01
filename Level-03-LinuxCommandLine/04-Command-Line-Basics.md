# Linux Command Line Basics

> **Level:** Beginner  
> **Topic:** Command Line Basics  
> **Goal:** Understand how Linux commands are structured and how to use essential shell features and utility commands.

---

# 1. Command Structure

Most Linux commands follow this format:

```text
command [options] [arguments]
```

### Components

| Component | Description | Example |
|-----------|-------------|---------|
| Command | The program or utility to execute | `ls` |
| Options | Modify the command's behavior | `-l`, `-a`, `-h` |
| Arguments | Input provided to the command | `/home` |

### Example

```bash
ls -la /home
```

Breakdown:

- `ls` → Command
- `-l` → Long listing format
- `-a` → Show hidden files
- `/home` → Directory to list

---

# 2. Commands

A command is a program executed by the shell.

Examples:

```bash
pwd
ls
date
whoami
hostname
```

Example:

```bash
date
```

Output:

```text
Mon Jul 28 14:30:21 UTC 2026
```

---

# 3. Options

Options (also called flags) modify the behavior of a command.

Examples:

```bash
ls -l
ls -a
ls -h
```

Common options:

| Option | Meaning |
|---------|----------|
| `-l` | Long listing |
| `-a` | Show hidden files |
| `-h` | Human-readable sizes |

Combined:

```bash
ls -lah
```

---

# 4. Arguments

Arguments tell a command what to work on.

Example:

```bash
ls /etc
```

Here:

- Command → `ls`
- Argument → `/etc`

Another example:

```bash
cat notes.txt
```

Argument:

```
notes.txt
```

---

# 5. Shell Features

The shell provides powerful features that make working with Linux easier.

---

# 5.1 Wildcards

Wildcards match multiple files.

## `*`

Matches zero or more characters.

Example:

```bash
ls *.txt
```

Matches:

```
notes.txt
linux.txt
report.txt
```

---

## `?`

Matches exactly one character.

Example:

```bash
ls file?.txt
```

Matches:

```
file1.txt
file2.txt
```

Does not match:

```
file10.txt
```

---

## `[]`

Matches any one character inside brackets.

Example:

```bash
ls file[123].txt
```

Matches:

```
file1.txt
file2.txt
file3.txt
```

---

# 5.2 Quoting

Quoting controls how the shell interprets text.

There are three main types.

---

## Single Quotes `' '`

Everything inside single quotes is treated literally.

Example:

```bash
echo '$HOME'
```

Output:

```text
$HOME
```

---

## Double Quotes `" "`

Variables are expanded.

Example:

```bash
echo "$HOME"
```

Output:

```text
/home/student
```

---

## Escape Character `\`

A backslash tells the shell to treat the next character literally.

Example:

```bash
echo \$HOME
```

Output:

```text
$HOME
```

Another example:

```bash
echo "This is a \"quoted\" word"
```

Output:

```text
This is a "quoted" word
```

---

# 6. Help System

Linux provides several built-in ways to get help.

---

## man

Displays the manual page.

Syntax:

```bash
man command
```

Example:

```bash
man ls
```

Exit:

```
q
```

Search:

```
/pattern
```

---

## info

Provides more detailed documentation.

Example:

```bash
info ls
```

Exit:

```
q
```

---

## help

Displays help for shell built-in commands.

Example:

```bash
help cd
```

---

## --help

Shows a quick usage summary.

Example:

```bash
ls --help
```

Example:

```bash
cp --help
```

---

# 7. Basic Utility Commands

These commands are used frequently in the shell.

---

## history

Displays previously executed commands.

Example:

```bash
history
```

Run command number 45 again:

```bash
!45
```

---

## alias

Creates a shortcut.

Example:

```bash
alias ll='ls -lah'
```

Use it:

```bash
ll
```

View aliases:

```bash
alias
```

---

## unalias

Removes an alias.

Example:

```bash
unalias ll
```

---

## clear

Clears the terminal screen.

```bash
clear
```

Shortcut:

```text
Ctrl + L
```

---

## echo

Prints text.

Example:

```bash
echo Hello
```

Output:

```text
Hello
```

Display a variable:

```bash
echo $HOME
```

---

## printf

Formats output.

Example:

```bash
printf "Name: %s\n" "Linux"
```

Output:

```text
Name: Linux
```

Print numbers:

```bash
printf "Value: %d\n" 100
```

---

## env

Displays environment variables.

Example:

```bash
env
```

---

## export

Creates or modifies environment variables.

Example:

```bash
export EDITOR=vim
```

Check:

```bash
echo $EDITOR
```

---

## printenv

Displays environment variables.

Example:

```bash
printenv
```

Specific variable:

```bash
printenv HOME
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `history` | Show command history |
| `alias` | Create command shortcuts |
| `unalias` | Remove an alias |
| `clear` | Clear the terminal |
| `echo` | Print text or variables |
| `printf` | Print formatted output |
| `env` | Display environment variables |
| `export` | Set environment variables |
| `printenv` | Display environment variables |
| `man` | Open manual pages |
| `info` | Open GNU documentation |
| `help` | Help for shell built-ins |
| `--help` | Quick command usage |

---

# Practice Exercises

## Exercise 1

Display the contents of the `/home` directory in long format, including hidden files.

---

## Exercise 2

Create an alias named `ll` for:

```bash
ls -lah
```

Use it and then remove it.

---

## Exercise 3

Print your home directory.

---

## Exercise 4

Print the text:

```text
Linux Administration
```

using both:

- `echo`
- `printf`

---

## Exercise 5

Display the manual page for `grep`.

---

## Exercise 6

List all `.txt` files in the current directory using a wildcard.

---

## Exercise 7

Use:

```bash
printenv
```

to display the value of:

- `HOME`
- `USER`
- `PATH`

---

# Summary

After completing this section, you should be able to:

- Understand Linux command syntax.
- Distinguish between commands, options, and arguments.
- Use wildcards to match files.
- Understand quoting and escaping.
- Access Linux help documentation.
- Use essential shell utility commands.
- View and manage environment variables.