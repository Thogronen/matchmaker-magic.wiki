# Markdown Guide

### testing to see if this actually works or not =]

## What is Markdown?

Markdown is a lightweight markup language that allows you to format plain text documents using simple syntax. It's widely used for writing documentation, README files, forum posts, and more. This guide is to reference the Markdown syntax and how to use it.

## Syntax Overview

### Headings

Headings in Markdown are created using hash (`#`) symbols. The number of hash symbols indicates the level of the heading, with one hash symbol representing Heading 1, two for Heading 2, and so on.

```markdown
# Main Header
## Sub-Header 1
### Sub-Header 1.1
## Sub-Header 2
```

Text Formatting
Markdown supports basic text formatting such as italic, bold, and code using asterisks (*), double asterisks (**), and backticks (`).

```markdown
*Italic*
**Bold**
`Code`
```

### Lists
Markdown allows you to create ordered and unordered lists using hyphens (-) for unordered lists and numbers followed by a period for ordered lists.

```markdown
- Item 1
- Item 2
- Item 3

1. First item
2. Second item
3. Third item
```

### Links
Create links in Markdown using square brackets ([]) for the link text and parentheses (()) for the URL.

```markdown
[Visit Google](https://google.com)
```

### Images
To insert images, use an exclamation mark (!) followed by square brackets ([]) for the alt text and parentheses (()) for the image URL.

```
![Alt text](https://example.com/image.jpg "Optional title")
```

#### Blockquotes
Make a blockquote using the greater-than sign (>).


```
> This is a blockquote.
```

#### Code Blocks
```
Code blocks are enclosed in triple backticks (```) and optionally followed by the language identifier for syntax highlighting.
```

#### Javascript
```
const greeting = "Hello, world!";
console.log(greeting);
```

#### Python
```
def greet(name):
    return f"Hello, {name}!"
print(greet("world"))
```

### Horizontal Rules

You can create horizontal rules using three or more hyphens (`-`), asterisks (`*`), or underscores (`_`).
---
***
___


#### Tables
Markdown allows you to create tables using pipes (|) to separate columns and hyphens (-) for the header row.

```
| Name    | Age | Gender |
|---------|-----|--------|
| Albert  | 30  | Female |
| Bob     | 35  | Male   |
| Charlie | 25  | Male   |
```