# Markdown Reference

Stylo uses CommonMark as its Markdown base and adds GitHub-flavored tables and
strikethrough. It also supports Markdown attributes for assigning IDs, classes,
and key-value attributes to Markdown elements.

## Element Types

Markdown documents are parsed as a sequence of block elements and inline
elements.

Block elements include:

- paragraphs
- headings
- blockquotes
- lists and list items
- horizontal rules
- code blocks
- tables
- references
- HTML blocks
- attribute blocks

Inline elements include:

- emphasis
- strong emphasis
- inline code
- strikethrough
- links
- images
- autolinks
- raw inline HTML
- inline attribute blocks

## Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

Level 1 and level 2 headings also support underlined syntax:

```markdown
Heading 1
=========

Heading 2
---------
```

## Lists

Unordered lists can use `*`, `-`, or `+`:

```markdown
- first item
- second item
- third item
```

Ordered lists can use `1.` or `1)`:

```markdown
1. first item
2. second item
3. third item
```

Nested lists are created by indenting child items.

## Code

Inline code uses backticks:

```markdown
Use `let` for constants.
```

Fenced code blocks use triple backticks:

````markdown
```swift
func isEven(_ number: Int) -> Bool {
    number % 2 == 0
}
```
````

Indented code blocks use at least four spaces.

## Tables

Tables follow GitHub-flavored Markdown:

```markdown
| Column 1 | Column 2 |
| -------- | -------- |
| Value 1  | Value 2  |
```

Column alignment is controlled with colons in the separator row:

```markdown
| Left | Center | Right |
| :--- | :----: | ----: |
| A    | B      | C     |
```

## Links and Images

Inline links:

```markdown
[Stylo](https://github.com/sebastienh/stylo)
```

Reference links:

```markdown
[Stylo][stylo]

[stylo]: https://github.com/sebastienh/stylo
```

Images use the same structure with a leading `!`:

```markdown
![Alt text](image.png)
```

## Attributes

Markdown attributes let Stylo assign HTML-like metadata without raw HTML.

An attribute block has this form:

```markdown
{ .class-name #element-id key=value }
Text with attributes.
```

Supported attribute types:

- IDs, written as `#id`
- classes, written as `.class`
- key-value attributes, written as `key=value`

Attribute blocks can be placed before, after, or inline with Markdown content.
They are useful for tags, highlights, semantic markup, and CSS selectors.

Example:

```markdown
{.young .needs-rework}
I started to write when I was young.
```

## Styling Markdown Source

Stylo exposes Markdown syntax regions to CSS through pseudo elements. For
example, `h1::tag` targets the `#` marker or underline used to define a heading.

See [[Styling with CSS|Styling-with-CSS]] for the styling model.
