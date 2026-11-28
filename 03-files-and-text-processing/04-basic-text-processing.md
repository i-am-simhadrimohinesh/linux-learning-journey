# Basic Text Processing

**Prerequisites:** [Searching Files and Content](03-searching-files-and-content.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Use a small set of command-line utilities to count, sort, select and transform text.

## 2. Concept

Text-processing utilities help answer questions about data without opening a large file in an editor.

For example, you may want to:
- Count lines or words.
- Sort a list.
- Count repeated values.
- Extract selected fields from simple delimited text.
- Change letter case.

These tools are often combined with pipelines.

## 3. How It Works

Each utility performs one focused task:

- \`wc\` counts lines, words or bytes.
- \`sort\` orders lines.
- \`uniq\` removes or counts adjacent duplicate lines, so sorting first is often important.
- \`cut\` selects characters or delimiter-separated fields.
- \`tr\` translates or deletes individual characters.

These are line-oriented tools. They are useful for simple text and basic delimited files, but \`cut\` is not a full CSV parser for files with quoted commas or embedded newlines.

## 4. Commands / Examples

Prepare sample data:

~~~bash
cd ~/linux-text-practice
printf 'pear\napple\norange\napple\npear\napple\n' > fruits.txt
~~~

Count the lines and words:

~~~bash
wc -l fruits.txt
wc -w fruits.txt
~~~

Sort the list:

~~~bash
sort fruits.txt
~~~

Count repeated values:

~~~bash
sort fruits.txt | uniq -c
~~~

Extract a field from simple comma-separated data:

~~~bash
printf 'name,team,city\nAsha,platform,Hyderabad\nRavi,data,Pune\n' > people.csv
cut -d ',' -f 1,3 people.csv
~~~

Convert lowercase letters to uppercase:

~~~bash
printf 'linux commands\n' | tr 'a-z' 'A-Z'
~~~

| Command | What it does |
|---|---|
| \`wc -l\` | Counts lines. |
| \`wc -w\` | Counts words. |
| \`sort\` | Sorts lines. |
| \`uniq -c\` | Counts adjacent repeated lines. |
| \`cut -d ',' -f 1\` | Selects the first comma-delimited field. |
| \`tr 'a-z' 'A-Z'\` | Converts lowercase ASCII letters to uppercase. |

## 5. Try It Yourself

1. Create a file containing at least six fruit names, including duplicates.
2. Count its lines.
3. Sort the names.
4. Use \`sort\` and \`uniq -c\` to count each fruit.
5. Create a simple comma-separated file with name, role and city fields.
6. Use \`cut\` to print only the name and city.

## 6. Mini Challenge

You receive a list of repeated city names. Produce an alphabetically sorted list showing each city once, then produce a second output that shows how many times each city appears.

Use a pipeline rather than editing the file manually.

## 7. Quick Recap

- \`wc\` counts text.
- \`sort\` orders lines.
- \`uniq\` works on adjacent repeated lines; sort first to group them.
- \`cut\` selects simple delimited fields.
- \`tr\` transforms individual characters.
- Simple command-line field tools are not full CSV parsers.

## 8. Next Step

Continue to [Regular Expression Fundamentals](05-regular-expression-fundamentals.md).

## 9. References

- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
