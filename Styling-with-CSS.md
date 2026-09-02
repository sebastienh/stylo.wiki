# Styling with CSS

Stylo uses a lightweight, standards-oriented CSS engine to style Markdown source
text. The goal is to make Markdown editing visually expressive while keeping the
style language familiar to anyone who knows CSS.

## Styles

A Stylo style can define light and dark appearances. Each appearance is built
from stylesheets. A stylesheet can apply to light mode, dark mode, or both.

When Stylo evaluates a style, it collects the stylesheets that apply to the
current appearance, evaluates them in order, and uses the resulting CSS style to
render Markdown elements in the editor.

## Style Editor

The Style Editor plugin is the main place to work with styles.

Typical workflow:

1. Show the styles list.
2. Select a style.
3. Open the style inspector.
4. Add, rename, reorder, edit, or delete stylesheets.
5. Apply pending style changes to refresh the document.

New styles are created from the currently selected style, so adding a style can
also be used to duplicate an existing one.

## Supported Properties

Stylo currently supports these CSS properties:

- `color`
- `background-color`
- `font-size`
- `font-family`
- `font-weight`
- `font-style`
- `text-decoration-style`
- `text-decoration-line`
- `text-decoration-color`

Property declarations use normal CSS syntax:

```css
h1 {
    color: blue;
}
```

## Selectors

Stylo supports common CSS selectors:

- type selectors, such as `h1` or `p`
- ID selectors, such as `#intro`
- class selectors, such as `.needs-rework`
- universal selector, `*`
- attribute selectors
- pseudo-class selectors
- pseudo-element selectors

Example:

```css
.needs-rework {
    color: black;
}
```

## Pseudo Classes

Stylo adds editor-specific pseudo classes:

- `:root`
- `:fade`
- `:focus`
- `:highlight`
- `:flash`

These states are used by features such as focus mode and tag navigation.

Example:

```css
p:focus {
    color: black;
}

p:fade {
    color: #999;
}
```

## Pseudo Elements

Markdown syntax contains useful regions that do not map directly to normal HTML
elements. Stylo exposes those regions through pseudo elements.

For example, a Markdown heading has a tag region:

```markdown
## Heading
```

This CSS styles only the `##` marker:

```css
h2::tag {
    color: red;
}
```

Other Markdown elements expose regions such as link text, destination, labels,
titles, code fence parameters, and table separators.

## Custom Variables

Custom variables use normal CSS custom-property syntax:

```css
:root {
    --body-text: #222;
}

body {
    color: var(--body-text, black);
}
```

The bundled styles use custom variables heavily. They are the preferred way to
define reusable values across many Markdown element states.

## Style States

Stylo styles support multiple visual states for Markdown elements, including
fade, focus, highlight, and flash combinations. Bundled user-agent styles map
those states to custom variables such as:

- `--h-sts<1-10>` for heading colors
- `--blockquote-sts<1-10>` for blockquotes
- `--code-sts<1-10>` for code
- `--table-sts<1-10>` for tables
- `--a-img-ref-sts<1-10>` for links, images, and references

When creating a custom style, it is usually easiest to duplicate a bundled style
and adjust its variables.
