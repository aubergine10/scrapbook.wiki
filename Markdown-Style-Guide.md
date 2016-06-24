> This is  draft markdown style guide for documentation contributions to ESLint project
> 
> Provide feedback here: https://github.com/eslint/eslint/issues/6465

# Markdown Style Guide

This guide covers generic formatting guidelines which apply to all markdown-based documentation in the ESLint project. If you get [build errors](Pull-Request-Troubleshooting#documentation-only-prs) when contributing documentation, it's likely caused by violating rules listed below.

For details of additional style guides, for example additional requirements when editing Rule documentation, see our [Contributing: Documentation](Contributing Documentation \(DRAFT\)#style-guide) guide.

## Markdown Format

We use [GitHub Flavoured Markdown](https://guides.github.com/features/mastering-markdown/).

If you're already familiar with GFM, here's a summary of the key things to remember:

* We use triple-backtick code fences, rather than 4-space indenting
* Blank lines around headings, code, lists
* Space between `#`, `*` and `>` and subsequent text
* 4-space indenting for nested list items

## Linting Rules

To avoid some common mistakes, our build process includes [markdown linting](https://github.com/DavidAnson/markdownlint) configured with the following rules...

### MD003 Header style must be consistent

Use the `#` notation for headers, consistently throughout the file, for example:

```
# heading level 1
## heading level 2
### heading level 3
#### heading level 4
```

### MD004 Unordered list style

Use the `*` notation for unordered lists, consistently throughout the file.

```
* foo
* bar
```

### MD005 Inconsistent indentation for list items at the same level

When indenting list items, all items at the same level should use the same indentation.

```
* list item
    * indented list item
    * indented list item
     * inconsistent
   * inconsistent
* list item
```

### MD006 Consider starting bulleted lists at the beginning of the line

Top level list items should not be indented.

```
// wrong:
  * foo
  * bar

// right:
* baz
* qux
```

### MD007: Unordered list indentation

Use 4 spaces to indent items in unordered lists.

```
* list item
    * indented list item
    * indented list item
* list item
```

This makes the file easier to read in a plain text editor.

### MD009 Trailing spaces

This rule is triggered on any lines that end with whitespace. To fix this, find the line that is triggered and remove any trailing spaces from the end.

> **Tip:** If you use [Sublime Text](https://www.sublimetext.com/) editor, use [Trailing Spaces](https://packagecontrol.io/packages/TrailingSpaces) package to highlight them.

### MD010 Hard tabs

Do not use tabs for indentation, use spaces instead.

Taps render differently depending on how the document is viewed, whereas spaces are much more consistent.

### MD011 Reversed link syntax

Invalid link syntax:

```
(Incorrect link syntax)[http://www.example.com/]
```

To fix this, swap the `[]` and `()` around:

```
[Correct link syntax](http://www.example.com/)
```

### MD018 No space after hash on atx style header

A space is required after the `#` used to donate headings:

```
// wrong:
#heading

// right:
# heading
```

### MD020 No space inside hashes on closed atx style header

If you use "closed ATX" style headings, put a space between the `#` and heading text:

```
// wrong:
#heading#

//right:
# heading #
```

### MD022 Headers should be surrounded by blank lines

A blank line is required before and after headings.

```
body text

# heading

body text
```

### MD023 Headers must start at the beginning of the line

```
// wrong:
 # heading

// right:
# heading
```

### MD025 Multiple top level headers in the same document

You can only have a single heading at level 1 per document:

```
# main heading

## all other headings must be at least level 2
```

### MD027 Multiple spaces after blockquote symbol

Use only a single space after `>` block quote symbol:

```
// wrong (2 or more spaces):
>  foo
>  bar

// right (only 1 space):
> foo
> bar
```

### MD028 Blank line inside blockquote

Don't have any empty lines in block quotes.

```
// wrong:
> foo

> bar

// right:
> foo
>
> bar

// also OK:
> foo

then

> bar
```

### MD031 Fenced code blocks should be surrounded by blank lines

You must have empty lines either side of a fenced code block:

    text
    
    ```js
    some.code()
    ```
    
    text

### MD032 Lists should be surrounded by blank lines

```
body text

* list item
* list item

body text
```

### MD035 Horizontal rule style

Notation for horizontal rules must be consistent throughout the file.

Our preferred style is `---` (three hyphens).

### MD036 Emphasis used instead of a header

Use proper headings, instead of bold text, for your headings:

```
// wrong:
**fake heading**

// right:
## real heading
```

### MD037 Spaces inside emphasis markers

Emphasis markers must touch the text they are emphasising:

```
// wrong:
** text **
_ text _

// right:
**text**
_text_
```

### MD038 Spaces inside code span elements

Like MD037, code span markers must touch the text they are modifying:

```
// wrong:
` code`
` code `
`code `

// right:
`code`
```

### MD039 Spaces inside link text

```
// wrong:
[ a link ](http://www.example.com/)

// right:
[a link](http://www.example.com/)
```