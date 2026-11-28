# Field-Based Processing with awk

**Prerequisites:** [Basic Text Processing](04-basic-text-processing.md), [Regular Expression Fundamentals](05-regular-expression-fundamentals.md) and [Text Transformation with sed](06-text-transformation-with-sed.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Understand records and fields and use \`awk\` to select columns and create simple text reports.

## 2. Concept

\`awk\` is a text-processing language designed for working with structured, line-oriented data.

It is especially useful when each line contains fields separated by spaces, tabs or another delimiter.

- A **record** is usually one input line.
- A **field** is one piece of data within that record.
- \`$1\` means the first field, \`$2\` the second, and \`$0\` the entire line.

## 3. How It Works

An awk program commonly uses this form:

~~~text
pattern { action }
~~~

For each input record, awk checks the pattern. When it matches, awk performs the action.

When no pattern is supplied, the action runs for every record.

By default, awk splits fields on whitespace. Use \`-F\` to specify another field separator.

## 4. Commands / Examples

Create a simple data file:

~~~bash
cd ~/linux-text-practice
printf 'Asha platform Hyderabad\nRavi data Pune\nMira cloud Chennai\n' > team.txt
~~~

Print the first field:

~~~bash
awk '{print $1}' team.txt
~~~

Print the first and third fields:

~~~bash
awk '{print $1, $3}' team.txt
~~~

Use a comma as the field separator:

~~~bash
printf 'Asha,platform,Hyderabad\nRavi,data,Pune\n' > team.csv
awk -F ',' '{print $1, $3}' team.csv
~~~

Print a line number with each record:

~~~bash
awk '{print NR, $0}' team.txt
~~~

| Awk item | Meaning |
|---|---|
| \`$0\` | Entire current record. |
| \`$1\`, \`$2\` | First and second fields. |
| \`NF\` | Number of fields in the current record. |
| \`NR\` | Current record number. |
| \`-F ','\` | Use comma as the field separator. |

These examples use simple delimited data. Complex CSV with quoted commas needs a CSV-aware tool.

## 5. Try It Yourself

1. Create a file with three columns: name, role and city.
2. Print only the names.
3. Print the name and city fields.
4. Add line numbers to every record.
5. Use \`NF\` to print the number of fields in each line.

## 6. Mini Challenge

Create a small inventory file with item, category and quantity fields separated by commas.

Use awk to print only the item and quantity. Then print the record number and full line for every entry.

## 7. Quick Recap

- \`awk\` processes records and fields.
- \`$0\` is the whole line; \`$1\`, \`$2\` and so on are fields.
- \`-F\` sets a field separator.
- \`NR\` counts records and \`NF\` counts fields.
- Use a CSV-aware parser for complex CSV files.

## 8. Next Step

Continue to [Archives, Compression and Checksums](08-archives-compression-and-checksums.md).

## 9. References

- [GNU awk Manual](https://www.gnu.org/software/gawk/manual/)
