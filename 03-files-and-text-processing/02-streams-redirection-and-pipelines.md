# Streams, Redirection and Pipelines

**Prerequisites:** [File Types and Reading Content](01-file-types-and-reading-content.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Understand where command input and output go, save output to files, and pass output from one command to another.

## 2. Concept

A command usually works with three standard data streams:

- **Standard input (stdin):** Data a command reads. Its descriptor is \`0\`.
- **Standard output (stdout):** Normal command output. Its descriptor is \`1\`.
- **Standard error (stderr):** Error messages. Its descriptor is \`2\`.

By default, input often comes from the keyboard and output appears in the terminal. Redirection lets you change those destinations.

A **pipeline** connects the output of one command to the input of another.

## 3. How It Works

Common operators:

| Operator | Purpose |
|---|---|
| \`>\` | Write stdout to a file, replacing existing content. |
| \`>>\` | Append stdout to a file. |
| \`<\` | Read stdin from a file. |
| \`2>\` | Write stderr to a file. |
| \`2>&1\` | Send stderr to the current destination of stdout. |
| \`|\` | Send one command's stdout to the next command's stdin. |

Be careful: \`>\` overwrites a file. Use a new practice filename when learning.

## 4. Commands / Examples

Create a practice directory and a small text file:

~~~bash
mkdir -p ~/linux-text-practice
cd ~/linux-text-practice
printf 'pear\napple\norange\n' > fruits.txt
cat fruits.txt
~~~

Append another line:

~~~bash
printf 'banana\n' >> fruits.txt
cat fruits.txt
~~~

Redirect an error message:

~~~bash
ls missing-file 2> errors.txt
cat errors.txt
~~~

Connect two commands with a pipeline:

~~~bash
printf 'pear\napple\norange\n' | sort
~~~

Use \`tee\` to display output and save a copy:

~~~bash
printf 'Linux practice\n' | tee message.txt
~~~

Read from a file using standard input:

~~~bash
wc -l < fruits.txt
~~~

Combine normal output and errors in one file:

~~~bash
ls fruits.txt missing-file > command-results.txt 2>&1
~~~

The order matters: \`2>&1\` sends errors to wherever stdout is currently going.

## 5. Try It Yourself

1. Create \`names.txt\` with three names using \`printf\` and \`>\`.
2. Append a fourth name using \`>>\`.
3. Count the lines with \`wc -l < names.txt\`.
4. Sort the names with a pipeline.
5. Run a command against one valid and one missing path, sending errors to \`errors.txt\`.

## 6. Mini Challenge

Create a file containing three city names. Sort the names, display the sorted output in the terminal and save the same output to a second file.

Use a pipeline and \`tee\`. Do not manually type the sorted result.

## 7. Quick Recap

- Commands use stdin, stdout and stderr.
- \`>\` overwrites; \`>>\` appends.
- \`2>\` redirects errors.
- \`|\` connects commands.
- \`tee\` displays output while saving a copy.
- Check the destination before using redirection.

## 8. Next Step

Continue to [Searching Files and Content](03-searching-files-and-content.md).

## 9. References

- [Bash Manual — Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
