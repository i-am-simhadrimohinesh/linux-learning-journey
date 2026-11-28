# Regular Expression Fundamentals

**Prerequisites:** [Basic Text Processing](04-basic-text-processing.md) and [Searching Files and Content](03-searching-files-and-content.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Understand what a regular expression is and use a few basic patterns to search text more precisely.

## 2. Concept

A **regular expression (regex)** is a pattern that describes text you want to match.

A normal search looks for literal text. A regular expression can describe a shape, such as:
- A line that starts with a word.
- A line that ends with a number.
- A line containing one or more digits.
- A line matching one of several alternatives.

Regex syntax is used by tools such as \`grep\`, \`sed\` and \`awk\`, although their exact features and modes differ.

## 3. How It Works

Useful basic pattern symbols:

| Pattern | Meaning |
|---|---|
| \`^\` | Start of a line. |
| \`$\` | End of a line. |
| \`.\` | Any single character. |
| \`*\` | Zero or more repetitions of the preceding item. |
| \`[abc]\` | One character from the set. |
| \`[0-9]\` | One digit. |
| \`[[:digit:]]\` | One digit using a named character class. |

With \`grep -E\`, extended regular expressions also support operators such as \`+\`, \`?\` and \`|\`.

Do not try to memorize every regex symbol now. Learn how a pattern describes the text you need.

## 4. Commands / Examples

Create a small file:

~~~bash
cd ~/linux-text-practice
printf 'INFO service started\nERROR disk full\nWARN retrying\nINFO service stopped\n' > status.log
~~~

Match lines that begin with INFO:

~~~bash
grep -E '^INFO' status.log
~~~

Match lines that end with a word:

~~~bash
grep -E 'full$' status.log
~~~

Match lines containing either ERROR or WARN:

~~~bash
grep -E 'ERROR|WARN' status.log
~~~

Match lines containing a digit:

~~~bash
printf 'node1\nnode-two\nnode3\n' > nodes.txt
grep -E '[0-9]' nodes.txt
~~~

## 5. Try It Yourself

1. Create a file with lines beginning with INFO, ERROR and WARNING.
2. Use \`^\` to select lines that begin with ERROR.
3. Use \`$\` to match a line ending with a chosen word.
4. Use \`[0-9]\` to find lines containing a digit.
5. Use \`grep -E\` to search for either INFO or WARNING.

## 6. Mini Challenge

Create a list containing usernames such as \`alex1\`, \`mira\`, \`sam22\` and \`dev-user\`.

Write a pattern that finds names containing at least one digit. Test it with \`grep -E\`.

## 7. Quick Recap

- A regex describes a text pattern.
- \`^\` and \`$\` mark line boundaries.
- \`.\`, \`*\` and character sets help describe matching text.
- \`grep -E\` enables extended regex operators.
- Regex syntax can vary between tools and modes.

## 8. Next Step

Continue to [Text Transformation with sed](06-text-transformation-with-sed.md).

## 9. References

- [GNU grep Manual — Regular Expressions](https://www.gnu.org/software/grep/manual/html_node/Regular-Expressions.html)
