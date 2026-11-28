# Text Transformation with sed

**Prerequisites:** [Regular Expression Fundamentals](05-regular-expression-fundamentals.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Use \`sed\` to select lines and make simple text substitutions without manually editing the original file.

## 2. Concept

\`sed\` is a **stream editor**. It reads text, applies editing instructions and writes the result.

A common use is replacing text. You can also print selected lines or remove lines from the output.

By default, \`sed\` writes transformed text to standard output. This makes it useful in pipelines and allows you to save a new copy without changing the original.

## 3. How It Works

A common substitution has this form:

~~~text
s/old/new/
~~~

- \`s\` means substitute.
- \`old\` is the pattern to find.
- \`new\` is the replacement text.

By default, a substitution replaces the first match on each line. Add \`g\` to replace every match on a line.

## 4. Commands / Examples

Create sample text:

~~~bash
cd ~/linux-text-practice
printf 'status=old\nstatus=old\nmessage=old value\n' > settings.txt
~~~

Replace the first match on each line:

~~~bash
sed 's/old/new/' settings.txt
~~~

Replace every match on each line:

~~~bash
sed 's/old/new/g' settings.txt
~~~

Print only lines two through three:

~~~bash
sed -n '2,3p' settings.txt
~~~

Save the transformed output to a new file:

~~~bash
sed 's/old/new/g' settings.txt > settings-updated.txt
~~~

Check the original and new versions:

~~~bash
cat settings.txt
cat settings-updated.txt
~~~

The original remains unchanged because the output was redirected to a different file.

Avoid in-place editing until you are comfortable with the pattern and have a backup.

## 5. Try It Yourself

1. Create a text file with repeated occurrences of the word \`pending\`.
2. Use \`sed\` to replace \`pending\` with \`complete\`.
3. Use the \`g\` flag to replace every occurrence on each line.
4. Print only a selected range of lines.
5. Save the transformed output to a new file and compare it with the original.

## 6. Mini Challenge

Create a file containing these lines:

~~~text
environment=development
environment=development
owner=linux-team
~~~

Produce a second file where every occurrence of \`development\` becomes \`test\`. Keep the original file unchanged.

## 7. Quick Recap

- \`sed\` transforms text as it reads it.
- The substitution form is \`s/old/new/\`.
- The \`g\` flag replaces every match on a line.
- \`-n\` with \`p\` prints selected lines.
- Redirect output to a new file when practising transformations.

## 8. Next Step

Continue to [Field-Based Processing with awk](07-field-based-processing-with-awk.md).

## 9. References

- [GNU sed Manual](https://www.gnu.org/software/sed/manual/)
