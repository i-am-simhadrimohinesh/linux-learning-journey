# Conditions, Loops and Tests

**Prerequisites:** [Bash Script Fundamentals](02-bash-script-fundamentals.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Use conditions to make decisions and loops to repeat commands in a Bash script.

## 2. Concept

A script is more useful when it can make decisions.

A **condition** checks whether something is true or false. Examples include:

- Does a file exist?
- Is a value empty?
- Does a number meet a requirement?
- Does a command succeed?

A **loop** repeats commands. Use a loop when you need to perform the same operation for several values or until a condition changes.

## 3. How It Works

Bash conditions often use a command's exit status:

- Status 0 means the test succeeded.
- A non-zero status means the test did not succeed.

The common structures are:

- `if / elif / else` for decisions.
- `case` for choosing among patterns.
- `for` for iterating over a list or range.
- `while` for repeating while a condition succeeds.

Use `[[ ... ]]` for common Bash conditions. Use `(( ... ))` for arithmetic comparisons.

## 4. Commands / Examples

### Check whether a file exists

~~~bash
file_path="$HOME/bash-practice/hello.sh"

if [[ -f "$file_path" ]]; then
    printf 'The file exists.\n'
else
    printf 'The file was not found.\n'
fi
~~~

Common file tests:

| Test | Meaning |
|---|---|
| `-e path` | A path exists. |
| `-f path` | A regular file exists. |
| `-d path` | A directory exists. |
| `-r path` | The path is readable. |
| `-x path` | The path is executable. |

### Compare strings and numbers

~~~bash
name="Mira"

if [[ "$name" == "Mira" ]]; then
    printf 'Welcome, Mira!\n'
fi

count=5

if (( count >= 5 )); then
    printf 'The count is at least five.\n'
fi
~~~

### Choose among options with case

~~~bash
choice="start"

case "$choice" in
    start)
        printf 'Starting...\n'
        ;;
    stop)
        printf 'Stopping...\n'
        ;;
    *)
        printf 'Unknown choice.\n'
        ;;
esac
~~~

### Repeat with for

~~~bash
for fruit in apple banana orange; do
    printf '%s\n' "$fruit"
done
~~~

### Repeat with while

~~~bash
count=1

while (( count <= 3 )); do
    printf 'Attempt %s\n' "$count"
    count=$((count + 1))
done
~~~

Remember to change the value used by a while condition when necessary; otherwise, the loop may never finish.

## 5. Try It Yourself

1. Write an if statement that checks whether a directory named `bash-practice` exists under your home directory.
2. Write a condition that checks whether a variable is empty.
3. Use an arithmetic condition to check whether a number is greater than 10.
4. Use case to respond to `start`, `stop` or any other input.
5. Use a for loop to print five filenames from a list.
6. Use a while loop to count from 1 to 5.

## 6. Mini Challenge

Create a script that accepts a number stored in a variable and reports whether it is:

- Less than 10.
- Equal to 10.
- Greater than 10.

Read the value with `read -r` and validate it before using it in arithmetic. For a simple non-negative whole number, this check rejects empty input, letters and other characters:

~~~bash
if [[ ! "$number" =~ ^[0-9]+$ ]]; then
    printf 'Enter a non-negative whole number.\\n' >&2
    exit 1
fi
~~~

Then use a loop to print the numbers from 1 up to the supplied number. Test the script with at least three different values, including 10, and also try invalid input.

## 7. Quick Recap

- Conditions allow scripts to make decisions.
- Bash uses exit statuses to determine whether many tests succeed.
- `[[ ... ]]` is useful for string and file tests.
- `(( ... ))` is useful for arithmetic conditions.
- `case` handles multiple patterns.
- `for` and `while` repeat commands.
- Make sure loops have a clear stopping condition.

## 8. Next Step

Continue to [Functions, Arguments and Debugging](04-functions-arguments-and-debugging.md).

## 9. References

- [GNU Bash Manual — Conditional Constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)
- [GNU Bash Manual — Looping Constructs](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html)
- [GNU Bash Manual — Conditional Expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html)
