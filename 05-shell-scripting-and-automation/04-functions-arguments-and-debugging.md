# Functions, Arguments and Debugging

**Prerequisites:** [Conditions, Loops and Tests](03-conditions-loops-and-tests.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Organize repeated script logic into functions, accept command-line arguments safely and find common script errors.

## 2. Concept

A **function** is a named block of commands that you can call whenever you need that operation.

Functions help avoid repeating code and make a script easier to read.

A script can also receive **command-line arguments** when it starts. These values let a user supply input without being prompted interactively.

Debugging means finding and correcting errors by checking syntax, inputs, output and execution flow.

## 3. How It Works

Bash provides special positional parameters:

| Parameter | Meaning |
|---|---|
| `$0` | Name or path used to start the script. |
| `$1`, `$2` | First and second arguments. |
| `$#` | Number of arguments. |
| `"$@"` | All arguments, preserved as separate values. |
| `$?` | Exit status of the previous command. |

Use `"$@"` rather than unquoted `$@` when forwarding arguments. Quoting preserves arguments that contain spaces.

A function can:

- Accept values through its positional parameters.
- Use `local` for variables that belong to that function.
- Print a result to standard output.
- Use `return` to provide a small numeric status to its caller.

A function's `return` status is not the same as printing a value. Use output when you need to return text.

## 4. Commands / Examples

### Create and call a function

~~~bash
greet() {
    local person="$1"
    printf 'Hello, %s!\n' "$person"
}

greet "Linux learner"
greet "Mira"
~~~

### Read script arguments

Create `arguments.sh`:

~~~bash
#!/usr/bin/env bash

printf 'Script: %s\n' "$0"
printf 'Argument count: %s\n' "$#"

for item in "$@"; do
    printf 'Received: %s\n' "$item"
done
~~~

Run it with arguments, including a value with a space:

~~~bash
bash arguments.sh apple "green apple" orange
~~~

### Validate input and return a status

~~~bash
#!/usr/bin/env bash

if (( $# != 1 )); then
    printf 'Usage: %s NAME\n' "$0" >&2
    exit 2
fi

greet() {
    local name="$1"
    if [[ -z "$name" ]]; then
        printf 'Name cannot be empty.\n' >&2
        return 1
    fi

    printf 'Welcome, %s!\n' "$name"
    return 0
}

greet "$1"
~~~

### Check and debug a script

Check syntax without executing the script:

~~~bash
bash -n arguments.sh
~~~

Trace the commands as Bash executes them:

~~~bash
bash -x arguments.sh apple "green apple"
~~~

You can also enable and disable tracing inside a script:

~~~bash
set -x
printf 'Tracing is on\n'
set +x
~~~

| Tool / feature | What it does |
|---|---|
| `local` | Creates a function-local variable. |
| `"$@"` | Preserves each argument as a separate value. |
| `bash -n script.sh` | Checks syntax without running the script. |
| `bash -x script.sh` | Prints commands as they execute. |
| `set -x` / `set +x` | Turns execution tracing on/off. |
| ShellCheck | Finds common shell-script issues through static analysis. |

Do not put passwords or access tokens in scripts or share debug traces that contain secrets.

## 5. Try It Yourself

1. Write a function that prints a greeting.
2. Call the function with two different names.
3. Create a script that prints its argument count and each argument.
4. Run it with an argument containing a space.
5. Add a check that the script receives exactly two arguments.
6. Run `bash -n` and `bash -x` to inspect your script.

## 6. Mini Challenge

Create a script called `file-check.sh` that:

- Requires one path as an argument.
- Uses a function to check whether the path is a regular file.
- Prints a useful message.
- Exits with 0 when it exists as a regular file and a non-zero status otherwise.

Test it with an existing file, a directory and a missing path.

## 7. Quick Recap

- Functions group reusable commands.
- Positional parameters provide script input.
- Quote `"$@"` to preserve arguments containing spaces.
- Use `local` for function-local variables.
- `return` reports a function status; output prints a value.
- Use `bash -n` for syntax checking and `bash -x` for tracing.

## 8. Next Step

Continue to [Script Automation and Scheduling](05-script-automation-and-scheduling.md).

## 9. References

- [GNU Bash Manual — Shell Functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
- [GNU Bash Manual — Positional Parameters](https://www.gnu.org/software/bash/manual/html_node/Positional-Parameters.html)
- [ShellCheck](https://www.shellcheck.net/)
