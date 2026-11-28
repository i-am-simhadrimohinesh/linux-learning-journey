# File Types and Reading Content

**Prerequisites:** [Wildcards, Quoting and Safe Commands](../02-command-line-and-filesystem/05-wildcards-quoting-and-safe-commands.md)  
**Estimated time:** 15 minutes

## 1. Learning Objective

Recognize common Linux file types and inspect or read text files without treating every file as plain text.

## 2. Concept

Linux represents different kinds of filesystem objects. The most common ones to recognize at this stage are:

- **Regular file:** Stores data, such as text, images or programs.
- **Directory:** Holds names of files and other directories.
- **Symbolic link:** A reference that points to another path.

There are also special objects used for devices and communication. You only need to recognize that they exist for now.

A file's name or extension does not reliably tell you what kind of content it contains. A file named \`.txt\` might not actually be plain text.

## 3. How It Works

Commands can inspect a path and help you decide how to read it.

- \`ls -l\` shows a type character and permission details.
- \`file\` examines content and identifies a likely file format.
- Text-reading commands display all or part of a text file.

Do not use text-reading commands on unknown binary files. Identify the file first.

## 4. Commands / Examples

Inspect a few existing system paths:

~~~bash
file /etc/os-release
ls -l /etc/os-release
head -n 5 /etc/os-release
tail -n 5 /etc/os-release
cat /etc/hostname
less /etc/os-release
~~~

| Command | What it does |
|---|---|
| \`file path\` | Reports the detected file type. |
| \`ls -l path\` | Shows detailed information; the first character indicates the object type. |
| \`cat file\` | Prints the full contents of a file. |
| \`less file\` | Opens content for scrolling and searching. Press \`q\` to quit. |
| \`head -n 5 file\` | Shows the first five lines. |
| \`tail -n 5 file\` | Shows the last five lines. |

Use \`cat\` for short files. Prefer \`less\` for longer files so output does not flood the terminal.

## 5. Try It Yourself

1. Run \`file /etc/os-release\` and note the detected type.
2. Read the first five lines of \`/etc/os-release\`.
3. Open the same file with \`less\`, search for the word \`VERSION\`, and quit.
4. Run \`ls -l /bin/sh\` and inspect the first character and link information.
5. Read \`/etc/hostname\`.

## 6. Mini Challenge

Choose two readable system files from \`/etc\`. Use \`file\`, \`head\` and \`less\` to inspect them.

For each file, write down:
- Its detected type.
- Whether it contains readable text.
- One useful piece of information you found.

Do not edit system configuration files.

## 7. Quick Recap

- Linux has regular files, directories, symbolic links and special objects.
- A filename extension does not prove a file's type.
- Use \`file\` to inspect an unknown path.
- Use \`cat\`, \`less\`, \`head\` and \`tail\` to read text.
- Prefer \`less\` for large files.

## 8. Next Step

Continue to [Streams, Redirection and Pipelines](02-streams-redirection-and-pipelines.md).

## 9. References

- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Linux man-pages](https://man7.org/linux/man-pages/)
