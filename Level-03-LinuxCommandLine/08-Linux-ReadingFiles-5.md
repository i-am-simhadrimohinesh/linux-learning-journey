# Linux Searching Commands (Part 2)

> **Level:** Beginner  
> **Topic:** Searching Commands (Part 2)  
> **Goal:** Learn how to locate executable commands and understand how Linux identifies and executes commands using `which`, `whereis`, and `type`.

---

# 1. Introduction

Apart from searching for files, Linux also allows you to search for **commands**.

Sometimes you may need to know:

- Where a command is installed
- Whether a command is built into the shell
- Where its documentation is located
- Which executable will run when you type a command

Linux provides several commands for this purpose:

- `which`
- `whereis`
- `type`

Although these commands seem similar, each serves a different purpose.

---

# 2. which

The **`which`** command displays the full path of an executable command.

It searches the directories listed in the **PATH** environment variable.

---

## Syntax

```bash
which command
```

---

## Example

```bash
which ls
```

Output:

```text
/usr/bin/ls
```

This means the `ls` executable is located in:

```text
/usr/bin/
```

---

## Another Example

```bash
which python3
```

Output:

```text
/usr/bin/python3
```

---

## Search Multiple Commands

```bash
which ls cp mv
```

Output:

```text
/usr/bin/ls
/usr/bin/cp
/usr/bin/mv
```

---

## Command Not Found

```bash
which mycommand
```

Output:

```text
no mycommand in (...)
```

The command is either:

- Not installed
- Not included in your PATH

---

## Why Use `which`?

- Locate executable files.
- Verify software installation.
- Identify which version of a command is being executed.

---

# 3. whereis

The **`whereis`** command searches for:

- Executable files
- Source code
- Manual pages

Unlike `which`, it searches several standard system directories.

---

## Syntax

```bash
whereis command
```

---

## Example

```bash
whereis ls
```

Output:

```text
ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz
```

Explanation:

- `/usr/bin/ls` → Executable
- `/usr/share/man/...` → Manual page

---

## Another Example

```bash
whereis bash
```

Output:

```text
bash:
/usr/bin/bash
/usr/share/man/man1/bash.1.gz
```

---

## Search for Only the Binary

```bash
whereis -b ls
```

Output:

```text
ls: /usr/bin/ls
```

---

## Search Only Manual Pages

```bash
whereis -m ls
```

Output:

```text
ls:
/usr/share/man/man1/ls.1.gz
```

---

## Search Only Source Files

```bash
whereis -s bash
```

If source files are installed, their locations are displayed.

---

## Common Options

| Option | Description |
|----------|-------------|
| `-b` | Search only binaries |
| `-m` | Search only manual pages |
| `-s` | Search only source files |

---

# 4. type

The **`type`** command tells you **how the shell interprets a command**.

It can identify whether something is:

- A shell built-in
- An alias
- A function
- An executable file

This makes it more informative than `which`.

---

## Syntax

```bash
type command
```

---

## Example

```bash
type cd
```

Output:

```text
cd is a shell builtin
```

`cd` is built into the shell, so there is no executable file.

---

## Example

```bash
type ls
```

Output:

```text
ls is /usr/bin/ls
```

---

## Example

Suppose an alias exists:

```bash
alias ll='ls -lah'
```

Now run:

```bash
type ll
```

Output:

```text
ll is aliased to 'ls -lah'
```

---

## Display All Matches

Use the `-a` option.

```bash
type -a python3
```

Example output:

```text
python3 is /usr/bin/python3
python3 is /bin/python3
```

---

## Why Use `type`?

Useful when:

- Checking aliases
- Identifying shell built-in commands
- Finding executable paths
- Understanding how the shell resolves commands

---

# 5. Comparison

| Feature | `which` | `whereis` | `type` |
|----------|----------|-----------|---------|
| Finds executable path | ✅ | ✅ | ✅ |
| Finds manual pages | ❌ | ✅ | ❌ |
| Finds source files | ❌ | ✅ | ❌ |
| Detects shell built-ins | ❌ | ❌ | ✅ |
| Detects aliases | ❌ | ❌ | ✅ |
| Searches PATH | ✅ | Partially | Shell lookup |

---

# 6. Real-World Examples

## Example 1

Find the location of the `grep` executable.

```bash
which grep
```

---

## Example 2

Locate both the executable and manual page for `find`.

```bash
whereis find
```

---

## Example 3

Check whether `cd` is an executable.

```bash
type cd
```

Output:

```text
cd is a shell builtin
```

---

## Example 4

Determine whether `ll` is an alias.

```bash
type ll
```

---

## Example 5

Display every available `python3` executable.

```bash
type -a python3
```

---

# 7. Common Mistakes

## Expecting `which` to Find Built-ins

Incorrect:

```bash
which cd
```

`cd` is a shell built-in, so `which` may not provide useful information.

Instead:

```bash
type cd
```

---

## Confusing `whereis` and `find`

```bash
whereis bash
```

Searches standard locations for binaries, manuals, and sources.

```bash
find / -name bash
```

Performs a complete filesystem search.

---

## Assuming `whereis` Searches Everything

`whereis` only checks predefined system directories.

To search the entire filesystem, use:

```bash
find
```

---

## Forgetting That Aliases Affect Commands

If:

```bash
alias rm='rm -i'
```

Then:

```bash
type rm
```

will display:

```text
rm is aliased to 'rm -i'
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `which command` | Display executable path |
| `which cmd1 cmd2` | Display paths for multiple commands |
| `whereis command` | Display binary, source, and manual locations |
| `whereis -b` | Search only binaries |
| `whereis -m` | Search only manual pages |
| `whereis -s` | Search only source files |
| `type command` | Display how the shell interprets a command |
| `type -a command` | Display all matching command locations |

---

# Practice Exercises

## Exercise 1

Find the executable path of the following commands using `which`:

- `ls`
- `cp`
- `mv`

---

## Exercise 2

Use `whereis` to locate:

- `bash`
- `find`
- `grep`

Identify their executable and manual page locations.

---

## Exercise 3

Determine whether the following are shell built-ins or executable programs:

- `cd`
- `pwd`
- `echo`

using:

```bash
type
```

---

## Exercise 4

Create the following alias:

```bash
alias ll='ls -lah'
```

Verify it using:

```bash
type ll
```

---

## Exercise 5

Use:

```bash
type -a python3
```

or another installed command to display all available matches.

---

# Summary

After completing this section, you should be able to:

- Locate executable commands using `which`.
- Find binaries, source files, and manual pages using `whereis`.
- Determine whether a command is a shell built-in, alias, function, or executable using `type`.
- Understand the differences between `which`, `whereis`, and `type`.
- Choose the appropriate command based on the information you need.