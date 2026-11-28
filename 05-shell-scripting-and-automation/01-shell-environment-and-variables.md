# Shell Environment and Variables

**Prerequisites:** [Terminal, Shell and Command Basics](../02-command-line-and-filesystem/01-terminal-shell-and-command-basics.md) and [Streams, Redirection and Pipelines](../03-files-and-text-processing/02-streams-redirection-and-pipelines.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Understand shell variables, environment variables, PATH and the purpose of Bash startup files.

## 2. Concept

A **variable** stores a value that a shell command or script can use.

A **shell variable** belongs to the current shell session. An **environment variable** is made available to programs started by that shell.

For example:

- `HOME` identifies the current user's home directory.
- `USER` commonly contains the current username.
- `SHELL` identifies the user's configured login shell.
- `PATH` contains directories where the shell searches for commands.

A variable makes it easier to reuse a value without typing it repeatedly.

## 3. How It Works

Create a shell variable using `name=value`. Do not put spaces around the equals sign.

Use `export` to place a variable in the environment inherited by child processes.

When Bash starts, it may read different startup files depending on whether it is a login shell, interactive shell or non-interactive script. Common user files include `~/.profile` and `~/.bashrc`.

- `~/.profile` is commonly used for login-session environment setup.
- `~/.bashrc` is commonly read by interactive non-login Bash shells.

The exact files read depend on how Bash is started and on the distribution's configuration. A script should not assume that interactive startup files have been loaded.

## 4. Commands / Examples

Inspect existing environment variables:

~~~bash
echo "$HOME"
echo "$USER"
echo "$SHELL"
echo "$PATH"
printenv HOME
env
~~~

Create a shell variable:

~~~bash
project=linux-learning
echo "$project"
~~~

Export a variable so child processes can see it:

~~~bash
export PROJECT_NAME=linux-learning
bash -c 'echo "$PROJECT_NAME"'
~~~

Compare it with a variable that was not exported:

~~~bash
LOCAL_NOTE=practice
bash -c 'if [[ -v LOCAL_NOTE ]]; then echo "available"; else echo "not available in child shell"; fi'
~~~

The second command prints the fallback text because the variable was not exported.

Temporarily add a directory to PATH for the current shell:

~~~bash
PATH="$HOME/bin:$PATH"
export PATH
echo "$PATH"
~~~

This change lasts only for the current shell session. It does not permanently modify your account configuration.

| Command | What it does |
|---|---|
| `name=value` | Creates or changes a shell variable. |
| `echo "$name"` | Prints a variable's value. |
| `export NAME=value` | Creates an environment variable. |
| `printenv NAME` | Displays an environment variable. |
| `env` | Displays the environment passed to commands. |
| `unset name` | Removes a shell variable from the current session. |

## 5. Try It Yourself

1. Print the values of HOME, USER and SHELL.
2. Create a variable named `COURSE` with the value `linux`.
3. Print the variable.
4. Export a variable named `LAB_NAME` and check it from a child Bash process.
5. Create another variable without exporting it and compare the child process result.
6. Inspect PATH and identify one directory listed in it.

## 6. Mini Challenge

Create a variable named `BACKUP_DIR` that contains a directory path under your home directory.

Export it, start a child Bash process and print the value there. Explain why the child shell can read an exported variable.

Do not permanently edit startup files for this exercise.

## 7. Quick Recap

- A variable stores a reusable value.
- Shell variables belong to the current shell.
- Exported environment variables are inherited by child processes.
- PATH tells the shell where to search for commands.
- Bash startup files differ between login, interactive and non-interactive shells.
- Test changes in the current session before making persistent configuration changes.

## 8. Next Step

Continue to [Bash Script Fundamentals](02-bash-script-fundamentals.md).

## 9. References

- [GNU Bash Manual — Shell Variables](https://www.gnu.org/software/bash/manual/html_node/Shell-Variables.html)
- [GNU Bash Manual — Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
