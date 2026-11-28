# Searching Files and Content

**Prerequisites:** [Streams, Redirection and Pipelines](02-streams-redirection-and-pipelines.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Find files by their names or locations and search inside text files for matching content.

## 2. Concept

Linux has separate tools for two common search tasks:

- **Find a file:** Search directory paths using conditions such as name and type.
- **Search file contents:** Look for lines containing specific text.

The \`find\` command searches for filesystem entries. The \`grep\` command searches text.

Start with a known directory when practising. Searching the entire system can be slow and may produce permission messages.

## 3. How It Works

- \`find\` walks through a directory tree and checks each entry against the conditions you provide.
- \`grep\` reads text and prints lines matching a pattern.
- These tools can be combined later, but understand each one separately first.

A path supplied to \`find\` determines where its search begins.

## 4. Commands / Examples

Use the practice directory from the previous lesson:

~~~bash
cd ~/linux-text-practice
printf 'INFO service started\nERROR connection failed\nINFO retry complete\n' > application.log
printf 'pear\napple\norange\n' > fruits.txt
~~~

Find files by name:

~~~bash
find . -type f -name '*.txt'
find . -type f -iname '*.LOG'
~~~

Search inside a file:

~~~bash
grep 'ERROR' application.log
grep -n 'INFO' application.log
grep -i 'error' application.log
~~~

| Command | What it does |
|---|---|
| \`find . -type f\` | Finds regular files below the current directory. |
| \`find . -name '*.txt'\` | Finds entries with names matching the pattern. |
| \`-iname\` | Matches a name without case sensitivity. |
| \`grep 'word' file\` | Prints lines containing the text. |
| \`grep -n\` | Includes line numbers. |
| \`grep -i\` | Ignores letter case. |
| \`grep -l\` | Prints matching filenames rather than matching lines. |

Search a directory's text files:

~~~bash
grep -n 'ERROR' ./*.log
~~~

The shell expands \`*.log\` to matching filenames before \`grep\` runs.

## 5. Try It Yourself

1. Create two \`.txt\` files and one \`.log\` file in the practice directory.
2. Use \`find\` to list only the text files.
3. Search a log file for \`ERROR\`.
4. Repeat the search without case sensitivity.
5. Display matching lines with line numbers.

## 6. Mini Challenge

Create a file named \`server.log\` with lines containing INFO, WARNING and ERROR.

Find all lines containing WARNING or ERROR using separate searches. Record which command you used for each search.

Do not use regular expressions yet; that topic comes later.

## 7. Quick Recap

- \`find\` searches filesystem paths and entries.
- \`grep\` searches text content.
- Use a specific starting directory to keep searches manageable.
- \`-n\`, \`-i\` and \`-l\` are useful grep options.
- Wildcards are expanded by the shell.

## 8. Next Step

Continue to [Basic Text Processing](04-basic-text-processing.md).

## 9. References

- [GNU findutils Manual](https://www.gnu.org/software/findutils/manual/)
- [GNU grep Manual](https://www.gnu.org/software/grep/manual/)
