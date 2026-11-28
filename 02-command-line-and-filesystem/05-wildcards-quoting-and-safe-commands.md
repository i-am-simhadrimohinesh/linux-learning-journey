# Wildcards, Quoting and Safe Commands

**Prerequisites:** [File and Directory Operations](04-file-and-directory-operations.md)  
**Estimated time:** 15 minutes

## 1. Learning Objective

Use basic filename patterns and quoting to work with multiple files and names containing spaces safely.

## 2. Concept

Typing every filename can become repetitive. The shell can expand **wildcards** into matching names before it runs a command.

This is called filename expansion or globbing.

Wildcards are not the same as regular expressions. You will learn regular expressions later, after basic searching and text handling.

Quoting controls how the shell interprets special characters and spaces in a command line.

## 3. How It Works

Common filename patterns:

| Pattern | Meaning | Example |
|---|---|---|
| * | Matches zero or more characters. | *.txt |
| ? | Matches one character. | file?.txt |
| [abc] | Matches one character from the set. | file[12].txt |

The shell expands matching patterns before starting the command. If a pattern matches several files, the command receives several path arguments.

A filename containing spaces should be quoted so the shell treats it as one argument:

~~~bash
touch "project notes.txt"
ls "project notes.txt"
~~~

Single quotes preserve the enclosed text literally. Double quotes still allow certain shell expansions, which will be covered when variables are introduced.

## 4. Commands / Examples

Create a small practice set:

~~~bash
cd ~/linux-file-practice
touch report1.txt report2.txt report3.log
touch "project notes.txt"
~~~

Try matching names:

~~~bash
printf '%s\n' *.txt
printf '%s\n' report?.*
printf '%s\n' report[12].txt
~~~

The printf examples show which names the shell matched. If no file matches, behaviour can vary with shell settings, so check the output before using a pattern with another command.

Use quotes for names containing spaces:

~~~bash
cp "project notes.txt" "project notes-copy.txt"
ls "project notes-copy.txt"
~~~

When a filename begins with a hyphen, -- tells many commands that the options have ended:

~~~bash
touch -- -draft.txt
ls -- -draft.txt
~~~

### Safe command habits

Before a command affects several files:

1. Use pwd to confirm your location.
2. Preview the matched names with printf '%s\n' pattern.
3. Use ls to inspect the target.
4. Run the changing command only after you understand the match.

Do not test deletion patterns on important directories.

## 5. Try It Yourself

1. Create three .log files and two .txt files in your practice directory.
2. Use *.log to display only the log filenames.
3. Use ? to match a filename with one varying character.
4. Create a file containing spaces in its name and copy it using quotes.
5. Create a file whose name starts with - and list it using --.

## 6. Mini Challenge

You have these files:

~~~text
app1.log
app2.log
app3.txt
db1.log
notes.txt
~~~

Write one wildcard pattern that matches the three app files, and another that matches all .log files.

Preview both patterns with printf before using them.

## 7. Quick Recap

- Wildcards let the shell match multiple filenames.
- *, ? and character sets have different matching behaviour.
- Quoting keeps spaces and special characters inside one argument.
- Globbing is filename matching, not regular-expression matching.
- Preview patterns before using them with commands that change or delete files.

## 8. Next Step

Level 02 is complete. Continue to [Level 03 — Files and Text Processing](../03-files-and-text-processing/01-file-types-and-reading-content.md) when that lesson is published.

## 9. References

- [GNU Bash — Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash — Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
