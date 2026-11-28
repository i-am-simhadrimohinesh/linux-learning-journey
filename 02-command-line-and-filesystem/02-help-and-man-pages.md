# Help and Manual Pages

**Prerequisites:** [Terminal, Shell and Command Basics](01-terminal-shell-and-command-basics.md)  
**Estimated time:** 12 minutes

## 1. Learning Objective

Learn how to find help for a command instead of trying to memorize every option.

## 2. Concept

Linux commands often support many options. You do not need to memorize them.

Use built-in help and manual pages to answer questions such as:

- What does this command do?
- Which options are available?
- What arguments does it expect?
- Is there an example or a related command?

A command's help is the first place to look. Its manual page often gives more detail.

## 3. How It Works

Two common help sources are:

- **--help:** Many commands print a short usage guide and a list of common options.
- **man:** Opens a manual page with a fuller description, options and related information.

Some commands are built into the shell rather than provided as separate programs. Bash provides help for its built-ins, such as cd.

Not every command supports exactly the same help options. When --help does not work, try its manual page or the command's official documentation.

## 4. Commands / Examples

Try the following:

~~~bash
ls --help
man ls
help cd
type cd
man -k directory
~~~

| Command | What it does |
|---|---|
| ls --help | Displays a short help message for ls. |
| man ls | Opens the manual page for ls. |
| help cd | Shows Bash help for the built-in cd command. |
| type cd | Tells you how the shell identifies cd. |
| man -k directory | Searches manual-page descriptions for a keyword. |

Inside a manual page:

- Press Space to move down.
- Press b to move up.
- Press /word to search for a word.
- Press n to find the next match.
- Press q to quit.

If a manual page is unavailable in your environment, use the command's help output or the distribution's official documentation.

## 5. Try It Yourself

1. Run ls --help and find the option that displays hidden files.
2. Open man ls and locate the description of the long-listing option.
3. Run help cd and read its description.
4. Use type cd and compare the result with type ls.

## 6. Mini Challenge

You want to list files in a directory in a detailed format, including hidden entries.

Without looking at a tutorial, use the help for ls to identify the required options. Then run the command in your environment.

## 7. Quick Recap

- Check help before guessing command options.
- --help is a quick guide supported by many commands.
- man provides detailed manual pages.
- Shell built-ins may use shell-specific help.
- Press q to leave a manual page.

## 8. Next Step

Continue to [Filesystem and Navigation](03-filesystem-and-navigation.md).

## 9. References

- [Linux man-pages](https://man7.org/linux/man-pages/)
- [GNU Bash — Builtin Commands](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html)
- [Ubuntu — The Linux command line](https://ubuntu.com/tutorials/command-line-for-beginners)
