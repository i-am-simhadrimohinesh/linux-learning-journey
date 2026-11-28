# Bash Script Fundamentals

**Prerequisites:** [Shell Environment and Variables](01-shell-environment-and-variables.md), [Streams, Redirection and Pipelines](../03-files-and-text-processing/02-streams-redirection-and-pipelines.md) and [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Create, run and understand a small Bash script that uses commands, variables, input, output and exit status.

## 2. Concept

A **shell script** is a text file containing commands that a shell can execute in sequence.

Scripts help you repeat tasks consistently instead of typing the same commands manually.

A Bash script commonly starts with a **shebang**:

~~~bash
#!/usr/bin/env bash
~~~

The shebang tells the system which interpreter should run the script when it is executed directly.

A script can contain comments, variables, commands, input prompts and output.

## 3. How It Works

There are two common ways to run a Bash script:

- Run it using the interpreter: `bash script.sh`.
- Make it executable and run it by its path: `./script.sh`.

The second method requires execute permission.

A command also returns an **exit status**:

- `0` conventionally means success.
- A non-zero value means some kind of failure or unsuccessful result.

The special variable `$?` contains the status of the last command. Check it immediately, because another command will replace its value.

The script can use `exit 0` or another status to report its result to the process that started it.

## 4. Commands / Examples

Create a practice directory:

~~~bash
mkdir -p ~/bash-practice
cd ~/bash-practice
~~~

Using a text editor, create a file named `hello.sh` with this content:

~~~bash
#!/usr/bin/env bash

# A small first Bash script
name="Linux learner"

printf 'Hello, %s!\n' "$name"
printf 'Your home directory is %s\n' "$HOME"
~~~

Run the script through Bash:

~~~bash
bash hello.sh
~~~

Make it executable and run it directly:

~~~bash
chmod u+x hello.sh
./hello.sh
~~~

Check command status:

~~~bash
true
echo $?

false
echo $?
~~~

The first status is zero; the second is non-zero.

Create a script that asks for input. Save this as `ask-name.sh`:

~~~bash
#!/usr/bin/env bash

printf 'Enter your name: '
read -r name
printf 'Welcome, %s!\n' "$name"
~~~

Run it:

~~~bash
bash ask-name.sh
~~~

| Item | Purpose |
|---|---|
| `#!/usr/bin/env bash` | Selects Bash through the environment's PATH. |
| `# comment` | Documents a script; the shell ignores the comment text. |
| `read -r name` | Reads input without treating backslashes as escapes. |
| `printf` | Prints formatted output. |
| `chmod u+x` | Adds execute permission for the owner. |
| `$?` | Expands to the previous command's exit status. |
| `exit 0` | Ends a script with a success status. |

Quote variable expansions such as `"$name"`. Quoting helps keep spaces inside a value together as one argument.

## 5. Try It Yourself

1. Create `hello.sh` in your practice directory.
2. Run it with `bash hello.sh`.
3. Add a second variable and print its value.
4. Make the script executable and run it with `./hello.sh`.
5. Create a second script that asks for a user's city and prints a sentence using the supplied value.
6. Run `false` and `true` and inspect their exit statuses immediately.

## 6. Mini Challenge

Write a script called `system-note.sh` that:

- Prints a short heading.
- Displays the current username and home directory.
- Asks the user to enter one thing they learned today.
- Prints the response.
- Exits with status 0 when it completes.

Do not copy the complete example; assemble the script from the concepts in this lesson.

## 7. Quick Recap

- A Bash script is a text file containing shell commands.
- The shebang selects the interpreter for direct execution.
- Scripts can be run with Bash or made executable.
- Use variables, `read` and `printf` for simple input and output.
- Exit status 0 indicates success; non-zero indicates failure.
- Quote variable expansions to handle spaces safely.

## 8. Next Step

Continue to [Conditions, Loops and Tests](03-conditions-loops-and-tests.md).

## 9. References

- [GNU Bash Manual — Shell Scripts](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html)
- [GNU Bash Manual — Exit Status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html)
- [Ubuntu Server — Back up using shell scripts](https://ubuntu.com/server/docs/reference/backups/)
