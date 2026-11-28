# Terminal, Shell and Command Basics

**Prerequisites:** [Prepare a Safe Linux Learning Lab](../01-linux-foundations/05-prepare-a-safe-linux-lab.md)  
**Estimated time:** 15 minutes

## 1. Learning Objective

Understand the difference between a terminal and a shell, identify the parts of a command and run a few safe commands.

## 2. Concept

A **command-line interface (CLI)** lets you interact with a computer by typing text commands.

A **terminal** is the application or interface where you type and view text. On a desktop, it is usually a terminal emulator, such as GNOME Terminal, Konsole or Windows Terminal.

A **shell** is the program that reads your commands and starts the requested programs. Bash is a common Linux shell. Other shells include Zsh and Fish.

- Terminal: where you type and see the result.
- Shell: interprets the command line.
- Command: the instruction or program you ask the shell to run.

### Why are there many terminals and shells?

Different terminal applications provide different desktop integration, tabs, appearance, keyboard shortcuts and customization. Different shells provide different command-line features, completion, prompts and scripting behaviour.

You do not need to learn all of them. This journey uses the terminal available in your environment and Bash for most examples.

## 3. How It Works

A simplified command interaction looks like this:

~~~text
You type a command
       |
    Terminal
       |
      Shell
       |
Command or program runs
       |
Output appears in terminal
~~~

A command commonly has this structure:

~~~text
command [options] [arguments]
~~~

For example:

~~~bash
ls -l /home
~~~

- ls is the command.
- -l is an option that requests a detailed listing.
- /home is the argument: the location to list.

The prompt is the shell's way of showing that it is ready. You may see $ for a regular user or # for the root user. These are prompt examples; **do not type them** when copying commands.

## 4. Commands / Examples

Run these commands one at a time:

~~~bash
whoami
date
uname -s
printf 'Hello, Linux!\n'
clear
~~~

| Command | What it does |
|---|---|
| whoami | Shows the current account name. |
| date | Displays the system date and time. |
| uname -s | Displays the operating-system kernel name. |
| printf | Prints the text you provide. |
| clear | Clears the visible terminal screen. |

A command may print output, change the terminal display or finish without printing anything. That is normal.

To close the current shell session, use:

~~~bash
exit
~~~

## 5. Try It Yourself

1. Open the terminal in your Linux environment.
2. Run whoami and note the account name.
3. Run date and uname -s.
4. Print your own short message with printf.
5. Clear the screen and run date again.

## 6. Mini Challenge

Run the commands needed to answer these questions:

- Which user account am I using?
- What kernel name does this environment report?
- What date and time does the system show?

Write down the command you used for each answer.

## 7. Quick Recap

- A terminal is where you interact with a shell.
- A shell reads commands and starts programs.
- Bash is one common shell; terminal applications and shells are not the same thing.
- Commands may include options and arguments.
- Do not type the example prompt symbols $ or #.

## 8. Next Step

Continue to [Help and Manual Pages](02-help-and-man-pages.md).

## 9. References

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [Ubuntu — The Linux command line](https://ubuntu.com/tutorials/command-line-for-beginners)
- [Linux man-pages](https://man7.org/linux/man-pages/)
