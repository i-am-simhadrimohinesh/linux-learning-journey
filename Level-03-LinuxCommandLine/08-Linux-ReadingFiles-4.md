# Linux Searching Commands (Part 1)

> **Level:** Beginner  
> **Topic:** Searching Files and Directories (Part 1)  
> **Goal:** Learn how to search for files and directories using the `find` and `locate` commands.

---

# 1. Introduction

As Linux systems grow, they may contain thousands or even millions of files.

Finding a specific file manually is inefficient.

Linux provides powerful search commands that allow you to search files based on:

- Name
- Type
- Size
- Permissions
- Owner
- Modification time
- Location

In this lesson, you'll learn:

- `find`
- `locate`

Although both commands search for files, they work differently and are used in different situations.

---

# 2. find

The **`find`** command searches the filesystem in real time.

It examines directories and files starting from a specified location and returns matches based on given conditions.

It is one of the most powerful Linux commands.

---

## Syntax

```bash
find <starting_directory> <search_condition>
```

General format:

```bash
find [path] [expression]
```

---

## Search by File Name

Search for a file named `notes.txt` in the current directory and all its subdirectories.

```bash
find . -name "notes.txt"
```

Output:

```text
./Documents/notes.txt
```

Here:

- `.` → Current directory
- `-name` → Search by filename

---

## Search from the Root Directory

```bash
find / -name "passwd"
```

This searches the entire filesystem.

> **Note:** Searching from `/` may require administrator privileges and can take longer.

---

## Case-Insensitive Search

Use `-iname` to ignore letter case.

```bash
find . -iname "notes.txt"
```

Matches:

```text
notes.txt
Notes.txt
NOTES.TXT
```

---

## Search for Directories

Use the `-type` option.

```bash
find . -type d
```

Output:

```text
.
./Documents
./Downloads
./Projects
```

---

## Search Only Files

```bash
find . -type f
```

Output:

```text
./notes.txt
./script.sh
./report.pdf
```

---

## Search by Extension

Find all shell scripts.

```bash
find . -name "*.sh"
```

Output:

```text
./backup.sh
./install.sh
```

---

## Search by Size

Find files larger than 10 MB.

```bash
find . -size +10M
```

Find files smaller than 1 MB.

```bash
find . -size -1M
```

---

## Search by Modification Time

Files modified within the last day.

```bash
find . -mtime -1
```

Files modified more than seven days ago.

```bash
find . -mtime +7
```

---

## Execute a Command on Results

Delete all `.tmp` files.

```bash
find . -name "*.tmp" -delete
```

Or execute another command.

```bash
find . -name "*.log" -exec rm {} \;
```

> **Warning:** Always verify the results before using `-delete` or `-exec rm`.

---

# Common find Options

| Option | Description |
|----------|-------------|
| `-name` | Search by file name |
| `-iname` | Case-insensitive search |
| `-type f` | Search files only |
| `-type d` | Search directories only |
| `-size` | Search by file size |
| `-mtime` | Search by modification time |
| `-delete` | Delete matching files |
| `-exec` | Execute a command on matches |

---

# 3. locate

The **`locate`** command searches for files using a prebuilt database.

Instead of scanning the filesystem, it searches the database, making it much faster than `find`.

---

## Syntax

```bash
locate filename
```

---

## Example

```bash
locate notes.txt
```

Output:

```text
/home/student/Documents/notes.txt
/home/student/Downloads/notes.txt
```

---

## Search by Partial Name

```bash
locate report
```

Output:

```text
/home/student/report.pdf
/home/student/Documents/report.txt
```

---

## Case-Insensitive Search

```bash
locate -i Report
```

Matches:

```text
report.txt
Report.pdf
REPORT.docx
```

---

## Count Matching Results

```bash
locate -c report
```

Output:

```text
12
```

Only the number of matching files is displayed.

---

## Updating the Database

Since `locate` uses a database, newly created files may not appear immediately.

Update the database using:

```bash
sudo updatedb
```

After updating:

```bash
locate notes.txt
```

will include recently created files.

---

# find vs locate

| Feature | `find` | `locate` |
|----------|---------|----------|
| Search Method | Real-time search | Database search |
| Speed | Slower | Very fast |
| Finds New Files | Yes | Only after database update |
| Search Filters | Extensive | Basic |
| Search by Size | Yes | No |
| Search by Time | Yes | No |

---

# 4. Real-World Examples

## Example 1

Find all PDF files.

```bash
find ~/Documents -name "*.pdf"
```

---

## Example 2

Locate a configuration file.

```bash
find /etc -name "sshd_config"
```

---

## Example 3

Quickly search for a document.

```bash
locate resume.pdf
```

---

## Example 4

Count matching files.

```bash
locate -c ".conf"
```

---

## Example 5

Delete temporary files.

```bash
find . -name "*.tmp" -delete
```

---

# 5. Common Mistakes

## Forgetting Quotes Around Wildcards

Incorrect:

```bash
find . -name *.txt
```

The shell expands `*.txt` before `find` receives it.

Correct:

```bash
find . -name "*.txt"
```

---

## Using `locate` for Newly Created Files

If a file does not appear:

```bash
sudo updatedb
```

Then search again.

---

## Searching from the Root Directory Unnecessarily

```bash
find / -name "notes.txt"
```

This searches the entire system and can take time.

If possible, search from a specific directory.

---

## Using `-delete` Without Verification

Before deleting:

```bash
find . -name "*.log"
```

Verify the output.

Only then use:

```bash
find . -name "*.log" -delete
```

---

# Quick Reference

| Command | Purpose |
|----------|---------|
| `find . -name "file"` | Search by filename |
| `find . -iname "file"` | Case-insensitive search |
| `find . -type f` | Search files |
| `find . -type d` | Search directories |
| `find . -size +10M` | Search large files |
| `find . -mtime -1` | Recently modified files |
| `find . -delete` | Delete matching files |
| `locate file` | Search using database |
| `locate -i file` | Case-insensitive locate |
| `locate -c file` | Count matching results |
| `updatedb` | Update locate database |

---

# Practice Exercises

## Exercise 1

Create several files with different extensions.

Use `find` to locate:

- All `.txt` files
- All `.sh` files

---

## Exercise 2

Search for directories only.

---

## Exercise 3

Search for files larger than 1 MB.

---

## Exercise 4

Use `locate` to search for:

```text
bash
```

---

## Exercise 5

Perform a case-insensitive search using:

```bash
locate -i
```

---

## Exercise 6

Count the number of matching files containing the word:

```text
config
```

---

# Summary

After completing this section, you should be able to:

- Search for files and directories using `find`.
- Search by name, type, size, and modification time.
- Execute commands on matching files using `find`.
- Search files quickly using `locate`.
- Understand the differences between `find` and `locate`.
- Update the `locate` database when necessary.
- Choose the appropriate search command based on the task.